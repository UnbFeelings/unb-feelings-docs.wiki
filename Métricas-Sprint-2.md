## 1. Identificadores da Sprint

* Número da Sprint: 2
* Planejamento da Sprint: [Planejamento][Planejamento da Sprint]
* Data: 15/05/2018 até 22/05/2018

### 1.1 Responsáveis

Roger Lenke

### 1.2. Índice de Métricas

| Métrica | Coletada? | Justificativa |
|:--:|:--:|:--:|
|Percentual de aderência ao processo| ✔ | -- |
|Percentual de artefatos planejados concluídos por sprint| ✔ | -- |
|Percentual de métricas coletadas| ✔ | -- |
|Percentual de melhoria de métricas| ✔ | -- |
|Percentual de critérios de aceitação concluídos por feature| ❌ | A métrica só é coletada ao fim de uma release, como é definido no [plano de medição][Plano de Medição] |
|Percentual de histórias entregues por sprints|✔| -- |
|Percentual de código testado (APP)|✔| -- |
|Percentual de código testado (API)|✔| -- |
|Complexidade Ciclomática (APP) |✔| -- |
|Complexidade Ciclomática (API)|✔| -- |
|Número de erros referentes a folha de estilo proposta (APP)|✔| -- |
|Número de erros referentes a folha de estilo proposta (API)|✔| -- |
|Duplicação de código (APP)|✔| -- |
|Duplicação de código (API)|✔| -- |
|Percentual de endpoints documentados |✔| -- |
|Percentual de comentários no código* (APP)|✔| -- |
|Percentual de comentários no código* (API)|✔| -- |
|Burndown|✔| -- |
|Velocity|✔| -- |

* = Essa métrica foi coletada de maneira diferente a qual foi exigida no [Plano GQM].

## 2. Métricas Coletadas

* **Percentual de aderência ao processo**

A **quantidade de atividades planejadas para a sprint** foi coletada do conjunto de atividades definidas no [processo de desenvolvimento][processo de desenvolvimento].
A **quantidade de atividades realizadas** foi coletada com uma entrevista com um dos membros da equipe de desenvolvimento.

| Atividade | Realizada? |
|:--:|:--:|
|Elicitar Requisitos*|✔|
|Analisar Requisitos|✔|
|Refinar Requisitos|✔|
|Documentar Requisitos|✔|
|Validar Requisitos*|✔|
|Planejar Sprint|✔|
|Desenvolver|✔|
|Testar|✔|
|Realizar reunião com a equipe|✔|
|Revisar|✔|
|Realizar Retrospectiva|✔|

* A atividade de elicitação e de validação de requisitos não foram, de fato, realizadas, porque não houve a necessidade. 

**QPS = 11, QAR = 11; PAP = 11/11 * 100 => 100%**

---

* **Percentual de artefatos planejados concluídos por sprint**

A **quantidade de artefatos planejados** foi coletada do [Processo de Desenvolvimento][processo de desenvolvimento].
A **quantidade de artefatos concluídos** foi coletada deste repositório.

|Artefato|Concluído?|
|:--:|:--:|
|Backlog da Sprint|✔|
|Testes de Software|✔|
|Incremento de Software|✔|

**QAP = 3, QAC = 3. PAP = 3/3 * 100 = 100%**

---

* **Percentual de métricas coletadas**

A **quantidade de métricas planejadas** foi retirada do [Planejamento das Coletas][plano de medição] e do [Plano GQM][Plano GQM].

A **quantidade de métricas coletadas** foi retirada deste documento.

**No total, foi planejada a coleta de 18 métricas, de maneira que 18 foram realizadas. Logo, o percentual de métricas coletadas foi de QMC / QMP *100 => 18/18 * 100 = 100%.**

---

* **Percentual de melhoria de métricas**

As métricas que se mantiveram aceitáveis ou que melhoraram estão descritas na tabela abaixo. As métricas não citadas ou não melhoraram, ou se mantiveram ruins.

