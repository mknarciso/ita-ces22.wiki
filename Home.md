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

## Exercício 4

+ Modifique a calculadora de modo a incluir tratamento de exceções.

O código foi modificado de forma a contemplar alguns Try/Catch. Inicialmente foram implementados os tratamentos de erro para divisão por zero e para operação desconhecida.

## Exercício 5

+ Implemente uma aplicação proxy que intermedia a comunicação entre um browser e a web.

O exercício encontra-se ainda em execução. Apesar de ambas as interfaces, de comunicação com a web, e de comunicação com o browser estarem funcionando perfeitamente, a troca de informações entre ambas está com um bug ainda não identificado, possivelmente gerado na conversão de char[] para byte[], no momento de geração do OutputStream.

## Exercício 6

+ Execute a solução do problema do produtor e consumidor com vários consumidores concorrentes.

O algoritmo foi implementado para diversos consumidores e para diversos produtores concorrentes, operando em um mesmo marketplace (buffer). Com o uso de Threads, os inventários fornecidos pelos produtores não obedecem uma ordem cronológica, bem como os produtos recolhidos pelos consumidores. O programa foi modelado de forma a que cada consumidor saia com um pacote de produtos dentre os disponíveis, o que determina a finalização de cada pacote é o char espaço.

## Vídeos

+ Interface gráfica da calculadora: [https://youtu.be/C2Ar9jpKjgc](https://youtu.be/C2Ar9jpKjgc)

## Projeto Boot

+ Commits: [https://github.com/adautobraz/ProjetoBoot/commits/master](https://github.com/adautobraz/ProjetoBoot/commits/master)
+ Wiki: [https://github.com/mknarciso/ProjetoBoot/wiki](https://github.com/mknarciso/ProjetoBoot/wiki)

