## Embasamento Tecnologico

As técnologias utilizadas foram a linguagem Ruby e o serviço do RabbitMQ.

***
#### Ruby
***

Ruby é uma linguagem de programação interpretada multiparadigma, de tipagem dinâmica e forte, com gerenciamento de memória automático, originalmente planejada e desenvolvida no Japão em 1995, por Yukihiro "Matz" Matsumoto, para ser usada como linguagem de script.[1]

***
#### RabbitMQ
***

RabbitMQ é um message broker: aceita e encaminha mensagens. Você pode pensar sobre isso como um escritório de correios: quando você coloca o correio que deseja postar em uma caixa de publicação, você pode ter certeza de que o Sr. Postman acabará por entregar o e-mail ao destinatário. Nesta analogia, RabbitMQ é uma caixa postal, uma agência postal e um carteiro.

A principal diferença entre RabbitMQ e o escritório de correios é que ele não trata do papel, mas aceita, armazena e encaminha bolhas binárias de dados - mensagens.

RabbitMQ, e mensagens em geral, usa algum jargão: Produzir significa nada mais do que enviar.

Um programa que envia mensagens é um produtor

![produtor](https://user-images.githubusercontent.com/14116020/27263529-4cd433fa-5441-11e7-93d9-e9cb9cc5df85.png)

Uma fila é o nome de uma caixa postal que vive dentro de RabbitMQ. Embora as mensagens fluam através de RabbitMQ e suas aplicações, elas só podem ser armazenadas dentro de uma fila. Uma fila é apenas vinculada pela memória do host e limites de disco, é essencialmente um grande buffer de mensagens. Muitos produtores podem enviar mensagens que vão para uma fila, e muitos consumidores podem tentar receber dados de uma fila. É assim que representamos uma fila:

![queue](https://user-images.githubusercontent.com/14116020/27263551-c3d16ef0-5441-11e7-9e7b-6e6a24ffff20.png)

O consumo tem um significado semelhante ao recebimento. Um consumidor é um programa que principalmente espera receber mensagens

![image](https://user-images.githubusercontent.com/14116020/27263559-e3af8662-5441-11e7-86f8-c54855f5e6fa.png)

Observe que o produtor, o consumidor e o corretor não precisam residir no mesmo host; Na maioria das aplicações, eles não residem.

RabbitMQ é o agente de mensagens de código aberto mais popular presente em várias empresas grandes e pequenas.[2]

***
#### Comunicação Simples
***

***
#### Comunicação Publish e Subscribe
***

***
#### Comunicação RPC
***

***
#### Referências
***

Para mais informações acesse: https://www.rabbitmq.com/
