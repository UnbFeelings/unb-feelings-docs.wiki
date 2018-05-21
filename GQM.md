A documentação abaixo segue o seguinte modelo de acordo com o processo.

* **x. Nome da área de medição** (processo ou equipe ou produto)
* **x.y Nível conceitual** (Objetivos)
* **x.y Nível operacional** (Perguntas - Abstraction Sheet)
* **x.y Nível quantitativo** (Métricas e Rastreabilidade)

As coletas serão feitas utilizando o [template de coletas](https://github.com/UnbFeelings/unb-feelings-docs/wiki/Template-para-Resultados-de-Coleta-de-M%C3%A9tricas-por-Sprint) e realizadas de acordo com o especificado no [plano de medição](https://github.com/UnbFeelings/unb-feelings-docs/wiki/Plano-de-Medi%C3%A7%C3%A3o)

## 1. GQM do Processo

### 1.1 Nível conceitual: Objetivos estratégicos

<table>
  <tr>
    <td colspan="2"><b>O1: Garantir que o processo seja adequado ao contexto da equipe</b></td>
  </tr>
  <tr>
    <td>Objeto</td>
    <td>Processo</td>
  </tr>
  <tr>
    <td>Propósito</td>
    <td>Garantir adequação a equipe</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Melhoria de processo</td>
  </tr>
  <tr>
    <td>Ponto de vista</td>
    <td>Da equipe de processo e gerência.</td>
  </tr>
  <tr>
    <td>Contexto</td>
    <td>UnBFeelings</td>
  </tr>
</table>

### 1.2 Nível operacional: Abstraction Sheet

* **Foco na qualidade**:
  - A equipe está aderindo ao processo?
  - A equipe está executando as atividades propostas?
* **Fontes de variação**:
  - Disposição da equipe
  - Tempo para realizar as atividade
* **Hipótese de Baseline**:
  - No momento a equipe está seguindo o processo inicial.
  - Muitas atividades definidas no processo não estão sendo realizadas.
* **Impactos nas hipóteses de Baseline**:
  - Caso a equipe esteja disposta a aderir ao novo processo melhorado, o projeto terá uma melhoria, caso contrário o projeto ficara estagnado.
  - Caso a equipe tenha tempo ele conseguirar realizar todas as atividades definidas, caso contrário, tende a piorar

### 1.3 Nível quantitativo: Métricas e Rastreabilidade

![GQM Processo](images/GQM_Processo.png)

**1.3.1 Questão 01: A equipe está aderindo ao processo?**

<table>
  <tr>
    <th colspan="2">Percentual de aderência ao processo</th>
  </tr>
  <tr>
    <th>Objetivo de Medição</th>
    <td>Garantir que o processo seja adequado ao contexto da equipe.</td>
  </tr>
  <tr>
    <th>Descrição</th>
    <td>Razão entre a quantidade de atividades planejadas e atividades realizadas numa sprint.</td>
  </tr>
  <tr>
    <th>Fórmula</th>
    <td>PAP = (QAR/QAP) * 100,<BR><BR>
    Onde:<br><br>
    PAP = Percentual de aderência ao processo<BR>
    QAP = a quantidade de atividades planejadas para a sprint<br>
    QAR = a quantidade de atividades realizadas na sprint.<Br>
    </td>
  </tr>
  <tr>
    <th>Escala</th>
    <td>Racional</td>
  </tr>
  <tr>
    <th>Coleta</th>
    <td>Responsável: Equipe de medição</td>
  </tr>
  <tr>
    <th>Procedimento</th>
    <td>Deve-se observar quais são as atividades do processo que são realizadas a cada sprint e 
  verificar quais delas foram de fato realizadas.</td>
  </tr>
  <tr>
    <th>Análise</th>
    <td>
      <ul>
        <li>Ótimo: 100%</li>
        <li>Bom: 70% ~ 99%</li>
        <li>Regular: 50% ~ 69%</li>
        <li>Ruim: 0% ~ 49%</li>
      </ul>
    </td>
  </tr>
  <tr>
    <th>Providência</th>
    <td>Deve-se investigar a razão da não realização das atividades, e de acordo com o resultado 
  auxilar a equipe de desenvolvimento encontrar os gargalos e/ou melhorar o processo para melhor se adequar ao 
  contexto da equipe.</td>
  </tr>
</table>

**1.3.2 Questão 02: A equipe está executando as atividades propostas?**

<table>
  <tr>
    <th colspan="2">Percentual de artefatos planejados concluídos por sprint</th>
  </tr>
  <tr>
    <th>Objetivo de Medição</th>
    <td>Garantir que o processo seja adequado ao contexto da equipe de desenvolvimento.</td>
  </tr>
  <tr>
    <th>Descrição</th>
    <td>Calcula a razão entre artefatos planejados e artefados concluídos. </td>
  </tr>
  <tr>
    <th>Fórmula</th>
    <td>PAPCS = (QAC/QAP) * 100,<br><br>
    Onde:<br><br>
    PAPCS = Percentual de artefatos planejados concluídos na sprint. 
    QAP = a quantidade de artefatos planejados para a sprint<br>
    QAC = a quantidade de artefatos concluídos na sprint.</td>
  </tr>
  <tr>
    <th>Escala</th>
    <td>Racional</td>
  </tr>
  <tr>
    <th>Coleta</th>
    <td>Responsável: Equipe de medição</td>
  </tr>
  <tr>
    <th>Procedimento</th>
    <td>Durante a reunião de Revisão de Sprint, deve-se averiguar os artefatos entregues.</td>
  </tr>
  <tr>
    <th>Análise</th>
    <td>
      <ul>
        <li>Ótimo: 100%</li>
        <li>Bom: 70% ~ 99%</li>
        <li>Regular: 50% ~ 69%</li>
        <li>Ruim: 0% ~ 49%</li>
      </ul>
    </td>
  </tr>
  <tr>
    <th>Providência</th>
    <td>Avaliar quais são os artefatos que não foram concluídos e tratá-los como dívida técnica para a próxima sprint.</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">Percentual de métricas coletadas</th>
  </tr>
  <tr>
    <th>Objetivo de Medição</th>
    <td>Garantir que o processo seja adequado ao contexto da equipe.</td>
  </tr>
  <tr>
    <th>Descrição</th>
    <td>Calcula a razão entre métricas planejadas e métricas coletadas.</td>
  </tr>
  <tr>
    <th>Fórmula</th>
    <td>PMS = (QMC/QMP) * 100,<br><br>
    Onde:<br><br>
    PMS = Percentual de métricas coletadas<Br>
    QMP = a quantidade de métricas planejadas para a sprint<br>
    QMC = a quantidade de métricas coletadas na sprint.</td>
  </tr>
  <tr>
    <th>Escala</th>
    <td>Racional</td>
  </tr>
  <tr>
    <th>Coleta</th>
    <td>Responsável: Equipe de Medição</td>
  </tr>
  <tr>
    <th>Procedimento</th>
    <td>Durante a reunião de Revisão de Sprint, deve-se verificar quais métricas foram devidamente coletadas.</td>
  </tr>
  <tr>
    <th>Análise</th>
    <td>
      <ul>
        <li>Ótimo: 100%</li>
        <li>Bom: 70% ~ 99%</li>
        <li>Regular: 50% ~ 69%</li>
        <li>Ruim: 0% ~ 49%</li>
      </ul>
    </td>
  </tr>
  <tr>
    <th>Providência</th>
    <td>Avaliar quais métricas não foram coletadas e coletá-las assim que possível.</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">Percentual de melhoria de métricas</th>
  </tr>
  <tr>
    <th>Objetivo de Medição</th>
    <td>Garantir que o processo seja adequado ao contexto da equipe.</td>
  </tr>
  <tr>
    <th>Descrição</th>
    <td>Calcula a razão entre métricas que evoluíram para um nível melhor (ou que se mantiveram em níveis aceitáveis) e as métricas totais.</td>
  </tr>
  <tr>
    <th>Fórmula</th>
    <td>PMM = (QME/QTM) * 100,<br><Br>
    Onde:<br><br>
    PMM = percentual de melhoria de métricas<br>
    QME = a quantidade de métricas que evoluíram<br>
    QTM = a quantidade total de métricas.<br>
    </td>
  </tr>
  <tr>
    <th>Escala</th>
    <td>Racional</td>
  </tr>
  <tr>
    <th>Coleta</th>
    <td>Responsável: Equipe de Medição</td>
  </tr>
  <tr>
    <th>Procedimento</th>
    <td>Durante a reunião de Revisão de Sprint, deve-se verificar quais métricas evoluíram ou se mantiveram em níveis aceitáveis.</td>
  </tr>
  <tr>
    <th>Análise</th>
    <td>
      <ul>
        <li>Ótimo: 90% ~ 100%</li>
        <li>Bom: 70% ~ 89%</li>
        <li>Regular: 50% ~ 69%</li>
        <li>Ruim: 0% ~ 49%</li>
      </ul>
    </td>
  </tr>
  <tr>
    <th>Providência</th>
    <td>Deve-se verificar quais métricas não evoluíram, e entender o porquê, para que se possa tomar providências que visem melhorar os indicadores e, consequentemente, a qualidade do projeto.</td>
  </tr>
</table>

## 2. GQM do Produto

### 2.1 Nível conceitual: Objetivos Estratégicos

<table>
  <tr>
    <td colspan="2"><b>O1: Garantir que o software atenda as necessidades do cliente</b></td>
  </tr>
  <tr>
    <td>Objeto</td>
    <td>Software</td>
  </tr>
  <tr>
    <td>Propósito</td>
    <td>Atender as necessidades do cliente</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Melhoria</td>
  </tr>
  <tr>
    <td>Ponto de vista</td>
    <td>Da equipe de desenvolvimento e gerência.</td>
  </tr>
  <tr>
    <td>Contexto</td>
    <td>UnBFeelings</td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2"><b>O2: Garantir a manutenibilidade</b></td>
  </tr>
  <tr>
    <td>Objeto</td>
    <td>Software</td>
  </tr>
  <tr>
    <td>Propósito</td>
    <td>Garantir manutenibilidade</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Melhoria</td>
  </tr>
  <tr>
    <td>Ponto de vista</td>
    <td>Da equipe de desenvolvimento e gerência.</td>
  </tr>
  <tr>
    <td>Contexto</td>
    <td>UnBFeelings</td>
  </tr>
</table>

### 2.2 Nível operacional: Abstraction Sheet

**2.2.1 Objetivo 01: Garantir que o software atende as necessidades do cliente**

* **Foco na qualidade**:
  - O produto atende os requisitos do cliente?
* **Fontes de variação**:
  - Satisfação do cliente
  - Requisitos
* **Hipótese de Baseline**:
  - No momento o cliente não está satisfeito com o produto gerado.
  - No momento os requisitos estão bem estabelecidos.
* **Impactos nas hipóteses de Baseline**:
  - Caso a satisfação do cliente esteja alta, quer dizer que o produto está construido de acordo com o que ele quer, caso contrário o produto está ruim.
  - Caso os requisitos estejam bem estabelecidos, o produto tende a ser incrementado da maneira que o cliente quer, caso contrário o software não condiz com as necessidades do cliente.

**2.2.2 Objetivo 02: Garantir a manutenibilidade**

* **Foco na qualidade**:
  - A manutenabilidade do produto está aceitável?
* **Fontes de variação**:
  - Testes
  - Número de erros referente à folha de estilo
* **Hipótese de Baseline**:
  - O software não apresenta testes no momento
  - O software está seguindo uma folha de estilo
* **Impactos nas hipóteses de Baseline**:
  - Caso o software não apresente testes, a confiabilidade por parte dos usuários será baixa, caso contrario será alta.
  - Caso o software esteja com uma nota alta em alguma ferramenta de análise estática de código, a manutenabilidade do mesmo será boa, caso contrário não.

### 2.3 Nível quantitativo: Métricas e Rastreabilidade

**2.3.1 Objetivo 01: Garantir que o software atenda as necessidades do cliente**

![GQM Produto](images/GQM_Produto_p1.png)

**2.3.1.1 Questão 01: O produto atende os requisitos do cliente?**

<table>
  <tr>
    <th colspan="2">Percentual de critérios de aceitação concluídos por feature</th>
  </tr>
  <tr>
    <th>Objetivo de Medição</th>
    <td>Garantir que o software atenda as necessidades do cliente</td>
  </tr>
  <tr>
    <th>Descrição</th>
    <td>Calcula a quantidade de critérios de aceitação validados pelo cliente, para cada feature.</td>
  </tr>
  <tr>
    <th>Fórmula</th>
    <td>PCAC = (QC/QF) * 100,<br><br>
    Onde:<br><br>
    PCAC = Percentual de critérios de aceitação concluídos por feature<BR>
    QC = quantidade de critérios de aceitação completados<br>
    QF = a quantidade de critérios de aceitação por feature.</td>
  </tr>
  <tr>
    <th>Escala</th>
    <td>Racional</td>
  </tr>
  <tr>
    <th>Coleta</th>
    <td>Responsável: Equipe de medição</td>
  </tr>
  <tr>
    <th>Procedimento</th>
    <td>Reunião pautada para avaliação de critérios concluídos junto aos _stakeholders_ para validar quais foram finalizadas</td>
  </tr>
  <tr>
    <th>Análise</th>
    <td>
      <ul>
        <li>Ótimo: 100%</li>
        <li>Bom: 70% ~ 99%</li>
        <li>Regular: 50% ~ 69%</li>
        <li>Ruim: 0% ~ 49%</li>
      </ul>
    </td>
  </tr>
  <tr>
    <th>Providência</th>
    <td>Avaliar quais são os critérios que não foram completados para cada história e, caso necessário, tratá-las como dívida técnica para a próxima sprint.</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">Percentual de histórias entregues por sprints</th>
  </tr>
  <tr>
    <th>Objetivo de Medição</th>
    <td>Garantir que o software atenda as necessidades do cliente</td>
  </tr>
  <tr>
    <th>Descrição</th>
    <td>Calcula a razão entre histórias concluídas e histórias planejadas por sprint</td>
  </tr>
  <tr>
    <th>Fórmula</th>
    <td>PHS = (QHC/QHP) * 100,<br><br>
    Onde:<br><br>
    PHS = percentual de histórias entregues por sprints<br>
    QHC = a quantidade de histórias concluídas<br>     QHP = a quantidade de histórias planejadas<br></br>
    </td>
  </tr>
  <tr>
    <th>Escala</th>
    <td>Racional</td>
  </tr>
  <tr>
    <th>Coleta</th>
    <td>Responsável: Equipe de medição</td>
  </tr>
  <tr>
    <th>Procedimento</th>
    <td>Reunião de planejamento de sprint, avaliar a quantidade de histórias não concluídas com o PHS</td>
  </tr>
  <tr>
    <th>Análise</th>
    <td>
      <ul>
        <li>Ótimo: 100%</li>
        <li>Bom: 70% ~ 99%</li>
        <li>Regular: 50% ~ 69%</li>
        <li>Ruim: 0% ~ 49%</li>
      </ul>
    </td>
  </tr>
  <tr>
    <th>Providência</th>
    <td>Verificar a quantidade de histórias não concluídas por _sprint_ para melhor avaliar o planejamento das sprints a fim de evitar o acúmulo de dívidas técnicas.</td>
  </tr>
</table>

**2.3.2 Objetivo 02: Garantir a manutenibilidade**

![GQM Produto](images/GQM_Produto_p2-2.png)

**2.3.2.1 Questão 01: A manutenabilidade do produto está aceitável?**

<table>
  <tr>
    <th colspan="2">Percentual de código testado</th>
  </tr>
  <tr>
    <th>Objetivo de Medição</th>
    <td>Manutenibilidade do código fonte.</td>
  </tr>
  <tr>
    <th>Descrição</th>
    <td>Calcula a razão entre as linhas de código testadas e as linhas totais do software.</td>
  </tr>
  <tr>
    <th>Fórmula</th>
    <td>"C = L_ts/L_tt"<Br><br>
    Onde:<br><br>
    L_ts = quantidade de linhas de código testadas<br>     
    L_tt = quantidade de linhas totais.<br> 
    C = cobertura total de testes.<br>
    </td>
  </tr>
  <tr>
    <th>Escala</th>
    <td>Racional</td>
  </tr>
  <tr>
    <th>Coleta</th>
    <td>Responsável: Equipe de medição</td>
  </tr>
  <tr>
    <th>Procedimento</th>
    <td>Submissão do código fonte à ferramenta de análise de cobertura de testes.</td>
  </tr>
  <tr>
    <th>Análise</th>
    <td>
      <ul>
        <li>Ótimo: 100%</li>
        <li>Bom: 70% ~ 99%</li>
        <li>Regular: 50% ~ 69%</li>
        <li>Ruim: 0% ~ 49%</li>
      </ul>
    </td>
  </tr>
  <tr>
    <th>Providência</th>
    <td>Caso a cobertura total de testes não satisfaça o intervalo determinado, serão necessários esforços de refatoração e elaboração de testes.</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">Complexidade Ciclomática</th>
  </tr>
  <tr>
    <th>Objetivo de Medição</th>
    <td>Manutenibilidade do código fonte.</td>
  </tr>
  <tr>
    <th>Descrição</th>
    <td>É a contagem dos caminhos linearmente independentes ao longo do código fonte, ou seja, o número de decisões que um determinado bloco de código deve realizar.[[1]](https://docs.codeclimate.com/v1.0/docs/cyclomatic-complexity)</td>
  </tr>
  <tr>
    <th>Fórmula</th>
    <td>CC = A - N + 2,<br><br>
    Onde:<br><br>
    CC = Complexidade Ciclomática, e é calculado com base em um grafo de fluxo<br>
    A = Número de arestas<br>
    N = Número de nós.</td>
  </tr>
  <tr>
    <th>Escala</th>
    <td>Racional</td>
  </tr>
  <tr>
    <th>Coleta</th>
    <td>Responsável: Equipe de medição</td>
  </tr>
  <tr>
    <th>Procedimento</th>
    <td>Submissão do código fonte à ferramenta de análise de complexidade ciclomática.</td>
  </tr>
  <tr>
    <th>Análise</th>
    <td>
      <ul>
        <li>Ótimo: Menor que 6</li>
        <li>Ruim: Maior ou igual a 6</li>
      </ul>
    </td>
  </tr>
  <tr>
    <th>Providência</th>
    <td>Caso a complexidade ciclomática ultrapasse os valores aceitáveis, serão alocados esforços de refatoração dos blocos de código indicados como demasiadamente complexos.</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">Número de erros referentes à folha de estilo proposta</th>
  </tr>
  <tr>
    <th>Objetivo de Medição</th>
    <td>Manutenibilidade do código fonte.</td>
  </tr>
  <tr>
    <th>Descrição</th>
    <td>O código escrito está seguindo corretamente a folha de estilo utilizada pela comunidade de desenvolvedores da tecnologia(s) utilizada(s).</td>
  </tr>
  <tr>
    <th>Fórmula</th>
    <td>Número de erros apontados pela ferramenta de guia de estilo. EX: flake8 error log</td>
  </tr>
  <tr>
    <th>Escala</th>
    <td>Absoluta</td>
  </tr>
  <tr>
    <th>Coleta</th>
    <td>Responsável: Equipe de medição e/ou Equipe de desenvolvimento.</td>
  </tr>
  <tr>
    <th>Procedimento</th>
    <td>Submissão do código fonte à ferramenta de análise estática de lint.</td>
  </tr>
  <tr>
    <th>Análise</th>
    <td>
      <ul>
        <li>Ótimo: 0</li>
        <li>Ruim: Maior que 0</li>
      </ul>
    </td>
  </tr>
  <tr>
    <th>Providência</th>
    <td>Deve-se aplicar esforços de refatoração nos erros indicados</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">Duplicação de código</th>
  </tr>
  <tr>
    <th>Objetivo de Medição</th>
    <td>Manutenibilidade do código fonte.</td>
  </tr>
  <tr>
    <th>Descrição</th>
    <td>É a verificação da presença de código duplicado ao longo do código fonte.</td>
  </tr>
  <tr>
    <th>Fórmula</th>
    <td>A ferramenta calcula a duplicação de código por meio de AST’s (abstract syntax trees) que possui nós, cada um com um tipo e um conjunto de valores. Ao calcular a duplicação, todos os nós são comparados. Nós com o mesmo tipo, mas valores diferentes, são considerados “similares”, já os nós que possuem o mesmo tipo e os mesmos valores são considerados “duplicados”.</td>
  </tr>
  <tr>
    <th>Escala</th>
    <td>Racional</td>
  </tr>
  <tr>
    <th>Coleta</th>
    <td>Responsável: Equipe de medição</td>
  </tr>
  <tr>
    <th>Procedimento</th>
    <td>Submissão do código fonte à ferramenta de análise de duplicação de código.</td>
  </tr>
  <tr>
    <th>Análise</th>
    <td>A duplicação de código implica em uma menor manutenibilidade, portanto duplicações e similaridades devem ser eliminadas, exceto em casos onde sejam estritamente necessárias.[[2]](http://aroma.vn/web/wp-content/uploads/2016/11/code-complete-2nd-edition-v413hav.pdf)</td>
  </tr>
  <tr>
    <th>Providência</th>
    <td>Deve se aplicar esforços de refatoração nas duplicações e similaridades identificadas.</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">Percentual de endpoints documentados</th>
  </tr>
  <tr>
    <th>Objetivo de Medição</th>
    <td>Manutenibilidade do código fonte.</td>
  </tr>
  <tr>
    <th>Descrição</th>
    <td>Razão entre endpoints documentados e endpoints totais.</td>
  </tr>
  <tr>
    <th>Fórmula</th>
    <td>(PED = QED/QET) * 100,<br>
    Onde:<br><br>
    PED = percentual de endpoints documentados
    QED = a quantidade de endpoints documentados
    QET = a quantidade total de endpoints.</td>
  </tr>
  <tr>
    <th>Escala</th>
    <td>Racional</td>
  </tr>
  <tr>
    <th>Coleta</th>
    <td>Responsável: Equipe de medição</td>
  </tr>
  <tr>
    <th>Procedimento</th>
    <td>Reunião de planejamento de sprint, avaliar a quantidade de histórias não concluídas com o PED.</td>
  </tr>
  <tr>
    <th>Análise</th>
    <td>
      <ul>
        <li>Ótimo: 100%</li>
        <li>Bom: 70% ~ 99%</li>
        <li>Regular: 50% ~ 69%</li>
        <li>Ruim: 0% ~ 49%</li>
      </ul>
    </td>
  </tr>
  <tr>
    <th>Providência</th>
    <td>Avaliar quais endpoints não foram documentados, e tratá-los como dívida técnica para a próxima sprint.</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">Percentual de comentários no código</th>
  </tr>
  <tr>
    <th>Objetivo de Medição</th>
    <td>Manutenibilidade do código fonte.</td>
  </tr>
  <tr>
    <th>Descrição</th>
    <td>Razão entre número de linhas de comentários e linhas de código totais.</td>
  </tr>
  <tr>
    <th>Fórmula</th>
    <td>(PCC = QLC/QLT) * 100,<br><br>
    Onde:<br><br>
    PCC = quantidade em percentual de comentários no código<br>
    QLC = a quantidade de linhas de comentários<br>     QLT = a quantidade total de linhas de código.</td>
  </tr>
  <tr>
    <th>Escala</th>
    <td>Racional</td>
  </tr>
  <tr>
    <th>Coleta</th>
    <td>Responsável: Equipe de medição</td>
  </tr>
  <tr>
    <th>Procedimento</th>
    <td>Em cada Pull Request deve-se verificar a quantidade de linhas de comentários e avaliar o produto software com o PCC.</td>
  </tr>
  <tr>
    <th>Análise</th>
    <td>
      <ul>
        <li>Ótimo: 9% ~ 11%</li>
        <li>Razoável: 7% ~ 8.9% ou 11.1% ~ 13%</li>
        <li>Ruim: < 7% ou > 13%</li>
      </ul>
    </td>
  </tr>
  <tr>
    <th>Providência</th>
    <td>Se o valor do PED não estiver satisfatório, deve-se refatorar o código de forma a adequar o número de linhas de comentários.</td>
  </tr>
</table>

## 3. GQM da Equipe

### 3.1 Nível conceitual: Objetivos Estratégicos

<table>
  <tr>
    <td colspan="2"><b>O1: Desempenho da equipe</b></td>
  </tr>
  <tr>
    <td>Objeto</td>
    <td>Equipe</td>
  </tr>
  <tr>
    <td>Propósito</td>
    <td>Melhorar</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Desempenho</td>
  </tr>
  <tr>
    <td>Ponto de vista</td>
    <td>Da equipe de desenvolvimento e gerência.</td>
  </tr>
  <tr>
    <td>Contexto</td>
    <td>UnBFeelings</td>
  </tr>
</table>

### 3.2 Nível operacional: Abstraction Sheet

* **Foco na qualidade**:
  - O desempenho da equipe está satisfatório?
* **Fontes de variação**:
  - Desempenho
* **Hipótese de Baseline**:
  - No momento o desempenho da equipe está baixo.
* **Impactos nas hipóteses de Baseline**:
  - Caso o desempenho esteja alto o software ficará pronto mais rápido, caso contrário não.

### 3.3 Nível quantitativo: Métricas e Rastreabilidade

![GQM Equipe](images/GQM_Equipe.jpg)

**3.3.1 Questão 01: O desempenho da equipe está satisfatório?**

<table>
  <tr>
    <th colspan="2">Burndown</th>
  </tr>
  <tr>
    <th>Objetivo de Medição</th>
    <td>Verificar a quantidade de pontos finalizados em relação aos pontos planejados.</td>
  </tr>
  <tr>
    <th>Descrição</th>
    <td>Gráfico que acompanha a diferença entre os pontos planejados e os finalizados em relação ao tempo.</td>
  </tr>
  <tr>
    <th>Fórmula</th>
    <td>f(t) = PP(t) - PF(t) <br/><br/>
        Onde:<br/><br/>
        f(t): quantidade de pontos finalizados no tempo t.<br/>
        PP(t): quantidade de pontos planejados no tempo t.<br/>
        PF(t): quantidade de pontos finalizados no tempo t.<br/>
    </td>
  </tr>
  <tr>
    <th>Escala</th>
    <td>Racional</td>
  </tr>
  <tr>
    <th>Coleta</th>
    <td>Responsável: Equipe de medição</td>
  </tr>
  <tr>
    <th>Procedimento</th>
    <td>Produzir um gráfico em relação ao tempo dos pontos planejados e pontos finalizados.</td>
  </tr>
  <tr>
    <th>Análise</th>
    <td>
      <ul>
        <li>A linha cinza indica os pontos planejados, é decrescente de forma constante e indica que idealmente os pontos devem diminuir gradativamente e constantemente ao passar da sprint.</li>
        <li>A linha azul representa o progresso real da equipe, ou seja, a quantidade de pontos concluídos e o período da conclusão.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <th>Providência</th>
    <td>Tentar queimar os pontos ao longo da sprint de maneira que a linha azul coincida com a linha cinza que é o ideal.</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">Velocity</th>
  </tr>
  <tr>
    <th>Objetivo de Medição</th>
    <td>O velocity indica a quantidade de pontos que a equipe consegue concluir em uma sprint.</td>
  </tr>
  <tr>
    <th>Descrição</th>
    <td>O gráfico possui uma coluna verde que indica a quantidade de pontos planejados para aquela sprint e a coluna cinza que indica a quantidade de pontos concluídos naquela sprint.</td>
  </tr>
  <tr>
    <th>Fórmula</th>
    <td> V = PC/T<br><br>
    Onde:<br><br>
    V = Velocity<br>
    PC = número de pontos concluídos até aquela sprint<br>
    T = número de semanas de desenvolvimento até aquela sprint<br>
    </td>
  </tr>
  <tr>
    <th>Escala</th>
    <td>Racional</td>
  </tr>
  <tr>
    <th>Coleta</th>
    <td>Responsável: Equipe de medição</td>
  </tr>
  <tr>
    <th>Procedimento</th>
    <td>Produzir um gráfico através da média dos pontos finalizados pela quantidade de sprints, demonstrando a produtividade da equipe de desenvolvimento.</td>
  </tr>
  <tr>
    <th>Análise</th>
    <td>A coluna cinza tem que estar em constância com a coluna verde, ou seja, os pontos concluídos devem ser constantes conforme os pontos planejados.</td>
  </tr>
  <tr>
    <th>Providência</th>
    <td>Manter a constância das duas colunas.</td>
  </tr>
</table>
