## Instalação
Não está publicado no rubygems. Fazer o clone do projeto e dentro do diretório:

```
$ gem install ./pigeon-0.0.1.gem
```

## Uso
# Simple e PubSub
Para ter o modo de comunicação simple, basta passar como parâmetro um symbol que identifica que é simple.
Exemplo para o producer:
```ruby
require 'pigeon'

#Example
#You only need to change :simple to :pubsub in client.rb and server.rb
producer = Pigeon::ProducerCommunication.new(:simple, 'localhost')
producer.communicator.setup('x')
producer.communicator.send("hello")
```

Exemplo para o Receiver:
```ruby
require 'pigeon'
#Example
#You only need to change :simple to :pubsub in client.rb and server.rb
receiver = Pigeon::ConsumerCommunication.new(:simple, 'localhost')
receiver.communicator.listen('x')
receiver.communicator.subscribe do |info, properties, body|
  puts "[X] #{body}"
  "Server's response!"
end
```
Para ativar o pub/sub, precisa-se apenas passar o symbol pubsub como parâmetro.
# RPC
Para ativar o modo rpc, além de passar com argumento o symbol rpc, o send será um bloco, já que ele recebe uma resposta:

Exemplo producer:
```ruby
require 'lib/pigeon.rb'

#Example
#You only need to change :simple to :pubsub in client.rb and server.rb
receiver = Pigeon::ConsumerCommunication.new(:rpc, 'localhost')
receiver.communicator.listen('x')
receiver.communicator.subscribe do |info, properties, body|
  puts "[X] #{body}"
  "Server's response!"
end
```
Receiver:
```ruby
require 'pigeon'

#Example
#You only need to change :simple to :pubsub in client.rb and server.rb
receiver = Pigeon::ConsumerCommunication.new(:rpc, 'localhost')
receiver.communicator.listen('x')
receiver.communicator.subscribe do |info, properties, body|
  puts "[X] #{body}"
  "Server's response!"
end
```
***
#### Bônus
***

Framework implementado em python com a utilização do padrão de projeto strategy

Link: https://github.com/DSW-1-2017/PyPigeon