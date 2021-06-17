<div align="right">
  <h3>Autor: Tallys Silva</h3>
</div>

###  Preparação

Com o intuito de auxiliar na conversão, houve a necessidade de implementar o padrão de projeto Strategy para permitir que uma família de algoritmos fosse separada, colocando em classes separadas e assim dando a possibilidade de deixar seus objetos intercambiavas fornecendo assim uma alternativa flexível à utilização da herança como modo de estender funcionalidades. Através disso, iniciou-se a modelagem do Diagrama de Classe da UML para o padrão Strategy.  A seguir está o diagrama.

  ![image](https://github.com/gabrielf7/DConvertido/blob/master/assets/estrutura_strategy.png) 

O modo de Strategy recomenda que você escolha uma classe que execute uma operação específica de várias maneiras diferentes e extraia todos
esses algoritmos em uma classe separada chamada estratégia. A classe original a é chamada de StrategyContexto onde a mesma vai delegar um trabalho para o objeto ao invés de executá-lo. Temos a classe StrategyConcreto também, onde a mesma tem como a função de implementar diferentes variações para um algoritmo que a StrategyContexto utiliza. Temos também a função  StrategyCliente o Cliente cria um objeto estratégia específico e passa ele para o contexto. O contexto expõe um setter que permite o cliente mudar a estratégia associada com contexto durante a execução.

<div align="right">
  <h3>Autor: João Gabriel</h3>
</div>

### Implementação

#### [/src/js/pd-comportamental/classes/StrategyContexto.js](https://github.com/gabrielf7/DConvertido/blob/master/src/js/pd-comportamental/classes/StrategyContexto.js)

```
export class StrategyContexto {
  constructor (fromCurrency, fromValue, toCurrency, toValue) {
    this.fromCurrency = fromCurrency;
    this.fromValue = fromValue;
    this.toCurrency = toCurrency;
    this.toValue = toValue;
  }

  setStrategy(strategy) {
    this.strategy = strategy;
  }

  setTexto(infoTexto) {
    this.infoTexto = infoTexto;
  }
 
  buscarTextoDoParConverter() {
    const resultParConverter = this.strategy.infoTexto(
      this.fromCurrency, this.fromValue
    );
    return this.infoTexto.innerText = resultParConverter;
  }

  buscarTextoDoParConvertido() {
    const resultParConvertido = this.strategy.infoTexto(
      this.toCurrency, this.toValue
    );
    return this.infoTexto.innerText = resultParConvertido;
  }
}

```

#### [/src/js/pd-comportamental/classes/StrategyConcreto.js](https://github.com/gabrielf7/DConvertido/blob/master/src/js/pd-comportamental/classes/StrategyConcreto.js)

```
export class StrategyConcreto {
  constructor() {
    this.pares = [{ par: "BTC"}, { par: "BRL"}];
  }

  infoTexto(name, valor) {
    let resultName = this.pares.find((elemento) => {
      return elemento.par === `${name}`;
    });
    
    if (resultName.par === 'BRL'){
      return `
        (${name}) - Valor: ${valor}
        A sigla BRL representa a moeda brasileira Real, que é a moeda corrente oficial da República Federativa do Brasil. Após sucessivas trocas monetárias, o Brasil adotou o real em 1 de julho de 1994, que, aliado à drástica queda das taxas de inflação, constituiu uma moeda estável para o país.
      `;
    }

    if (resultName.par === 'BTC'){
      return `
        (${name}) - Valor: ${valor}
        A sigla BTC representa a criptomoeda Bitcoin, que é uma criptomoeda descentralizada, sendo um dinheiro eletrônico para transações ponto-a-ponto. O primeiro artigo descrevendo uma implementação do Bitcoin foi apresentado em 2007 na lista de discussão The Cryptography Mailing por um programador ou grupo de programadores sob o pseudônimo Satoshi Nakamoto
      `;
    }

  }
}

```

#### [/src/js/pd-comportamental/index.cliente.js](https://github.com/gabrielf7/DConvertido/blob/master/src/js/pd-comportamental/index.cliente.js)

```
import { StrategyContexto } from "./classes/StrategyContexto.js";
import { StrategyConcreto } from "./classes/StrategyConcreto.js";

function StrategyCliente(
  fromCurrency, fromValue, toCurrency, toValue, 
  infoTexto01, infoTexto02
) {
  const contexto = new StrategyContexto(
    fromCurrency, fromValue, toCurrency, toValue
  );
  contexto.setStrategy(new StrategyConcreto());

  contexto.setTexto(infoTexto01);
  contexto.buscarTextoDoParConverter();

  contexto.setTexto(infoTexto02);
  contexto.buscarTextoDoParConvertido();
}

export function executarStrategyCliente(
  fromCurrency, fromValue, toCurrency, toValue, 
  infoTexto01, infoTexto02
) {
  return StrategyCliente(
    fromCurrency, fromValue, toCurrency, toValue, 
    infoTexto01, infoTexto02
  );
}

```
