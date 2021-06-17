<div align="right">
  <h3>Autor: João Gabriel</h3>
</div>

### Preparação
Para facilitar a conversão surgiu a iniciativa de implementar o padrão de projeto builder, que ajudará a separar adequadamente as etapas de criação do objeto, na qual fornece o valor convertido. Por essa observação, deu-se início a modelagem do diagrama de classe da UML, visando mostrar as relações entre as classes e suas operações. A seguir temos o diagrama que apresenta as classes usadas no projeto, referente a esse padrão, onde após isso é detalhado todas as relações contida nele na aplicação. 

![](https://github.com/gabrielf7/DConvertido/blob/master/assets/Diagrama%20de%20Classe.png)

Como é visto no diagrama existe três classes que compõe esse padrão de projeto, a primeira refere-se a classe "BuilderConcreto" com a existência de quatro atributos e três operações, tendo em vista a sua finalidade de prover diferentes implementações na construção do objeto, ela mantém uma relação com a classe "Diretor" através da cardinalidade N para 1, na qual indica o N a diversas maneiras de implementar o objeto por meio de apenas uma classe "Diretor", ou seja, para esse projeto ela vai receber os atributos vindo usuário e do sistema, como valor a ser convertido (Usuário) e alguns requisitos de exibição a ser considerados na aplicação (Sistema). Pensando nisso, a segunda classe "Diretor" mantém consigo métodos na qual as etapas de construção são chamadas, isso quer dizer que a possibilidade de criar e reutilizar configurações exclusivas dos produtos, para esse caso o método produzirCalc(). Por fim, vimos a terceira classe "Produto" servindo como base para produzir a lógica de geração de valor do produto, a conversão.


### Implementação

#### [/src/js/pd-criacional/classes/BuilderConcreto.js](https://github.com/gabrielf7/DConvertido/blob/master/src/js/pd-criacional/classes/BuilderConcreto.js)

```
export class BuilderConcreto {
  constructor(value, toValue, fromCurrency, toCurrency) {
    this.value = value;
    this.toValue = toValue;
    this.fromCurrency = fromCurrency;
    this.toCurrency = toCurrency;
    this.reset();
  }

  reset() {
    this.produto = new Produto();
  };

  produzirCalc() {
    fetch(`https://free.currconv.com/api/v7/convert?apiKey=3ccabbdf79b2847ab9fe&q=${this.fromCurrency.value}_${this.toCurrency.value}&compact=y`)
    .then((response) => response.json())
    .then((rate) => { 
      this.toValue.value = (
        this.value * rate[`${this.fromCurrency.value}_${this.toCurrency.value}`].val
      ).toFixed(8)
    })
    .catch((e) => console.log(e));

    this.produto.parteProduto.push(this.toValue.value);
  };

  getProduto() {
    var resultadoProduto = this.produto;
    this.reset();
    return resultadoProduto;
  };
}

```

#### [/src/js/pd-criacional/classes/BuilderDiretor.js](https://github.com/gabrielf7/DConvertido/blob/master/src/js/pd-criacional/classes/BuilderDiretor.js)

```
export class Diretor {
  constructor() {
    this.parts = [];
  }

  setBuilder(builder) {
    this.builder = builder;
  };

  buildConversao() {
    this.builder.produzirCalc();
  };
}

```

#### [/src/js/pd-criacional/classes/BuilderProduto.js](https://github.com/gabrielf7/DConvertido/blob/master/src/js/pd-criacional/classes/BuilderProduto.js)

```
export class Produto {
  constructor() {
    this.parteProduto = [];
  }

  ConverterValores() {
    return this.parteProduto[0];
  };
}

```

#### [/src/js/pd-criacional/index.cliente.js](https://github.com/gabrielf7/DConvertido/blob/master/src/js/pd-criacional/index.cliente.js)

```
import { BuilderConcreto } from './classes/BuilderConcreto.js';
import { Diretor } from './classes/BuilderDiretor.js';

function BuilderCliente(diretor, value, toValue, fromCurrency, toCurrency) {
  var builder = new BuilderConcreto(value, toValue, fromCurrency, toCurrency);
  diretor.setBuilder(builder);

  diretor.buildConversao();
  builder.getProduto().ConverterValores();
}

export function executarBuilderCliente(
  value, toValue, fromCurrency, toCurrency
) {
  var diretor = new Diretor();
  return BuilderCliente(diretor, value, toValue, fromCurrency, toCurrency);
}

```



