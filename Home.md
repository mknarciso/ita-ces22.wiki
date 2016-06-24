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

Neste exercício foram aproveitadas as classes fornecidas em sala de aula: WebRetriever, que faz a interface com a web, e WebServe, que faz a interface com o browser.
Foram implementadas modificações no método de resposta da WebRetriever, para que fosse gerada uma string, e não impresso diretamente no console.
O método de resposta da WebServe também foi modificado, para transformar a request recebida em host + request, esses dados foram passados a um objeto WebRetriever, que retorna a string de resposta. Essa string é então enviada ao browser.

## Exercício 6

+ Execute a solução do problema do produtor e consumidor com vários consumidores concorrentes.

O algoritmo foi implementado para diversos consumidores e para diversos produtores concorrentes, operando em um mesmo marketplace (buffer). Com o uso de Threads, os inventários fornecidos pelos produtores não obedecem uma ordem cronológica, bem como os produtos recolhidos pelos consumidores. O programa foi modelado de forma a que cada consumidor saia com um pacote de produtos dentre os disponíveis, o que determina a finalização de cada pacote é o char espaço.

## Exercício 7

+ Criar testes para a calculadora utilizando Junit.

Foram implementados testes para as principais operações da engine da calculadora: Inserção de dígito, Adição, Subtração, Multiplicação, Divisão e Clear. Para a divisão foi testada inclusive a divisão por zero, onde se espera uma exceção.  

## Exercício 8

+ Criar um programa para os seguintes padrões: Fábrica, Fábrica abstrata ou Builder; Ponte; e Mediador.

Foram implementados 3 programas com testes para os padrões solicitados.

+ Fábrica

Foi criado uma fábrica de aviões, que podem ter vários modelos ou submodelos, implementados através de classes e subclasses.

+ Bridge

Foi implementando um sistema para conexão entre diversos dispositivos e diversos controladores, com características comuns (por exemplo volume), e outras diferenciáveis, tanto a partir do dispositivo como do controlador.

+ Mediador

Foi montado um sistema básico de entrega de SMS para operadoras. Os usuários enviam mensagens à operadora com o destinatário, e podem solicitar à operadora mensagens endereçadas a eles. A operadora além de entregar as mensagens arquiva tanto as não entregues como as já entregues.

+ Referências

Mediator: [https://www.youtube.com/watch?v=8DxIpdKd41A](https://www.youtube.com/watch?v=8DxIpdKd41A)

Bridge: [https://www.youtube.com/watch?v=9jIgSsIfh_8](https://www.youtube.com/watch?v=9jIgSsIfh_8)

Factory: [https://www.youtube.com/watch?v=ub0DXaeV6hA](https://www.youtube.com/watch?v=ub0DXaeV6hA)

## Vídeos

+ 2º Bimestre:

Testes em Junit na Calculadora (Exercício 7): [https://youtu.be/q6aF7BypAOQ](https://youtu.be/q6aF7BypAOQ)

Implementações com Design Patterns (Exercício 8): [https://youtu.be/zUEG0FG6qnU](https://youtu.be/zUEG0FG6qnU)


+ 1º Bimestre:

Interface gráfica da calculadora: [https://youtu.be/XAB1vhxVHMo](https://youtu.be/XAB1vhxVHMo)

Proxy em funcionamento (Exercício 5): [https://youtu.be/V2ghomHixKc](https://youtu.be/V2ghomHixKc)

## Projeto Boot

+ Commits: [https://github.com/adautobraz/ProjetoBoot/commits/master](https://github.com/adautobraz/ProjetoBoot/commits/master)
+ Wiki: [https://github.com/mknarciso/ProjetoBoot/wiki](https://github.com/mknarciso/ProjetoBoot/wiki)

## Projeto Final

+ Commits: [https://github.com/escolapirata/pirate-landing](https://github.com/escolapirata/pirate-landing)
+ Versão estável: [http://www.escolapirata.com](http://www.escolapirata.com/)
+ Versão desenvolvimento: [https://pirata-landing-mknarciso.c9users.io/](https://pirata-landing-mknarciso.c9users.io/)
