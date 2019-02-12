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

## Características da aplicação

A aplicação é disponibilizada para o cliente através de navegadores Web com comunicação do tipo Cliente-Servidor, possui controle de acesso para a maioria das suas funcionalidades, exceto as funcionalidades públicas. O template da aplicação é responsivo, se adaptando a dispositivos com diferentes resoluções de tela.

A aplicação foi concebida para o gerenciamento das atividades inerentes a locação de filmes em uma locadora. O sistema possui controle de acesso baseado em perfis de acesso, só sendo possível acessar a algumas funcionalidades se o login for tiver o perfil de acesso que assim permita. Entre as funcionalidades restritas estão o controle de acervo, cadastro de fornecedores e cadastro de funcionários.

A aplicação permite a locação, bem como a devolução de filmes constantes no catálogo de filmes da empresa. A locação é iniciada com a apresentação dos itens pelo cliente a um atendente que pode adicionar ou remover itens da locação em curso, passando para o cliente o total para cada locação e o prazo previsto para a devolução. Na devolução o atendente recepciona os itens, busca a locação e vai dando baixa nos itens devolvidos. Após a devolução dos itens é realizado o cálculo dos valores, tendo como base o valor inicial da locação e possíveis acréscimos ou descontos concedidos aos clientes. A partir desse momento o cliente recebe o pagamento e encerra a devolução, movimentando o caixa.

O sistema possui alguns cadastros que são necessários antes dos processos acima, tais como: gênero, distribuidoras, mídias, clientes, dependentes. Cadastros como os de gênero e mídias poderiam ser estaticamente feitos direto em banco, só que poderiam acabar por congelar o sistema visto que ser surgissem novos gêneros e mídias novas para a disponibilização de filmes seria necessária uma nova manutenção no sistema para atender a esse requisito. Assim esse sistema pode atender ainda por mais tempo as mudanças que podem ocorrer no negócio. Ainda sobre mídias, um cadastro estático seria ainda mais danoso, visto que o cliente que solicitou que o valor a ser cobrado estará associado ao tipo de mídia locada, o que poderia ocasionar a não atualização dos valores dos itens reservados sem uma futura manutenção no sistema, bem como permitir a inserção de novas mídias.

Assim o sistema foi concebido para atender aos requisitos elencados pelo cliente e outros que foram observados pela equipe de desenvolvimento do sistema para que o sistema precise de manutenções apenas para a adição de funcionalidades e correção de bugs que possam vir a surgir. A aplicação foi desenvolvida para que o cliente possa acessar o mesmo via navegadores atuais e navegadores de dispositivos móveis.
