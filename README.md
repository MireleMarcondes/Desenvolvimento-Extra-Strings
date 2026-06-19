# Calculadora de Operações Básicas com JavaScript

##  Descrição

Este projeto foi desenvolvido como atividade prática para exercitar a criação de funções em JavaScript e o uso de **template strings**.

A função recebe dois números como parâmetros e exibe no terminal os resultados das quatro operações matemáticas básicas:

* Soma
* Subtração
* Multiplicação
* Divisão

##  Tecnologias Utilizadas

* JavaScript
* OneCompiler

##  Estrutura do Projeto

```text
projeto/
└── script.js
```

##  Código

```javascript
function calcularOperacoes(num1, num2) {
    console.log(`${num1} + ${num2} = ${num1 + num2}`);
    console.log(`${num1} - ${num2} = ${num1 - num2}`);
    console.log(`${num1} x ${num2} = ${num1 * num2}`);
    console.log(`${num1} / ${num2} = ${num1 / num2}`);
}

calcularOperacoes(4, 5);
```

##  Saída Esperada

```text
4 + 5 = 9
4 - 5 = -1
4 x 5 = 20
4 / 5 = 0.8
```

##  Conceitos Praticados

* Criação de funções.
* Passagem de parâmetros.
* Operações matemáticas básicas.
* Template Strings.
* Uso de `console.log()`.

##  Aprendizados

Durante esta atividade foi possível compreender como funções podem receber valores de entrada, realizar cálculos e exibir resultados de forma dinâmica utilizando template strings, tornando o código mais organizado e reutilizável.

---

Projeto desenvolvido para fins educacionais durante os estudos de JavaScript.
