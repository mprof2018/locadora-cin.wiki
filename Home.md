## Introdução
O século XXI é caracterizado  pela popularização do acesso à rede mundial de computadores, a internet, pela maior parte das famílias brasileiras. Devido a isto, novas oportunidades de empreendimentos, nos mais diversos ramos de atividade surgem para explorar esse  mundo digital. 
A locadora Imperial é uma empresa do ramo de entretenimento que trabalha com a locação de vídeos. Ela iniciou todas as suas atividades com procedimentos manuais e permanece até os dias atuais sem nenhum software de gerência, apenas com planilhas e fichas, situação que a coloca em desvantagem em relação a seus concorrentes.

## Motivação

Observando o cenário tecnológico atual, a locadora Imperial percebeu que poderia solucionar diversas das  deficiências do seu dia-a-dia se tivesse um software de gerenciamento de suas atividades, e ainda poderia recuperar e aumentar o  escopo de clientes, caso oferecesse  o seu catálogo de filmes na internet. A indisponibilidade deste serviço tem sido uma das maiores reclamações dos seus usuários.
Em contrapartida e não menos importante seria possível otimizar o atendimento, gerenciamento simplificado e rápido do acervo e maior controle das diversas atividades da locadora.

## Problema

Por realizar todos os procedimentos administrativos de forma manual, a locadora Imperial sofre com diversos problemas decorrentes dessa forma de trabalho, por exemplo:

* Inconsistências nos mais diversos tipos de cadastros;
* Morosidade em recuperar dados em suas bases de dados;
* Complexidade em elaborar relatórios;
* Dificuldade em controlar o estoque;
* Entre outros; 

Um problema identificado que merece ser destacado e tratado à parte com ênfase, foi a redução no volume de locações em razão, entre outros, ao fato de muitos clientes terem migrados do sistema tradicional de locação de filmes, no qual o cliente se dirige fisicamente até o estabelecimento, para os sistemas online, onde empresas disponibilizam seu catálogo de filmes na web.  

## Escopo

O projeto visa o desenvolvimento de um sistema que irá gerenciar as atividades relacionadas a locação, devolução e reserva de itens de uma videolocadora.
Será desenvolvido em ambiente web com layout responsivo para que possa ser acessado sem desvios de configuração na camada de visão em ambiente mobile, além disso a aplicação deverá possibilitar a migração para diferentes SGBDs, assim como ser utilizado por outras empresas do mesmo ramo.


## Características da aplicação

A aplicação é disponibilizada para o cliente através de navegadores Web com comunicação do tipo Cliente-Servidor, possui controle de acesso para a maioria das suas funcionalidades, exceto as funcionalidades públicas. O template da aplicação é responsivo, se adaptando a dispositivos com diferentes resoluções de tela.

A aplicação foi concebida para o gerenciamento das atividades inerentes a locação de filmes em uma locadora. O sistema possui controle de acesso baseado em perfis, entre as funcionalidades restritas estão o controle de acervo, cadastro de fornecedores e cadastro de funcionários.

A aplicação permite a locação, bem como a devolução de filmes constantes no catálogo de filmes da empresa, nesse quesito o sistema possibilita personalizar datas individualizadas para cada item, assim como aceitar devoluções e pagamentos para itens específicos também.

Algumas informações são prioritárias de serem adicionadas para o correto funcionamento da aplicação, tais como:
* Cadastro de gêneros
* Cadastro de distribuidoras
* Cadastro de mídias
* Cadastro de Filmes

O sistema fará busca a API pública do **IMDB** de forma que os cadastros dos filmes possuam informações fiéis aos dados do orgão, além disso o sistema irá permitir recebimentos no cartão de crédito através da integração com o gateway de pagamento do pagseguro.

Assim o sistema foi concebido para atender aos requisitos elencados pelo cliente e outros que foram observados pela equipe de desenvolvimento do sistema para que o sistema precise de manutenções apenas para a adição de funcionalidades e correção de bugs que possam vir a surgir. 

Um vídeo demonstrativo e promocional está disponível no link a seguir [https://www.youtube.com/watch?v=1Ey-pVHhAtM&feature=youtu.be](https://www.youtube.com/watch?v=1Ey-pVHhAtM&feature=youtu.be)