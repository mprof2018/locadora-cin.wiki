Um processo pode ser visto como o conjunto de atividades, ações e tarefas realizadas para a criação de algum produto (PRESSMAN, 2011).

Dentro desse contexto, podemos elencar as abordagens adotadas na concepção deste software.

Para gerenciar o projeto adotamos abordagem ágil, primando pela documentação sucinta, direcionando esforços para a concepção do produto e para entregas incrementais, as metodologias adotadas foram __Scrum__ e __Kanban__ para gerenciar o projeto, e dentro de uma perspectiva mais técnica, no que diz respeito ao desenvolvimento, utilizamos o **XP**.

* Adotamos o _**Scrum**_ no gerenciamento da equipe e na organização das atividades e entregas, definimos o _**Product Backlog**_, lista de atividades a serem realizadas, e dividimos os ciclos de entrega em _**Sprints**_ de 2 semanas, onde em cada _**Sprint**_ haveria uma entrega com valor real ao cliente.
* Utilizamos o quadro **_Kanban_** como forma de organizar em qual fase estaria cada atividade a ser executada dentro de uma _**Sprint**_, as fases são: _**To Do, In Progress, Done**_ e _**Closed**_.
* O **X**treme **P**rogramming foi adotado para compor caracteristicas desejáveis durante o desenvolvimento do projeto, tais como: _**releases**_ pequenas e utilização de testes automatizados para implementar e validar funcionalidades.

Além das técnicas ágeis o nosso projeto incorporou no nosso escopo a adoção de testes automatizados, cujo objetivo é guiar o desenvolvimento e garantir que mudanças de implementação não sejam acopladas a nenhuma __release__, quando estas tenham algum impacto negativo em funcionalidades já entregues ou até mesmo nas novas. 

Os testes adotados nesse projeto foram:

* **Teste Unitário** - Para o desenvolvimento dos testes unitários a equipe utilizou-se das recomendações da __ANSI/IEEE Std 1008-1987__ que define que o processo de teste de unidade é composto por 3 fases que são:
    1. _Perform the test planning_ - Realizar o plano de testes determinando um plano de abordagem geral, as 
    características e um refinamento do plano geral.
    2. _Acquire the test set_ - Projetar o conjunto de testes e implementar planos e projetos refinados.
    3. _Measure the test unit_ - Mensurar os testes unitários, executando os procedimentos de testes, checando a 
    terminação e avaliando o esforço de teste da unidade.
    Veja o fluxo de dados dos testes unitários na __figura 1__.

    ![fonte: IEEE Standard for Software Unit Testing](https://github.com/mprof2018/locadora-cin/blob/master/diagramas/dataflows-unit-test.png)

    [Fonte: IEEE Std 1008-1987]

     **Figura 1: _Major Dataflows of the Software Unit Testing Phase_**

* **Teste de aceitação** - Testes de aceitação são criados a partir de _user stories_ selecionadas durante a reunião do plano da iteração, o cliente especifica cenários para testar quando uma _user storie_ é corretamente implementada (WELLS, 2009).
Neste projeto adotamos os testes de aceitação para guiar algumas funcionalidades do desenvolvimento, essa metodologia de desenvolvimento guiado por comportamento também chamada de BDD ( Behavior-Driven-Development) foi uma das exigências do projeto.

    Para a concepção dos testes de comportamento a equipe adotou a ferramenta __behave__ que consiste na criação de cenários adotando o estilo de representação __Given-When-Then__, como pode ser visto na __figura 2__.

    ![Estilo BDD](https://github.com/mprof2018/locadora-cin/blob/master/diagramas/bdd-best-practices.png)

    [Fonte: GHAHRAI, 2018]

    _**Figura 2: Melhores Práticas BDD**_

* **Teste de Integração Continua** - Integração continua é uma prática de desenvolvimento de software onde os membros de um time integram seu trabalho frequentemente, cada integração é feita por um _build_ automatizado para detectar erros de integração o mais rápido possível (FOWLER, 2006).

    Para auxiliar a equipe neste processo resolvemos integrar o repositório do projeto com a ferramenta _**Travis CI**_, sempre que alguém da equipe faz alguma modificação no repositório, o Travis CI clona o repositório e cria um novo ambiente virtual, então realiza uma série de tarefas para construir e testar o código. Se uma ou mais destas tarefas falhar, o _**build**_ é considerado quebrado. Caso contrário o _**build**_ passa e o _**deploy**_ é realizado automaticamente no _**heroku**_.


### Referências
PRESSMAN, Roger S. Engenharia de Software: uma abordagem profissional. 7. ed. São Paulo: Pearson Makron Books, 2011.

WELLS, Don. Acceptance Tests. 2009. disponível http://www.extremeprogramming.org/rules/functionaltests.html. Acesso em 29 de janeiro de 2019. 

GHAHRAI, Amir. BDD Guidelines and Best Practices. 2018. disponível https://www.testingexcellence.com/bdd-guidelines-best-practices/. Acesso em 29 de janeiro de 2019. 

FOWLER, Martin. Continuous Integration. 2006. disponível  https://martinfowler.com/articles/continuousIntegration.html. Acesso em 29 de janeiro de 2019.