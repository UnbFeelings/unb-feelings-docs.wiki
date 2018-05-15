## Estado atual

O modelo utilizado como base para o projeto será o Scrum que é um framework para metodologias ágeis, com alguns aspectos do Kanban e do eXtreme Programming(XP).

O processo de construção do ​UnBFeelings da empresa ​ GoHorse+ ​ é composto por três macro-processos que se comunicam entre si. São eles: o processo de Desenvolvimento, de Medição e Análise e, por fim, o processo de Garantia da Qualidade.

Como método de avaliação para a definição dos critérios de avaliação e caracterização das práticas
realizadas pela Empresa GoHorse+ aplicou-se um método de avaliação inspirado no SCAMPI (Standard CMMI Appraisal Method for Process Improvement), ou seja, em cada prática proposta no estado desejado para o processo definido na empresa será mapeado com as seguintes siglas:

* **CI** - Completamente implementado 
* **IG** - Implementado em grande parte
* **PI** - Parcialmente Implementado
* **NI** - Não implementado

### Processo de desenvolvimento

|Estado Desejado|Estado Atual|Diagnóstico|
|---------------|------------|-----------|
|Planejamento da Sprint|CI|O planejamento da Sprint está evidenciado no seguinte link: https://github.com/UnbFeelings/unb-feelings-docs/wiki/Planejamento---Sprint-01|
|Reunião diária|NI|Reuniões diárias não são implementadas. Sugere-se que esse rito ágil seja seguido com outra abordagem regular|
|Revisão da Sprint|PI|Artefato gerado proposto pelo processo atual é “Backlog da sprint refinado”. O estado ideal define um “Backlog do Produto revisado” , o que no contexto da metodologia ágil é o mais adequado| 
|Retrospectiva da Sprint|NI|Como a sprint ainda não foi finalizada, não há como concluir sobre a realização de retrospectiva da mesma|
|Papéis (P.O, Team, Scrum Master)|NI|O processo atual prevê papéis dentro do time de desenvolvimento, porém não está sendo seguido já que não há membros alocados na documentação.|
|Teste|PI|A cobertura do teste está em 35% o que seria uma nota C de acordo com o GQM.|
|Backlog do produto|CI|O Backlog do produto está evidenciado por meio desse link : https://github.com/UnbFeelings/unb-feelings-docs/wiki/Backlog-do-Produto|
|Backlog da sprint|CI|Há evidências do uso do Kanban para acompanhar as atividades definidas no backlog da sprint.|
|Incremento do produto|NI|No dado momento, 14/05/2018 às 22h , não há nenhuma issue em “Done” no Kanban usado.|
|Pareamento|IG|Existe a evidência de commit utilizando co-authored, o que indica a ocorrência de pareamento.|
|Integração contínua|CI|Utiliza-se a ferramenta Travis para realização da integração contínua|
|Padronização do código|IG|Utiliza-se do pep8 para o código do back-end e a configuração do ESLint no front-end|
|Kanban|PI|O Kanban é implementado nesse link: https://github.com/UnbFeelings/unb-feelings-web-app/wiki#boards?repos=125416175,125415509 Não existe evidência da utilização do Kanban pelo repositório do Frontend, conforme o link: https://github.com/UnbFeelings/unb-feelings-web-app#boards?repos=125416175 Sugere-se a aplicação do Kanban para melhor organização da equipe.|

![desenvolvimento](https://user-images.githubusercontent.com/14116020/40031939-68fc3452-57c8-11e8-94b6-4c673ab8045a.png)

### Processo de Requisitos

|Estado Desejado|Estado Atual|Diagnóstico|
|---------------|------------|-----------|
|Elicitação de Requisitos|CI|Evidenciado no backlog da Release 2, o seguinte link redireciona para a documentação dos mesmos: https://bit.ly/2Kqmcz3|
|Descrição das features|CI|Existe a evidência da descrição das features selecionadas para a Release 2.|
|Descrição das user stories|CI|Descritas nas issues, com a aplicação das estimativas de cada User Story.|

![requisitos](https://user-images.githubusercontent.com/14116020/40031941-6946b568-57c8-11e8-89ae-432875b15673.png)

### Processo de Medição e Análise

|Estado Desejado|Estado Atual|Diagnóstico|
|---------------|------------|-----------|
|Template de objetivos|NI|Sugere-se a criação desse novo artefato.|
|Plano de Medição|CI|Há evidências de um plano de medição por meio desse link: https://github.com/UnbFeelings/unb-feelings-docs/wiki/Plano-de-Medi%C3%A7%C3%A3o|
|Folha de abstração GQM|NI|Não há evidência da folha de abstração no documento de GQM.|
|Nível conceitual (objetivos)|CI|Está presente no documento de GQM.|
|Nível operacional (questões)|CI|Está presente no documento de GQM.|
|Nível quantitativo (métricas)|CI|Está presente no documento de GQM.|
|Plano de medição|IG|Evidenciado desde a Release 1, falta só um pequeno tópico de planejamento da coleta das métricas|
|Template de coleta de métricas|CI|Presente no documento https://github.com/UnbFeelings/unb-feelings-docs/wiki/Template-para-Resultados-de-Coleta-de-M%C3%A9tricas-por-Sprint|

![medição](https://user-images.githubusercontent.com/14116020/40031940-691e9fd8-57c8-11e8-8548-bfc1013d438d.png)

## Referências
* [ Diagnostico ER - IDEAL, CMMI, SCAMPI - Um estudo de caso](http://www.lbd.dcc.ufmg.br/colecoes/sbqs/2005/013.pdf)