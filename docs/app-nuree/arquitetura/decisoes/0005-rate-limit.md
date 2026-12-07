# 5. Rate limit em três camadas, contado por identidade

- **Status:** aceito
- **Data:** 2026-12-07
- **Atende:** [RNF-3](../../requisitos.md#rnf-3)

## Problema

O rate limit da api era um limite global de 60 requisições por minuto, mais limites próprios nas
rotas de `/auth`, todos contados **por IP** pelo `ThrottlerGuard` do Nest.

Só que a api não via o IP de ninguém. A cadeia de produção é `cliente → Cloudflare → Caddy → api`, e
o Express não tinha `trust proxy` configurado: `req.ip` era o endereço do container do Caddy na rede
docker, igual para todas as pessoas. O banco mostrava o efeito sem ambiguidade — um único "IP"
concentrava **410 sessões de 19 usuários distintos**.

Ou seja: a cota não era de cada pessoa, era **da plataforma inteira somada**.

Em 07/12/2026 isso derrubou sessão de quem estava trabalhando. A renovação de uma pessoa gastava a
cota das outras; quando a cota acabava, `POST /auth/atualizar` respondia 429, e o front — que olhava
apenas `resposta.ok` — tratava aquilo como sessão expirada e mandava a pessoa para a tela de entrada.
O refresh não tinha sido consumido e continuava válido: a mesma sessão voltou a rotacionar
normalmente sete minutos depois, sem ninguém mexer em nada.

O diagnóstico levou horas de arqueologia no banco porque **nada disso era observável**: o Caddy não
tinha access log, e o `ExceptionReportFilter` só reporta `>= 500`, com o argumento correto de que 4xx
costuma ser o sistema dizendo não.

## Opções consideradas

- **Só arrumar o `trust proxy`** — devolve o IP real, mas mantém a cota por IP. Um escritório atrás
  do mesmo NAT continuaria dividindo cota, e apertar o limite derrubaria o escritório inteiro.
- **Trocar o tracker global para `user.id`** — não funciona onde importa: o limitador global corre
  **antes** do `JwtAuthGuard` por decisão deliberada (força bruta não deve custar um argon2), e ali
  `request.user` não existe. O tracker cairia num rótulo fixo, recriando o balde compartilhado.
- **Decodificar o JWT no tracker, sem verificar assinatura** — daria o `userId` antes de autenticar,
  mas o `sub` seria forjável: qualquer um escolheria em qual balde cair.
- **Três camadas, cada uma no seu lugar da cadeia de guards** — o que foi feito.

## Decisão

**Três limites nomeados, com propósitos distintos e trackers distintos.**

| camada | tracker | onde corre | padrão |
|---|---|---|---|
| `borda` | IP real | antes de autenticar | 1200/min |
| `identidade` | `user.id` | depois do `JwtAuthGuard` | 300/min |
| `sessao` | hash do cookie de refresh | guard de rota em `POST /auth/atualizar` | 20/min |

- A **borda** existe só contra flood anônimo e tentativa de entrada, por isso é larga: é ela que um
  NAT compartilha. Os limites finos de `/auth/codigo` (20) e `/auth/entrar` e `/auth/google` (30)
  continuam nela, e agora contam o IP de verdade — que é o que os comentários daquelas rotas já
  supunham.
- A **identidade** é quem governa o uso normal do produto, e só pode existir depois de autenticar.
  Ela **pula quando não há sessão**: sem isso o tracker viraria um rótulo fixo e toda requisição
  anônima dividiria uma chave, que é exatamente o defeito corrigido.
- A **sessão** resolve o caso que causou o incidente. `POST /auth/atualizar` é pública e não tem
  `user`, mas tem identidade própria: o cookie de refresh, que vale para uma sessão só. A chave é o
  **hash** dele, nunca o valor — o refresh é credencial e não pode virar chave no Redis nem aparecer
  em log.

**`trust proxy` é a contagem de hops (`2`), e não um cabeçalho.** O Express resolve o
`X-Forwarded-For` da direita para a esquerda descontando os hops confiáveis, então um cliente que
injete o próprio cabeçalho não se promove. `CF-Connecting-IP` seria forjável por quem batesse direto
no IP do VPS, já que a 443 está aberta ao mundo. Se a topologia ganhar ou perder um proxy, **esse
número muda**.

**A contagem mora no Redis** que já serve a fila, então o limite sobrevive ao deploy e continua
correto com mais de uma réplica. Mas o Redis **não pode derrubar a api**: se ele cair, a contagem
desce para a memória do processo, no mesmo espírito do `AnalyticsService`, que é opcional de
propósito. Perde-se consistência entre réplicas, não o limite — fail-open seria inaceitável num
limitador.

**O 429 é reportado à telemetria.** É a exceção à regra do `ExceptionReportFilter`: limite atingido
em uso normal é defeito nosso, não o sistema dizendo não. O evento `limite_atingido` leva camada,
rota e método, e nunca o tracker.

## Consequências

- O cliente precisa tratar **429 como diferente de 401**. No front, `fetchComSessao` respeita o
  `Retry-After` e repete; só 401 na renovação emite `EVENTO_SESSAO_EXPIRADA`. Rate limit nunca mais
  vira logout.
- Os limites são configuráveis (`RATE_LIMIT_BORDA`, `RATE_LIMIT_IDENTIDADE`, `RATE_LIMIT_SESSAO`),
  com padrões que já valem em produção.
- `@Throttle` em rota nova tem que **nomear a camada** (`{ borda: … }`). Um nome que não casa com
  throttler nenhum não aperta nada, e o limite da rota viraria o de borda, que é largo de propósito.
- Fica pendente, fora desta decisão: restringir a 443 do VPS aos ranges do Cloudflare por firewall.
  Hoje é possível bater direto no IP de origem e pular o Cloudflare.
