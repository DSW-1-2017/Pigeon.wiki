A figura representa o diagrama de classe do framework em sua fronteira.
[[ images/pigeon.png ]]

## Padrão:
Utilizou-se o padrão strategy, aplicado a dois contextos que são o de producer e consumer, representados por ProducerStrategy e ConsumerStrategy.

## Hotspots:
Os pontos flexíveis do framework são as estratégias abstratas ProducerStrategy e ConsumerStrategy, no qual serão responsáveis por ter o tipo de comunicação: simple, pubsub ou rpc.

## Caixa
Sendo os hotspots já identificados anteriormente e os demais identificados como frozenspots, pois já possuem sua implementação fixa, conclui-se que o framework é caixa cinza.
