# ADR 0001: Monorepo com um único pacote Python no backend

- **Status:** Aceito
- **Data:** 2026-12-05

## Contexto
O AutoFlow tem um frontend (React) e um backend dividido em cinco processos:
API, relay, orchestrator, worker e scheduler. Cada processo roda no seu próprio
container e escala de forma independente (por exemplo, vários workers).
Apesar disso, todos usam o mesmo código de base: configuração, modelos do banco
e cliente da fila (Redis Streams). Precisamos decidir como organizar esse código.

## Decisão
- Um único repositório (monorepo) com `back/`, `front/`, `infra/` e `docs/`.
- O backend é um só pacote Python (`back/src/autoflow`), com um módulo por
  processo e módulos compartilhados (`core`, `db`, `queue`).
- Uma única imagem Docker para o backend. Cada processo é um serviço no
  Compose que usa essa imagem com um comando diferente.

## Alternativas consideradas
- **Uma pasta e um pacote por processo, com `shared/`** (estrutura do plano
  original): separa melhor as dependências, mas obriga a empacotar e instalar
  o código compartilhado em cada serviço. É complexidade sem benefício num
  projeto mantido por uma pessoa.
- **Dois repositórios (front e back):** uma mudança que afeta a API e o front
  viraria dois PRs separados, e o projeto ficaria espalhado em dois links, com
  dois READMEs e duas pipelines de CI.

## Consequências
- **Ganhos:** o código compartilhado é um import comum; há uma configuração de
  dependências, uma imagem e uma pipeline; mudanças entre front e back cabem
  num mesmo PR.
- **Custos:** cada processo carrega o código e as dependências de todos (o
  worker leva o FastAPI junto, por exemplo), então a imagem fica um pouco
  maior; mudar uma dependência afeta todos os processos.
- **Revisitar se:** os processos passarem a ter times diferentes ou precisarem
  de deploys independentes.