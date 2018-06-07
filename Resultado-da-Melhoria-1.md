# 1. Introdução
Esta página tem por objetivo armazenar as métricas de melhoria de processo para a primeira melhoria proposta, que podem ser encontradas neste [link](https://github.com/UnbFeelings/unb-feelings-docs/wiki/M%C3%A9tricas-para-avaliar-a-Melhoria-do-Processo), bem como analisar se os benefícios esperados com as mudanças foram realmente alcançados.

# 2. Métricas coletadas
Vale ressaltar que algumas das métricas de melhoria definidas não foram coletadas para essa Sprint, devido a impossibilidade de fazê-lo, levando em conta que a Sprint já havia começado e terminado algum tempo antes destas métricas estarem definidas de fato.

## 2.1. Métricas de Manutenibilidade

### 2.1.1. Aderência aos Padrões de Código

#### 2.1.1.1 Antes da Mudança no Processo

* Percentual de código testado

O percentual de código testado foi obtido da análise a partir da ferramenta incluída na integração contínua, o [coveralls][coveralls].

A cobertura de testes no [Repositório do APP][Repositório do APP] é de 38% na branch develop.

A cobertura de testes no [Repositório da API][Repositório da API] é de 86.832% na branch develop.

* Número de erros referentes a folha de estilo proposta

O número de erros foi obtido através da análise realizada pela ferramenta [eslint][eslint] incluída na integração contínua.

O número de erros encontrados pelo [eslint][eslint] no [Repositório do APP][Repositório do APP] foi 0.

Não há folha de estilo configurada na integração contínua do [Repositório da API][Repositório da API].

#### 2.1.1.2 Após a Mudança no Processo

* Percentual de código testado

O percentual de código testado foi obtido da análise a partir da ferramenta incluída na integração contínua, o [coveralls][coveralls].

A cobertura de testes no [Repositório do APP][Repositório do APP] é de 23.96% na branch develop.

A cobertura de testes no [Repositório da API][Repositório da API] é de 87.405% na branch develop.

* Número de erros referentes a folha de estilo proposta

O número de erros foi obtido através da análise realizada pela ferramenta [eslint][eslint] incluída na integração contínua.

O número de erros encontrados pelo [eslint][eslint] no [Repositório do APP][Repositório do APP] foi 0.

Não há folha de estilo configurada na integração contínua do [Repositório da API][Repositório da API].

---

### 2.1.2. Complexidade ciclomática

#### 2.1.2.1 Antes da Mudança no Processo

A complexidade ciclomática foi obtida através da análise na ferramenta [Sonar][Sonar].

No [Repositório do APP][Repositório do APP] a ferramenta reportou uma complexidade ciclomática de 180, dividida em 141 métodos, caracterizando uma complexidade de 1.27 por método.

No [Repositório da API], a ferramenta reportou uma complexidade ciclomática de 149, dividida em 94 métodos, caracterizando uma complexidade de 1.58 por método.

#### 2.1.2.2 Após a Mudança no Processo

A complexidade ciclomática foi obtida através da análise na ferramenta [Sonar][Sonar].

No [Repositório do APP][Repositório do APP] a ferramenta reportou uma complexidade ciclomática de 244, dividida em 186 métodos, caracterizando uma complexidade de 1.31 por método.

No [Repositório da API], a ferramenta reportou uma complexidade ciclomática de 165, dividida em 102 métodos, caracterizando uma complexidade de 1.61 por método.

---

### 2.1.3. Duplicação de código

#### 2.1.3.1 Antes da Mudança no Processo

A porcentagem de duplicação de código foi obtida através da análise realizada pela ferramenta [sonar][sonar].

No [Repositório do APP], não foram encontrados blocos de código duplicado segundo a análise da ferramenta [sonar].

No [Repositório da API], também não foram encontrados blocos de código duplicado.

#### 2.1.3.2 Após a Mudança no Processo

A porcentagem de duplicação de código foi obtida através da análise realizada pela ferramenta [sonar][sonar].

No [Repositório do APP], não foram encontrados blocos de código duplicado segundo a análise da ferramenta [sonar].

No [Repositório da API], também não foram encontrados blocos de código duplicado.


## 2.2. Métricas da Visão Macro do Projeto

### 2.2.1. Aderência ao Processo

#### 2.2.1.1 Antes da Mudança no Processo

|Data | Auditoria | Resultado| Não conformidade |
|:------------------------:|:-------------------------:|:-----------------:|:-----------------:|
|23/05/2018|[Teste de Software][Teste de Software]|[Resultado](https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Auditoria-de-Testes-de-Software--Ciclo-2---Segunda-Itera%C3%A7%C3%A3o)|Não|
|21/05/2018|[Backlog da Release 2 Refinado][Backlog da Release 2 Refinado]|[Resultado](https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Auditoria-Backlog-da-Release-Refinado-Ciclo-2-(Itera%C3%A7%C3%A3o-2))|Sim|
|22/05/2018|[Plano de medição ciclo 02][Plano de medição]|[Resultado](https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Auditoria-do-plano-de-medi%C3%A7%C3%A3o-3)|Não|
|24/05/2018|[Subprocesso de Desenvolvimento][Subprocesso de Desenvolvimento]|[Resultado](https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Auditoria-do-Subprocesso-de-Desenvolvimento----Ciclo-2---Itera%C3%A7%C3%A3o-3)|Não|
|23/05/2018|[Backlog Refinado][Backlog Refinado]|[Resultado](https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Auditoria-Backlog-da-Sprint-2-Ciclo-3)|Não|
|23/05/2018|[Relatório de Retrospectiva][Relatório de Retrospectiva]|[Resultado](https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Auditoria-Relat%C3%B3rio-da-Retrospectiva-Ciclo-2---Itera%C3%A7%C3%A3o-2)|Sim|
|23/05/2018|[Backlog Validado sprint 2][Backlog Validado]|[Resultado](https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Auditoria-Backlog-Validado-Sprint-2-Ciclo-2)|Não|
|21/05/2018|[Backlog ][Backlog]|[Resultado](https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Auditoria-Backlog-2)|Não|
|23/05/2018|[Documentação da análise das Métricas ][Documentação da análise das Métricas]|[Resultado](https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Auditoria-Documenta%C3%A7%C3%A3o-da-an%C3%A1lise-das-M%C3%A9tricas-2)|Não|
|26/05/2018|[Relatório de Desempenho sprint 2][Relatório de Desempenho]|[Resultado](https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Auditoria-Relatório-de-Desempenho-Sprint-2-Ciclo-2)|Sim|
|28/05/2018|[Requisitos][Requisitos]|[Resultado](https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Auditoria-dos-Requisitos---Ciclo2-Sprint2)|Não|
|28/05/2018|[Métricas de código][Métricas de código]|[Resultado](https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Auditoria-Métricas-de-Código---Ciclo2-Sprint2)|Não|

<p align="justify">Com os dados na tabela acima é possível inferir que exitiram 12 auditorias referentes a sprint 2, sendo assim a quantidade de auditorias(QTA) igual a 12. E que dessas 12, 3 apresentam ao menos uma não conformidade. Desta forma a aderência ao processo é:
 <br>QTA = 12;
 <br>QTDANC = 3;
 <br><b>AP = (1 - 3/12) * 100 = 75%</b>

Por isso, com base no resultado de <b>75%</b> se encontra na baixa de <b>Regular</b>, apresentando uma aderência ao processo, segundo as auditorias feitas. No entanto é importante que a aderência ao processo seja maior nas próximas coletas, com a diminuição de não-conformidades com a contribuição de mudanças feitas utilizando o modelo IDEAL para melhoria do processo.
</p>

[Backlog da Release 2]:https://github.com/UnbFeelings/unb-feelings-docs/wiki/Backlog-da-Release-2
[Backlog da Release 2 Refinado]:https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Crit%C3%A9rios-de-Avalia%C3%A7%C3%A3o-e-T%C3%A9cnicas-de-Auditoria#backlog-da-release-refinado
[Plano de medição]:https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Crit%C3%A9rios-de-Avalia%C3%A7%C3%A3o-e-T%C3%A9cnicas-de-Auditoria#plano-de-medi%C3%A7%C3%A3o
[Backlog]:https://github.com/UnbFeelings/unb-feelings-docs/wiki/Backlog-da-Release-2


[Plano de medição Refinado]:https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Crit%C3%A9rios-de-Avalia%C3%A7%C3%A3o-e-T%C3%A9cnicas-de-Auditoria#plano-de-medi%C3%A7%C3%A3o-refinado

[Incremento de Software]:https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Crit%C3%A9rios-de-Avalia%C3%A7%C3%A3o-e-T%C3%A9cnicas-de-Auditoria#incremento-de-software

[Métricas de Processo]:https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Crit%C3%A9rios-de-Avalia%C3%A7%C3%A3o-e-T%C3%A9cnicas-de-Auditoria#m%C3%A9tricas-de-processo

[Medição e Análise]:https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Crit%C3%A9rios-de-Avalia%C3%A7%C3%A3o-e-T%C3%A9cnicas-de-Auditoria#medi%C3%A7%C3%A3o-e-an%C3%A1lise

[Métricas de Código]:https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Crit%C3%A9rios-de-Avalia%C3%A7%C3%A3o-e-T%C3%A9cnicas-de-Auditoria#m%C3%A9tricas-de-c%C3%B3digo

[Documentação da análise das Métricas]:https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Crit%C3%A9rios-de-Avalia%C3%A7%C3%A3o-e-T%C3%A9cnicas-de-Auditoria#documenta%C3%A7%C3%A3o-da-an%C3%A1lise-das-m%C3%A9tricas
[Backlog Validado]:https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Crit%C3%A9rios-de-Avalia%C3%A7%C3%A3o-e-T%C3%A9cnicas-de-Auditoria#documenta%C3%A7%C3%A3o-da-an%C3%A1lise-das-m%C3%A9tricas

[Relatório de Desempenho]:https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Crit%C3%A9rios-de-Avalia%C3%A7%C3%A3o-e-T%C3%A9cnicas-de-Auditoria#relat%C3%B3rio-de-desempenho

[Relatório Final]:https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Crit%C3%A9rios-de-Avalia%C3%A7%C3%A3o-e-T%C3%A9cnicas-de-Auditoria#relat%C3%B3rio-final

[Teste de software]:https://github.com/UnbFeelings/unb-feelings-web-app/tree/master/src/__tests__

[Subprocesso de Desenvolvimento]:https://github.com/UnbFeelings/unb-feelings-docs/wiki/Processo

[Relatório de Retrospectiva]:https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Auditoria-Relat%C3%B3rio-da-Retrospectiva---Ciclo-2

[Subprocesso de Requisitos]:https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Crit%C3%A9rios-de-Avalia%C3%A7%C3%A3o-e-T%C3%A9cnicas-de-Auditoria#11-subprocesso-requisitos

[Requisitos]:https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Crit%C3%A9rios-de-Avalia%C3%A7%C3%A3o-e-T%C3%A9cnicas-de-Auditoria#requisitos# 

[Relatório de Desempenho]:https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Crit%C3%A9rios-de-Avalia%C3%A7%C3%A3o-e-T%C3%A9cnicas-de-Auditoria#relat%C3%B3rio-de-desempenho

[Métricas de código]:https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Crit%C3%A9rios-de-Avalia%C3%A7%C3%A3o-e-T%C3%A9cnicas-de-Auditoria#m%C3%A9tricas-de-c%C3%B3digo

[Backlog Refinado]:https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Crit%C3%A9rios-de-Avalia%C3%A7%C3%A3o-e-T%C3%A9cnicas-de-Auditoria#backlog-refinado

#### 2.2.1.2 Após a Mudança no Processo

Não foi possível coletar a métrica de aderência do processo, o fato é que a métrica é baseada nas auditorias feitas pela equipe de  Garantia de Qualidade e estas não foram feitas para a sprint em questão. Dado isso não é possível nem fazer análise e nem agir sobre a possível não aderência ao processo. 

---

### 2.2.2. Percentual de Pontos Concluídos

Para se ter os valores de pontos concluídos nas _sprints_ será utilizado a imagem do _velocity_ até então.

[[images/velocitysprint3.PNG]]

Com base no _velocity_ da equipe de desenvolvimento tem-se que o percentual de pontos concluídos nas _sprints_ são:

**_Sprint 1:_** PES = 8/25 = 32%

**_Sprint 2:_** PES = 9/50 = 18%

**_Sprint 3:_** PES = 6/31 = 19,35%

PES = (QPC/QPP) * 100,

Onde:

PES = percentual de pontos entregues por sprints

QPC = a quantidade de pontos concluídos

QPP = a quantidade de pontos planejados

#### 2.2.2.1 Antes da Mudança no Processo

De acordo com os dados acima, o percentual de pontos de histórias completas na _sprint_ anterior a implantação das melhorias era de 18% (9 pontos concluídos de 50 planejados). Que está na faixa **RUIM** (Entre 0% e 49%) de acordo com o métrica definida.

#### 2.2.2.2 Após a Mudança no Processo

Após a mudança no processo, o percentual de pontos de histórias completas aumentou para 19,35% (6 pontos completos de 31 planejados) entretanto pode-se perceber que por mais que a porcentagem tenha aumentado o número de pontos completos diminuiu, e por mais que esse número não tivesse diminuído a essa porcentagem ainda está na faixa **RUIM** de acordo com a métrica definida.

Com base nos dados coletados até agora, não é possível dar um parecer se as mudanças auxiliaram ou pioraram o desenvolvimento das histórias pois desde a primeira _sprint_ o time de desenvolvimento não consegue concluir boa parte das histórias da _sprint_ e está com uma porcentagem muito baixa na métrica.

## 2.3. Métricas de Cooperação Entre os Alunos

### 2.3.1. Visão Individual da Equipe

#### 2.3.1.1 Antes da Mudança no Processo

A aplicação do questionário não contemplou perguntas que diferenciassem o processo anterior e após a mudança.

#### 2.3.1.2 Após a Mudança no Processo

Sobre a aplicação e participação dos integrantes das equipes podemos, primeiramente, observar a aderência dos times perante a documento aplicado:

* Da equipe de Desenvolvimento:

[[images/dev.png]]

* Da equipe de Qualidade:

[[images/GQA.png]]

* Da equipe de Processo:

[[images/Processo.png]]

Pode-se observar que a maior aderência foi da equipe de *processos (12/12)* e a menor aderência foi da equipe de *desenvolvimento (5/14)*. Com isso os dados apresentados a seguir podem não refletir a total opinião das equipes, já que nem todos participaram do *forms*.

Fora disponibilizado formulários em que era solicitado a votação, de **1 a 10**, onde *1* era nenhuma participação e *10* participação plena do projeto, para todos os integrantes da sua equipe.
Utilizando de recursos estatísticos, foi obtido a **variância** das notas de cada integrante, pois dessa forma era possível analisar a participação de cada aluno perante a visão de toda a equipe no qual ele pertence.

Na equipe de Desenvolvimento houve:

[[images/var_dev.png]]

Na equipe de Qualidade houve:

[[images/var_gqa.png]]

E na equipe de Processo houve:

[[images/var_processo.png]]

Com isso pode-se observar que, quanto **menor** o resultado do índice, menor é a divergência da opinião da equipe em relação ao integrante; caso o índice seja **alto** é um pouco inconclusivo chegar em algum resultado já que há muita divergência dos integrantes em relação ao indivíduo.

## 2.4. Métricas de Satisfação da Alta Gerência

### 2.4.1. Avaliação das apresentações parciais

#### 2.4.1.1 Antes da Mudança no Processo

[FAZER]

#### 2.4.1.2 Após a Mudança no Processo

Não foi possível realizar a coleta da métrica pois não foram disponibilizados pela Alta Gerência as notas de apresentação parcial e os tópicos insatisfatórios. Assim, essa métrica tem sua análise e providência também impedidas.


## 2.5. Métricas de Satisfação dos Alunos

### 2.5.1. Satisfação com a Metodologia

#### 2.5.1.1 Antes da Mudança no Processo

Antes da mudança do processo, a definição dessa métrica ainda não estava feita.Logo, não foram realizadas as atividades necessárias para que os insumos utilizados no cálculo do seu valor fossem coletadas.

Essa comparação será realizada no próximo ciclo,utilizando como insumo o valor desse ciclo.

#### 2.5.1.2 Após a Mudança no Processo

O objetivo dessa métrica é verificar se a metodologia está adequada a disciplina. Seu cálculo é baseado no número de alterações realizadas, onde essas alterações são elencadas com todas as equipes e depois verificado o que destes pontos levantados foram realmente implementadas soluções de melhoria. Para esse ciclo considerou-se que as mudanças propostas foram as encontradas como GAP's do processo considerado IDEAL.Sendo assim a métrica possuiu o valor 6, fazendo com que a metodologia seja considerada adequada.

NAI = 0 (AIGQA) +  4 (AIDEV) + 2 (AIPROC)  +  0 (AIMPS)

No próximo ciclo deve-se realizar no início do mesmo o levantamento para que assim a métrica possa ser avaliada novamente posteriormente.

---

### 2.5.2. Satisfação com o Desempenho na Disciplina

#### 2.5.2.1 Antes da Mudança no Processo

Antes da mudança do processo, a definição dessa métrica ainda não estava feita.Logo, não foram realizadas as atividades necessárias para que os insumos utilizados no cálculo do seu valor fossem coletadas.

Essa comparação será realizada no próximo ciclo,utilizando como insumo o valor desse ciclo.

#### 2.5.2.2 Após a Mudança no Processo

Essa métrica busca verificar a satisfação dos alunos quanto ao desempenho obtido na disciplina. Seu funcionamento ocorre com o preenchimento de formulário online para verificar qual a nota que a equipe recebeu, o quão correta foi essa nota, o quanto o aluno percebeu que contribuiu ao projeto e se a avaliação foi coerente.

Não é possível realizar no momento o cálculo do valor dessa métrica, pois a mesma tem como um de seus coeficientes de cálculo a Nota de avaliação da Auto Gerência, que é divulgada somente após o término do ciclo.Isso ocorreu porque esta métrica foi definida ao decorrer do ciclo, demandando assim que ocorra uma mudança no planejamento do formato de divulgação de notas da disciplina, o que não foi possível ocorrer até o momento.

---

### 2.5.3. Satisfação com o Processo

#### 2.5.3.1 Antes da Mudança no Processo

[FAZER]

#### 2.5.3.2 Após a Mudança no Processo

[FAZER]


## 2.6. Métricas de Satisfação do Cliente

### 2.6.1. Notas das Equipes dadas Pelo Cliente

#### 2.6.1.1 Antes da Mudança no Processo

Até o dia 7 de Junho de 2018 às 01:34 as notas não foram disponibilizadas pelo cliente. 

#### 2.6.1.2 Após a Mudança no Processo

Até o dia 7 de Junho de 2018 às 01:34 as notas não foram disponibilizadas pelo cliente. 


---

### 2.6.2. Percentual de Issues Entregues dentro do Prazo

#### 2.6.2.1 Antes da Mudança no Processo

Antes da mudança do processo, na _sprint 02_ foram entregues 3 histórias (como débito da _sprint 01_) que representa 30% da _sprint_ e 20% da _release 02_ e se está na faixa **ruim**, seguindo as [métricas de avaliação](https://github.com/UnbFeelings/unb-feelings-docs/wiki/M%C3%A9tricas-para-avaliar-a-Melhoria-do-Processo#m%C3%A9trica-1222---percentual-de-issues-entregues-dentro-do-prazo)

|Sprint|Porcentagem|Análise|
|---|---|---|
|01|15%|Ruim|
|02|20%|Ruim|

#### 2.6.2.2 Após a Mudança no Processo


Após a mudança no processo, na _sprint 03_ até o dia 07 de Junho de 2018 às 01:27 foram entregues 9 histórias, representando 45% da _release_. Significa que está na faixa **ruim** ainda, mesmo que tenha aumentado o número de histórias entregues.

# 3. Análise da Mudança

## 3.1. Manutenibilidade

Em relação às métricas para medir a mudança na qualidade do produto após a aplicação de um novo processo, não foi possível observar mudança alguma, ou seja, as métricas de manutenibilidade se mantiveram em estado igual ou muito similar tanto antes quanto depois da execução do novo processo.

Existem algumas interpretações possíveis para este fato. Uma delas é a de que não existiu nenhum impacto causado pelas novas mudanças. De fato, é possível que algumas métricas não tenham observado alteração porque, de certa maneira, apesar do aspecto não ter sido definido no processo, estava sendo implementado na execução. Isto é uma possibilidade real, já que a equipe de melhoria priorizou os GAPs do processo em relação a sua definição, e não a sua implementação.

Outra possível interpretação é a de que as mudanças propostas não foram de fato implementadas. De fato, algumas das mudanças propostas não foram implementadas na sua totalidade, como por exemplo a padronização do código, que não foi aplicada (por meio de folha de estilo) no repositório da [API].

A recomendação a ser feita para melhorias futuras é que os focos de melhoria sejam identificados em relação ao que está ou não implementado de fato na execução do processo. Isto pode causar mudanças mais visíveis na organização, que poderão ser medidas, e, desta forma, a melhoria poderá ser de fato constatada.

## 3.2. Visão Macro do Projeto

As métricas relacionadas a visão macro do projeto não é possível inferir se as mudanças propostas contribuiram para a melhoria ou piora do processo. Uma pelo fato de não existir insumo de para comparação entre antes e depois da adoção das mudanças e a outra pelo fato de estar estagnada no mesmo valor desde o início do ciclo.

## 3.3. Cooperação Entre Alunos

Alguns membros das equipes de desenvolvimento e qualidade não responderam ao formulário, o que compromete a amostra, já que a população limitada já é pequena. Assim como a falta de algumas perguntas comprometeu a análise de antes da mudança do processo. 

## 3.4. Satisfação da Alta Gerência

[FAZER]

## 3.5. Satisfação dos Alunos

[FAZER]

## 3.6. Satisfação do Cliente

Para a análise da satisfação do cliente é preciso as notas de avaliação que ainda serão entregues. E para as histórias entregues foi observado a importância do uso correto da ferramenta utilizada (ZenHub) como colocar as informações mínimas necessárias como _labels_, _milestones_, _sprints_ e estimativa. 



[eslint]:https://eslint.org/
[sonar]:https://www.sonarqube.org/
[coveralls]:https://coveralls.io/github/UnbFeelings/
[Repositório da API]:https://github.com/UnbFeelings/unb-feelings-api
[Repositório do APP]:https://github.com/UnbFeelings/unb-feelings-web-app
[api]:https://github.com/UnbFeelings/unb-feelings-api/