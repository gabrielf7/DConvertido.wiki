###  Preparação

Com o intuito de auxiliar na conversão, houve a necessidade de implementar o padrão de projeto Strategy para permitir que uma família de algoritmos fosse separada, colocando em classes separadas e assim dando a possibilidade de deixar seus objetos intercambiavas fornecendo assim uma alternativa flexível à utilização da herança como modo de estender funcionalidades. Através disso, iniciou-se a modelagem do Diagrama de Classe da UML para o padrão Strategy.  A seguir está o diagrama.

  ![image](https://github.com/gabrielf7/DConvertido/blob/master/assets/estrutura_strategy.png) 

O modo de Strategy recomenda que você escolha uma classe que execute uma operação específica de várias maneiras diferentes e extraia todos
esses algoritmos em uma classe separada chamada estratégia. A classe original a é chamada de StrategyContexto onde a mesma vai delegar um trabalho para o objeto ao invés de executá-lo. Temos a classe StrategyConcreto também, onde a mesma tem como a função de implementar diferentes variações para um algoritmo que a StrategyContexto utiliza. Temos também a função  StrategyCliente o Cliente cria um objeto estratégia específico e passa ele para o contexto. O contexto expõe um setter que permite o cliente mudar a estratégia associada com contexto durante a execução.

