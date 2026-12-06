# ADR 0002: Postgres como banco principal

- **Status:** Aceito
- **Data:** 2026-12-05

## Contexto
Quando um webhook chega, a API precisa gravar duas coisas juntas: o evento e
uma linha na tabela `outbox`, que depois é publicada na fila. Se só uma delas
for gravada, perdemos o evento ou publicamos algo que não existe no banco.
Também precisamos impedir que o mesmo webhook seja processado duas vezes
(idempotência).

Os dados são relacionados entre si (workflows → executions → step_runs →
dead_letters), e o dashboard faz consultas com filtros, junções e agregações,
como a taxa de sucesso por workflow. Ao mesmo tempo, parte dos dados tem
formato livre: a definição do workflow, o payload dos webhooks e o
input/output de cada passo.

## Decisão
Usar o PostgreSQL 16 como fonte da verdade:
- transações para gravar evento e outbox de forma atômica;
- constraint `UNIQUE(source, delivery_id)` com `ON CONFLICT DO NOTHING`
  para garantir idempotência;
- colunas JSONB para os dados de formato livre.

O Redis fica apenas com o que é efêmero e de alta vazão (fila e locks),
nunca como fonte da verdade.

## Alternativas consideradas
- **MongoDB:** guarda documentos flexíveis de forma nativa, mas transações
  com vários documentos exigem configurar o banco como replica set e não são
  o caminho natural da ferramenta. As consultas relacionais do dashboard
  também ficariam mais trabalhosas, com pipelines de agregação ou dados
  duplicados entre documentos.

## Consequências
- **Ganhos:** atomicidade e idempotência garantidas pelo banco, e não por
  código nosso; consultas do dashboard em SQL simples; flexibilidade via
  JSONB onde ela é necessária.
- **Custos:** toda mudança de tabela exige uma migration versionada
  (Alembic); consultas dentro de campos JSONB são menos práticas do que
  no MongoDB.
- **Revisitar se:** o volume de logs dos passos crescer a ponto de pesar no
  Postgres. Nesse caso, mover os logs para um banco de séries temporais ou
  para o Elasticsearch.