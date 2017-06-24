### Brainstorm
## Justificativa
A elicitação se baseou em braistorm, pois como o foco era a criação de um framework, objetivamos ter ideias para solucionar padrões que encontrávamos em desenvolvimento, sendo nós mesmos os clientes.

## Idéias Levantadas
Houveram diversas ideias não correlacionadas que foram:
* Criação de aplicações baseadas em arquitetura distribuída: Microserviços;
* Framework que manipulasse arquivos midi para reproduzir sons de instrumentos musicais;
* Framework para criação de ERP;
* Framework para criação de aplicação da área médica;

## Escolha do Tema
Após algumas pesquisas sobre arquitetura distribuída para focar em microserviços, constatou-se que **frameworks de integração** concentrados na comunicação dos serviços eram essenciais para integrar os microserviços. Entretanto, existiu uma lacuna na qual microserviços independem da linguagem e nosso framework deveria ser criado para uma linguagem específica, logo, nos concentramos em criar um framework de de comunicação de serviços não necessariamente na arquitetura microservice, já que esse possui a prerrogativa de que a linguagem deve ser independente.

Com o aprofundamento dessa pesquisa, o foco foi direcionado a resolver o problema da alta complexidade do uso de clientes existentes em ruby para lidar com a comunicação no broker RabbitMQ.