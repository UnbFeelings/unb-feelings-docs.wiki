## Estado atual

O modelo utilizado como base para o projeto será o Scrum que é um framework para metodologias ágeis, com alguns aspectos do Kanban e do eXtreme Programming(XP).

O processo de construção do ​UnBFeelings da empresa ​ GoHorse+ ​ é composto por três macro-processos que se comunicam entre si. São eles: o processo de Desenvolvimento, de Medição e Análise e, por fim, o processo de Garantia da Qualidade.

Como método de avaliação para a definição dos critérios de avaliação e caracterização das práticas
realizadas pela Empresa GoHorse+ aplicou-se um método de avaliação inspirado no SCAMPI (Standard CMMI Appraisal Method for Process Improvement), ou seja, em cada prática proposta no estado desejado para o processo definido na empresa será mapeado com as seguintes siglas:

* **CD** - Completamente definido 
* **DG** - Definido em grande parte
* **PD** - Parcialmente definido
* **ND** - Não definido

### Processo de desenvolvimento

|Estado Desejado|Estado Atual|Diagnóstico|
|---------------|------------|-----------|
|Planejamento da Sprint|CD|O planejamento da Sprint está evidenciado no seguinte link: https://github.com/UnbFeelings/unb-feelings-docs/wiki/Planejamento---Sprint-01|
|Reunião diária|CD|Foi definido no tópico "2.1.1.4. Realizar Reunião com a Equipe" do Processo Geral|
|Revisão da Sprint|CD|Está definido no tópico "2.1.1.4. Revisar" do Processo geral| 
|Retrospectiva da Sprint|CD|Está definido no tópido "2.1.1.5. Realizar Retrospectiva" do Processo Geral|
|Papéis (P.O, Team, Scrum Master)|ND|O processo geral apresenta os responsaveis e participantes, mas não na nomeclatura de P.O, Team e Scrum Master como definido no estado desejado.|
|Teste|CD|Foi definido no tópico "2.1.1.4. Testar" do Processo Geral|
|Backlog do produto|CD|Esse artefato é gerado e definido no tópico "2.0.1.1. Requisitos ​(da release)" do Processo Geral|
|Backlog da sprint|CD|O artefato está definido no tópico "2.1.1.2 Planejar Sprint" do Processo Geral|
|Incremento do produto|CD|O Incremento do produto é um artefato dos tópico "2.1.1.3. Desenvolver" e "2.1.1.4. Testar" do Processo Geral|
|Pareamento|ND|Não foi encontrado nenhum documento que especifique que está sendo utilizado pareamento.|
|Integração contínua|ND|Não foi encontrado nenhum documento que especifique que está sendo utilizado CI.|
|Padronização do código|ND|Não foi encontrado nenhum documento que comprove que está sendo utilizado folha de estilo como PEP8 ou ESLint|
|Kanban|CD|Foi definido no documento [Estrutura organizacional do trabalho](https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Estrutura-Organizacional-e-de-Trabalho)|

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