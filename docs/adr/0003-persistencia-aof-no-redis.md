# ADR 0003: Persistência AOF no Redis

- **Status:** Aceito
- **Data:** 2026-12-05

## Contexto
O Redis é a fila do AutoFlow e guarda tudo na memória RAM, que é apagada
sempre que o processo para. Se o container for recriado (por exemplo, com
`docker compose down` e `up`), as mensagens que esperavam na fila seriam
perdidas, e os workflows correspondentes nunca rodariam, sem nenhum aviso.

Por padrão, o Redis só tira "fotos" da memória de tempos em tempos (RDB),
e pode passar muito tempo entre uma foto e outra. Tudo que chegar depois
da última foto se perde se o Redis cair.

## Decisão
- Montar o volume `redisdata` em `/data`, para que os arquivos de
  persistência sobrevivam à recriação do container.
- Ligar o AOF (`redis-server --appendonly yes`): o Redis anota cada
  operação num arquivo em disco e sincroniza a cada segundo. Ao reiniciar,
  ele relê esse arquivo e reconstrói a memória.

## Alternativas consideradas
- **Sem volume:** a opção mais simples, mas qualquer recriação do container
  apaga a fila inteira.
- **Volume só com RDB (padrão):** sobrevive à recriação, mas pode perder
  tudo que chegou desde a última foto, o que pode significar vários minutos.
- **Trocar o Redis por Kafka:** durabilidade bem maior, mas muito mais
  pesado para operar. É exagero para o tamanho atual do projeto.

## Consequências
- **Ganhos:** na pior queda, perdemos no máximo cerca de 1 segundo de
  mensagens. O teste de recriação (`down` + `up`) mantém os dados.
- **Custos:** mais escrita em disco; o arquivo AOF cresce com o tempo (o
  Redis o compacta automaticamente) e a reinicialização fica um pouco mais
  lenta, porque ele relê as operações.
- **Revisitar se:** perder até 1 segundo de mensagens deixar de ser
  aceitável. Nesse caso, avaliar `appendfsync always` (mais seguro, porém
  mais lento) ou migrar para Kafka.