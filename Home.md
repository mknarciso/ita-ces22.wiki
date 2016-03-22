Este repositório tem como objetivo disponibilizar os exercícios executados por conta do curso de Programação Orientada a Objetos (CES-22) do primeiro semestre profissional de Engenharia de Computação do ITA.

## Exercício 1

+ Implementar o programa da calculadora.
+ Desenvolver utilizando o Eclipse e o Git/Github.

Este exercício foi realizado com base nos códigos fornecidos em sala de aula, implementando os métodos Clear, Digit e Display.

## Exercício 2

+ Crie uma nova subclasse triangulo. Documente este exercício no teu wiki. Mostre como o uso de subclasses pode facilitar a introdução de modificações nos programas.

Este exercício foi desenvolvido sobre a Classe Shapes, já fornecida. Foi adicionada a sublclasse triangle, e implementada a passagem de parâmetros (tamanhos) pelo método.

As subclasses são extremamente úteis para manter a coesão do código e evitar quebras ao implementar mudanças de código que afetem mais de uma classe/subclasse. Ao centralizar o código comum na implementação nas classes "pais", com uma única edição as alterações já estão disponíveis a todos as classes "filhas".

## Exercício 3

+ Modifique o código da classe time de modo a oferecer a propriedade de encapsulamento. Discuta as vantagens dessas modificações.

Foi realizado o encapsulamento dos atributos da classe time (hour e minute), de modo que os mesmos passam a ser acessíveis apenas a partir dos métodos, tanto para leitura como para escrita. Isso é uma grande vantagem, pois permite mudanças na implementação interna da classe, sem que os usuários da classe sejam afetados, também é uma forma mais segura de se trabalhar, pois sabemos exatamente o que será acessível na classe. Forma implementados os métodos setHour, setMinute, setTime, getHour, getMinute e printTime.
