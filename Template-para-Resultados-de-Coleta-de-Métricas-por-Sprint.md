## 1. Resultados de Coleta de Métricas por Sprint

O Resultado de Coleta de Métrica por Sprint é o resultado obtido após a coleta das métricas de cada sprint. Eles relatórios servem para realizar o acompanhamento da saúde do projeto durante as sprints, além de servirem de insumos para possíveis melhorias [Processo do Projeto][Processo do Projeto], [Auditorias][Auditorias] ou também melhorias no [Desenvolvimento][Desenvolvimento].

---

## 2. Template para Resultados de Coleta de Métricas por Sprint
### 2.1 Identificadores da Sprint

Deve-se identificar a sprint pelo seu número dentro da iteração e também _linkar_ seu artefato de planejamento, além de indicar qual a data na qual a sprint foi realizada.

Exemplo:
* _Número da Sprint: 1_
* _Planejamento da Sprint: [Planejamento](https://)_
* _Data: 13/05/2018 até 21/05/2018_

#### 2.1.1 Responsáveis

Deve-se identificar o responsável/responsáveis pelas coletas das métricas desta Sprint.

Exemplo:

* _Roger Lenke_ 
  - _Métrica A_
  - _Métrica B_

* _ Responsável Genérico_ 
  - _Métrica X_
  - _Métrica Y_

#### 2.1.2 Índice de Métricas

Deve-se identificar, com uma tabela, quais das métricas definidas no [Plano GQM][Plano GQM] foram coletadas nesta sprint, justificando aquelas as quais não foram coletadas.

| Métrica | Coletada? | Justificativa |
|:--:|:--:|:--:|
|Percentual de aderência ao processo| ✔ | -- |
|Percentual de artefatos planejados concluídos por sprint| ❌ | Não foram planejados artefatos para esta Sprint |
|Percentual de métricas coletadas|||
|Percentual de melhoria de métricas|||
|Percentual de critérios de aceitação concluídos por feature|||
|Percentual de histórias entregues por sprints|||
|Percentual de código testado|||
|Complexidade Ciclomática|||
|Número de erros referentes a folha de estilo proposta|||
|Duplicação de código|||
|Percentual de endpoints documentados|||
|Percentual de comentários no código|||
|Burndown|||
|Velocity|||

### 2.2 Métricas Coletadas

Para cada métrica coletada, deve ser descrito o seu método de coleta e seu resultado.

Exemplo:

* **Percentual de métricas coletadas**

O conjunto de métricas planejadas (QMP) foi obtido de acordo com o Planejamento da Sprint.  
O conjunto de métricas coletadas (QMC) foi obtido de acordo com este documento.  

**Resultado**: PMC = QMC/QMP * 100 => PMC = 10 / 15 * 100 = 66%.

### 2.3 Análise

Para cada métrica coletada, deve ser feita uma comparação de seu resultado com os indicadores definidos no [Plano GQM][Plano GQM].

| Métrica | Resultado | Análise segundo indicador |
|:--:|:--:|:--:|
|Percentual de métricas coletadas| 66% | BOM |


[Processo do Projeto]:https://github.com/UnbFeelings/unb-feelings-docs/wiki/Processo
[Auditorias]:https://github.com/UnbFeelings/unb-feelings-GQA  
[Desenvolvimento]:https://github.com/UnbFeelings/unb-feelings-web-app
[Plano de Medição]:https://github.com/UnbFeelings/unb-feelings-docs/wiki/Plano-de-Medi%C3%A7%C3%A3o
[Plano GQM]:https://github.com/UnbFeelings/unb-feelings-docs/wiki/GQM  
[Apolo]:https://github.com/orgs/UnbFeelings/teams/apolo
[Template para resultado de métricas por sprint]:https://