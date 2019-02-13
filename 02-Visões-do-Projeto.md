### Visão Comportamental

Para demonstrar a visão de análise do projeto a nossa equipe elaborou os diagramas comportamentais correspondentes as funcionalidades mais sensíveis do sistema: **locação**, **devolução** e **reserva**, abaixo seguem os arquivos.

1. [UC - Locação](https://raw.githubusercontent.com/mprof2018/locadora-cin/master/diagramas/Caso-de-Uso-da-Locacao.pdf)
2. [UC - Devolução](https://raw.githubusercontent.com/mprof2018/locadora-cin/master/diagramas/Caso-de-Uso-da-Devolucao.pdf)
3. [UC - Reserva](https://raw.githubusercontent.com/mprof2018/locadora-cin/master/diagramas/Caso-de-Uso-da-Reserva.pdf)

### Visão Lógica

Com relação a composição dos **models**, camada responsável pelo mapeamento e persistência dos dados da aplicação, utilizamos a ferramenta [Graph models](https://django-extensions.readthedocs.io/en/latest/graph_models.html) para gerar o diagrama, como visto na imagem a seguir.

[![Diagrama Lógico](https://raw.githubusercontent.com/mprof2018/locadora-cin/master/diagramas/diagrama-locadora.png)](https://raw.githubusercontent.com/mprof2018/locadora-cin/master/diagramas/diagrama-locadora.png)

### Visão de Implantação

De acordo com a literatura a visão de implantação define os aspectos físicos relacionados a implantação de um sistema, no contexto deste trabalho iremos apresentar o fluxo envolvido no processo de implantação de uma release.

![Visão de Implantação](https://raw.githubusercontent.com/mprof2018/locadora-cin/master/diagramas/visao-implantacao.png)

O fluxo de implantação é:
1. O Programador submete o código da release ao repositório;
2. O repositório está relacionado com a ferramenta de integração continua Travis-CI;
3. Se o código passar pelo teste o heroku percebe que há alterações no repositório e faz o deploy automático;
4. O Sistema fica disponível ao cliente.