|Métrica|Valor Sprint Anterior| Valor Atual|
|:--:|:--:|:--:|
|Percentual de aderência ao processo|90%|100%|
|Percentual de artefatos planejados concluídos por sprint|66%|100%|
|Percentual de métricas coletadas|92%|100%|
|Percentual de melhoria de métricas|--|72.2%|
|Percentual de código testado (API)|0%|86.832%|
|Complexidade Ciclomática (APP)|1.26|1.27|
|Complexidade Ciclomática (API)|1.63|1.58|
|Número de erros referentes a folha de estilo proposta|0%|0%|
|Duplicação de código (APP)|0%|0%|
|Duplicação de código (API)|0%|0%|
|Percentual de endpoints documentados|84%|87.5%|
|Burndown|--| Entregas ao longo da semana|
|Velocity|8|9|

PMM = QMM / QTM * 100 => (13/18) * 100 = 72.2%

---


* **Percentual de histórias entregues por sprints**

A **quantidade de histórias planejadas** foi retirada do [Planejamento da Sprint][Planejamento da Sprint].

A **quantidade de histórias concluídas** foi retirada do [Repositório da API][Repositório da API] e do [Repositório do APP][Repositório do APP].

|Artefato|Concluído?|
|:--:|:--:|
|US 01 (backend)|✔|
|US 02 (backend)|✔|
|US 03 (backend)|❌|
|US 03 (frontend)|✔|
|US 04 (backend)|✔|
|US 04 (frontend)|❌|
|US 05 (frontend)|❌|
|US 06 (backend)|❌|
|US 06 (frontend)|❌|
|US 07 (backend)|❌|
|US 07 (frontend)|❌|
|US 08 (backend)|❌|
|US 08 (frontend)|❌|
|US 09 (backend)|❌|
|US 09 (frontend)|❌|
|US 010 (backend)|❌|
|US 010 (frontend)|❌|

**PHE = QHC / QHP * 100 => 4 / 17 * 100 = 23.52%**

---

* **Percentual de código testado**

O percentual de código testado foi obtido da análise a partir da ferramenta incluída na integração contínua, o [coveralls][coveralls].

**A cobertura de testes no [Repositório do APP][Repositório do APP] é de 38% na branch develop.**

**A cobertura de testes no [Repositório da API][Repositório da API] é de 86.832% na branch develop.**

---

* **Complexidade Ciclomática**

A complexidade ciclomática foi obtida através da análise na ferramenta [Sonar][Sonar].

**No [Repositório do APP][Repositório do APP] a ferramenta reportou uma complexidade ciclomática de 180, dividida em 141 métodos, caracterizando uma complexidade de 1.27 por método.**

**No [Repositório da API], a ferramenta reportou uma complexidade ciclomática de 149, dividida em 94 métodos, caracterizando uma complexidade de 1.58 por método.**

---

* **Número de erros referentes a folha de estilo proposta**

O número de erros foi obtido através da análise realizada pela ferramenta [eslint][eslint] incluída na integração contínua.

**O número de erros encontrados pelo [eslint][eslint] no [Repositório do APP][Repositório do APP] foi 0**.

**Não há folha de estilo configurada na integração contínua do [Repositório da API][Repositório da API]**.

---

* **Duplicação de código**

A porcentagem de duplicação de código foi obtida através da análise realizada pela ferramenta [sonar][sonar].

**No [Repositório do APP], não foram encontrados blocos de código duplicado segundo a análise da ferramenta [sonar]**.

**No [Repositório da API], também não foram encontrados blocos de código duplicado.**

---

* **Percentual de endpoints documentados**

A quantidade de endpoints documentados foi obtida da documentação da [API][Repositório da API] no _Swagger_.

A quantidade total de endpoints foi obtida também no _Swagger_.

<b>PED = QED / QTD * 100 => 21 / 24* 100 = 87.5%</b>

---

* **Percentual de comentários no código**

A métrica total de percentual de comentários no código foi obtida após a análise na ferramenta [sonar][Sonar].

**No [Repositório do APP][Repositório do APP], há um total de 1442 linhas de código, sendo 86 a quantidade de linhas comentadas, o que caracteriza um percentual de 5.6% de comentários de código.**

**No [Repositório da API], há um total de 1935 linhas de código, sendo 775 a quantidade de linhas comentadas, o que caracteriza um percentual de 28.6% de comentários de código.**

---

* **Burndown**

O gráfico burndown foi adquirido do [Repositório da API][Repositório da API] e do [Repositório do APP][Repositório do APP].

**Burndown Repositório APP**

[[images/bapp-sprint2.PNG]]

**Burndown Repositório API**

[[images/bapi-sprint2.PNG]]

---

* **Velocity**

O velocity foi calculado com a soma dos pontos concluídos por Sprint dividido pela quantidade de sprints. Ele foi obtido diretamente dos repositórios da [api][Repositório da API] e do [app][Repositório do APP]. **PC** representa a quantidade de pontos concluídos até aquela sprint, e **QP** representa o número de sprints.

[[images/velocitysp2.PNG]]

**Velocity = PC / QP => 17 / 2 = 8.5**

---

## 3. Análise

| Métrica | Resultado | Análise segundo indicador |
|:--:|:--:|:--:|
|Percentual de aderência ao processo| 100% | ÓTIMO |
|Percentual de artefatos planejados concluídos por sprint| 100% | ÓTIMO |
|Percentual de métricas coletadas | 100% | ÓTIMO |
|Percentual de melhoria de métricas| 72.5% | BOM|
|Percentual de histórias entregues por sprints| 23.52%| RUIM |
|Percentual de código testado (APP)| 38% | RUIM |
|Percentual de código testado (API)| 86% | BOM |
|Complexidade ciclomática (APP) | 1.27 | ÓTIMO |
|Complexidade ciclomática (API) | 1.58 | ÓTIMO |
|Número de erros referentes a folha de estilo proposta (APP) | 0 | ÓTIMO |
|Número de erros referentes a folha de estilo proposta (API)* | -- |--|
|Duplicação de código (APP) | 0 | Não há indicador |
|Duplicação de código (API) | 0 | Não há indicador |
|Percentual de endpoints documentados| 87.5% | BOM |
|Percentual de comentários no código (APP)** | 5.6% (TOTAL) | --|
|Percentual de comentários no código (API)** | 28.6% (TOTAL) | -- |

\* = Não existe folha de etilo configurada na integração contínua da API.

** = A coleta destas métricas foi feita de maneira diferente a qual exigida no [Plano GQM]. Por isto, sua análise não foi possível.

---

[Plano de Medição]:https://github.com/UnbFeelings/unb-feelings-docs/wiki/Plano-de-Medi%C3%A7%C3%A3o
[Plano GQM]:https://github.com/UnbFeelings/unb-feelings-docs/wiki/GQM  
[Apolo]:https://github.com/orgs/UnbFeelings/teams/apolo
[Template para resultado de métricas por sprint]:https://github.com/UnbFeelings/unb-feelings-docs/wiki/Template-para-Resultados-de-Coleta-de-M%C3%A9tricas-por-Sprint
[processo de desenvolvimento]:https://github.com/UnbFeelings/unb-feelings-docs/wiki/Processo#2-processo-do-ciclo-de-desenvolvimento
[Planejamento da Sprint]:https://github.com/UnbFeelings/unb-feelings-docs/wiki/Planejamento---Sprint-02
[Repositório da API]:https://github.com/UnbFeelings/unb-feelings-api
[Repositório do APP]:https://github.com/UnbFeelings/unb-feelings-web-app
[Revisão e Retrospectiva da Sprint]:https://github.com/UnbFeelings/unb-feelings-docs/wiki/Revis%C3%A3o-Retrospectiva-da-Sprint-2
[coveralls]:https://coveralls.io/github/UnbFeelings/
[sonar]:https://www.sonarqube.org/
[eslint]:https://eslint.org/
[7cfd9cbc1a]:https://github.com/UnbFeelings/unb-feelings-api/tree/7cfd9cbc1a16478e38080a0dc92f43711b5e0695