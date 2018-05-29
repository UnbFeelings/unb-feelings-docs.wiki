# Métricas para visualização de melhoria de Processo

![rastreabilidade](images/rastreabilidade.png)

## Evidências da proposta de melhoria

**Reunião diária**: O principal objetivo a reunião diária é o acompanhamento de riscos do projeto, assim o foco é sobre o controle e acompanhamento do projeto. Uma das evidências produzidas é a entrega dos pontos planejados ao final da sprint, onde o scrum master deve agir sobre os riscos, além disso, há a possibilidade de difusão de conhecimento durante a reunião diária, uma vez que é provável que a solução de um problema enfrentado por algum dos membros possa ser do conhecimento de outro membro.

**Papéis**: A atribuição de responsabilidades é muito importante para que se possa realizar uma atividade. Dessa forma, a definição de papéis ajuda no controle e acompanhamento do projeto dando uma visão maior sobre o que está sendo feito. Uma das métricas que podem deixar mais transparente o projeto é a porcentagem de pontos concluídos por iteração. Por exemplo:
* A responsabilidade do scrum master é tirar empecilhos para maximizar o valor entregue pelo time.
* O time deve utilizar da sua experiência para que seja possível o desenvolvimento dos itens de backlog priorizados durante o planejamento da sprint. 
Ambos os exemplos tendem a  maximizar a porcentagem de pontos entregues durante a sprint.

**Reestruturação do GQM**: A reestruturação do GQM contribui, assim como as mudanças anteriores, para o monitoramento e controle do projeto, além disso auxilia também na qualidade do projeto. Uma das métricas que estão relacionadas com a reestruturação do GQM é a porcentagem de métricas coletadas, que é a razão entre as métricas coletadas sobre as métricas planejadas. Isso colabora para que se possa ter visualização geral do projeto e identificação de pontos de melhoria.

**Integração Contínua**: -

**Padronização de código**: A padronização gera um melhor entendimento do código fonte. Assim a padronização do código está atrelada a qualidade do código em relação a manutenibilidade do códigoque pode ser medico através da métrica do número de erros referentes à folha de estilo. 

**Pareamento**: Dentre os objetivos do pareamento destacam-se simplicidade de código, decrescimo da quantidade de bugs e disseminação do conhecimento. Dado isso o pareamento ajuda na qualidade do produto com maior manutenibilidade e pode ser inferido pelas métricas de duplicação de código e complexidade ciclomática. Portanto, o melhoramento dessas métricas indicam que o pareamento será, de certa forma, uma real melhoria.

## Estímulo

<table>
  <tr>
    <td colspan="2"><b>E1: Utilizar o Processo</b></td>
  </tr>
  <tr>
    <td>Objeto</td>
    <td>Processo</td>
  </tr>
  <tr>
    <td>Propósito</td>
    <td>Garantir a utilização do processo</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Melhoria de processo</td>
  </tr>
  <tr>
    <td>Ponto de vista</td>
    <td>Das equipes de Processo, Qualidade e Desenvolvimento.</td>
  </tr>
  <tr>
    <td>Contexto</td>
    <td>UnBFeelings</td>
  </tr>
</table>

## Necessidade 1.1 - Avaliação e Acompanhamento da participação dos alunos

### Benefício 1.1.1 - Cooperação entre os alunos

#### Métrica 1.1.1.1 - Visão individual da equipe


<table>
  <tr>
    <th colspan="2">Visão individual da equipe</th>
  </tr>
  <tr>
    <th>Objetivo de Medição</th>
    <td>Avaliação e acompanhamento da participação dos alunos</td>
  </tr>
  <tr>
    <th>Descrição</th>
    <td>Cada equipe seja GQA, Processo e Desenvolvimento possui organização interna. Assim, essa métrica é responsável por resumir a visão individual de cada membro sobre sua própria equipe.</td>
  </tr>
  <tr>
    <th>Fórmula</th>
    <td>
        Será computado a frequência de cada valor da escala na totalidade de perguntas de formulário a ser realizado por cada membro da equipe.
    </td>
  </tr>
  <tr>
    <th>Escala</th>
    <td>1 - Péssimo    2 - Ruim    3 - Regular    4 - Bom     5 - Excelente</td>
  </tr>
  <tr>
    <th>Coleta</th>
    <td>Responsável: Equipe de medição</td>
  </tr>
  <tr>
    <th>Procedimento</th>
    <td>Criação e aplicação de um formulário de perguntas em escala de 1 a 5 que deve ser realizado por toda a turma, porém dividida em suas respectivas equipes.</td>
  </tr>
  <tr>
    <th>Análise</th>
    <td>
        Serão levadas em consideração a posição da equipe em um patamar caso obtenha mais de 20% de frequência nele. Exemplo:
     <ul>
        <li> 5 - Excelente: 30%</li>
        <li>4 - Bom: 20%</li>
        <li>3 - Regular: 15%</li>
        <li>2 - Ruim: 15%</li>
        <li>1 - Péssimo: 20%</li>
     </ul>
     Análise: a equipe se encontra em maioria em um patamar excelente, porém ressaltam-se aspectos em nível bom e péssimo que devem ser monitorados.
    </td>
  </tr>
  <tr>
    <th>Providência</th>
    <td>Avaliar os pontos considerados de péssimo a regular pela equipe e documentar quais seriam as causas desses problemas.</td>
  </tr>
</table>

***

## Necessidade 1.2 - Garantia da entrega do Produto

### Benefício 1.2.1 - Satisfação da Alta Gerência

#### Métrica 1.2.1.1 - Avaliação das apresentações parciais

<table>
  <tr>
    <th colspan="2">Avaliação das apresentações parciais</th>
  </tr>
  <tr>
    <th>Objetivo de Medição</th>
    <td>Garantir que os alunos alcancem os objetivos esperados na realização das atividades solicitadas pela alta gerência</td>
  </tr>
  <tr>
    <th>Descrição</th>
    <td>Durante cada ciclo as esquipes possuem atividades específicas que são solicitadas pela alta gerência, tais atividades colaboram para a construção do conhecimento necessário para a disciplina. Dessa forma sua devida realização colabora para o aprendizado da equipe.</td>
  </tr>
  <tr>
    <th>Fórmula</th>
    <td>
    NAP = 1 - (0.15*TIA),<BR><BR>
    Onde:<br><br>
    NAP = Notas de Apresentação Parcial<BR>
    TIA = Tópicos Insatisfatórios Apontados<br>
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
    <td>Após a realização de cada apresentação, ou conversa com a alta gerência deve ser solicitado o parecer a respeito do resultado alcançado pela equipe.</td>
  </tr>
  <tr>
    <th>Análise</th>
    <td>
      <ul>
        <li>Muito Satisfeito: 75% ~ 100%</li>
        <li>Satisfeito: 60% ~ 75%</li>
        <li>Insatisfeito: 40% ~ 60%</li>
        <li>Muito Insatisfeito: 0% ~ 40%</li>
      </ul>
    </td>
  </tr>
  <tr>
    <th>Providência</th>
    <td>Avaliar os pontos indicados e priorizar os mais relevantes para a atividade de corrigi-los, caso seja possível realizar uma nova apresentação, se não apenas realizar as melhorias e/ou correções necessárias para que o produto final de trabalho tenha um resultado mais positivo.</td>
  </tr>
</table>

### Benefício 1.2.2 - Satisfação do Cliente


#### Métrica 1.2.2.1 - Notas das equipes dado pelo cliente

<table>
  <tr>
    <th colspan="2">Notas das equipes dada pelo cliente</th>
  </tr>
  <tr>
    <th>Objetivo de Medição</th>
    <td>Garantir aos alunos a disponibilidade do indicador de desempenho</td>
  </tr>
  <tr>
    <th>Descrição</th>
    <td>Relação sobre o desempenho da Equipe de Desenvolvimento na release</td>
  </tr>
  <tr>
    <th>Fórmula</th>
    <td>NEDPQ = (0.6*ERC + 0.4*ART),<BR><BR>
    Onde:<br><br>
    NEDPQ = Notas da Equipe dados pelo cliente<BR>
    ERC = Entrega de Requisitos do Cliente<br>
    ART = Adesão aos Requisitos Técnicos<br>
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
    <td>Deve-se obter essa informação ao término de cada release, observando a avaliação dada pelo Cliente na apresentação</td>
  </tr>
  <tr>
    <th>Análise</th>
    <td>
      <ul>
        <li>Ótimo: 100</li>
        <li>Bom: 70 ~ 99</li>
        <li>Regular: 50 ~ 69</li>
        <li>Ruim: 0 ~ 49</li>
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


#### Métrica 1.2.2.2 - Percentual de issues entregues dentro do prazo

<table>
  <tr>
    <th colspan="2">Percentual de issues entregues dentro do prazo</th>
  </tr>
  <tr>
    <th>Objetivo de Medição</th>
    <td>Verificar pontos de atraso em entregas de funcionalidade</td>
  </tr>
  <tr>
    <th>Descrição</th>
    <td>Relação entre o número de issues planejadas numa sprint e o número de issues entregues até a deadline da sprint</td>
  </tr>
  <tr>
    <th>Fórmula</th>
    <td>PIEDP = (NIRNP/NIPNR) * 100,<BR><BR>
    Onde:<br><br>
    PIEDP = Porcentagem de Issues entregues no prazo<BR>
    NIRNP = Número de issues realizadas na sprint<br>
    NIPNR = Número de issues planejadas na release<br>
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
    <td>Deve-se verificar no github dentro das issues a milestone (data de entrega da issue) e a data em que a issue foi marcada como realizada, anotar em tabela de excel e fazer os cálculos.</td>
  </tr>
  <tr>
    <th>Análise</th>
    <td>
      <ul>
        <li>Bom: 85% ~ 100%</li>
        <li>Regular: 70% ~ 85%</li>
        <li>Ruim: 0% ~ 70%</li>
      </ul>
    </td>
  </tr>
  <tr>
    <th>Providência</th>
    <td>Investigar as dificuldades de realização das issues para melhor planejamento dos pareamentos, replanejamento das próprias issues para modularizá-las em atividades menores e garantir um incremento de software ao cliente.</td>
  </tr>
</table>

### Benefício 1.2.3 - Feedback da metodologia utilizada

#### Métrica 1.2.3.1 - Quantidade de alterações realizadas na metodologia

<table>
  <tr>
    <th colspan="2">Quantidade de alterações realizadas na metodologia</th>
  </tr>
  <tr>
    <th>Objetivo de Medição</th>
    <td>Verificar se a metodologia está adequada a disciplina</td>
  </tr>
  <tr>
    <th>Descrição</th>
    <td>Relação entre o número de problemas apontados pelos alunos por número de alterações implementadas</td>
  </tr>
  <tr>
    <th>Fórmula</th>
    <td>NAI = AIGQA + AIDEV + AIPROC + AIMPS,<BR><BR>
    Onde:<br><br>
    NAI = Número de Alterações Implementadas<BR>
    AIGQA = Alterações Implementadas em GQA<br>
    AIDEV = Alterações Implementadas em Desenvolvimento<br>
    AIPROC = Alterações Implementadas em Processo<br>
    AIMPS = Alterações Implementadas em MPS (Disciplina de forma geral)<br>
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
    <td>Após cada troca dos grupos, realizar um levantamento dos pontos negativos a serem melhorados, e após a troca do ciclo fazer o levantamento das mudanças implementadas para o novo ciclo</td>
  </tr>
  <tr>
    <th>Análise</th>
    <td>
      <ul>
        <li>Metodologia Adequada: 0-10</li>
        <li>Metodologia Precisa de Ajustes: 11-20</li>
        <li>Metodologia Incompatível: 21+</li>
      </ul>
    </td>
  </tr>
  <tr>
    <th>Providência</th>
    <td></td>
  </tr>
</table>

***

## Necessidade 1.3 - Qualidade do Produto

### Benefício 1.3.1 - Manutenibilidade

#### Métrica 1.3.1.1 - Número de erros referentes a folha de estilo 

Métrica relatada no seguinte [link](https://github.com/UnbFeelings/unb-feelings-docs/wiki/GQM#23-n%C3%ADvel-quantitativo-m%C3%A9tricas-e-rastreabilidade).

#### Métrica 1.3.1.2 - Complexidade ciclomática

Métrica relatada no seguinte [link](https://github.com/UnbFeelings/unb-feelings-docs/wiki/GQM#23-n%C3%ADvel-quantitativo-m%C3%A9tricas-e-rastreabilidade).

#### Métrica 1.3.1.3 - Percentual de métricas coletadas

Métrica relatada no seguinte [link](https://github.com/UnbFeelings/unb-feelings-docs/wiki/GQM#13-n%C3%ADvel-quantitativo-m%C3%A9tricas-e-rastreabilidade).

#### Métrica 1.3.1.4 - Duplicação de código

Métrica relatada no seguinte [link](https://github.com/UnbFeelings/unb-feelings-docs/wiki/GQM#23-n%C3%ADvel-quantitativo-m%C3%A9tricas-e-rastreabilidade).

***

## Necessidade 1.4 - Controle e Acompanhamento do Projeto

### Benefício 1.4.1 - Satisfação dos alunos

#### Métrica 1.4.1.1 - Sentimento Estudantil

<table>
  <tr>
    <th colspan="2">Sentimento Estudantil</th>
  </tr>
  <tr>
    <th>Objetivo de Medição</th>
    <td>Avaliação e acompanhamento de como estão os sentimento dos alunos com projeto e process</td>
  </tr>
  <tr>
    <th>Descrição</th>
    <td>Cada equipe seja GQA, Processo e Desenvolvimento possui organização e atividades internas. Assim, essa métrica é responsável por resumir como os alunos estão se sentindo em relação ao projeto.</td>
  </tr>
  <tr>
    <th>Fórmula</th>
    <td>
        Será computado a frequência de cada valor da escala na totalidade de perguntas de formulário a ser realizado por cada membro da equipe.
    </td>
  </tr>
  <tr>
    <th>Escala</th>
    <td>1 - Péssimo    2 - Ruim    3 - Regular    4 - Bom     5 - Excelente</td>
  </tr>
  <tr>
    <th>Coleta</th>
    <td>Responsável: Equipe de medição</td>
  </tr>
  <tr>
    <th>Procedimento</th>
    <td>Criação e aplicação de um formulário de perguntas em escala de 1 a 5 que deve ser realizado por toda a turma, porém dividida em suas respectivas equipes.</td>
  </tr>
  <tr>
    <th>Análise</th>
    <td>
        Serão levadas em consideração a posição da equipe em um patamar caso obtenha mais de 20% de frequência nele. Exemplo:
     <ul>
        <li> 5 - Excelente: 30%</li>
        <li>4 - Bom: 20%</li>
        <li>3 - Regular: 15%</li>
        <li>2 - Ruim: 15%</li>
        <li>1 - Péssimo: 20%</li>
     </ul>
     Análise: a equipe se encontra em maioria em um patamar excelente, porém ressaltam-se aspectos em nível bom e péssimo que devem ser monitorados.
    </td>
  </tr>
  <tr>
    <th>Providência</th>
    <td>Avaliar os pontos considerados de péssimo a regular pela equipe e documentar quais seriam as causas desses problemas.</td>
  </tr>
</table>

#### Métrica 1.4.1.2 - Desempenho avaliado

<table>
  <tr>
    <th colspan="2">Desempenho Avaliado</th>
  </tr>
  <tr>
    <th>Objetivo de Medição</th>
    <td>Verificar a satisfação dos alunos quanto ao desempenho avaliado pelos gestores.</td>
  </tr>
  <tr>
    <th>Descrição</th>
    <td>É o preenchimento de formulário online para verificar qual a nota que a equipe recebeu, o quão correta foi essa nota, o quanto o aluno percebeu que contribuiu ao projeto e se a avaliação foi coerente.</td>
  </tr>
  <tr>
    <th>Fórmula</th>
    <td>DA = NT,<BR><BR>
    Onde: <br><br>
     * <BR>
     * <br>
     * <br>
    * <br>
     * <br>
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
    <td>Após coletar essa métrica e avaliar quão discrepante são os desempenhos avaliados e auto avaliação, realizar reuniões para entender formas de melhorar a nota, quais tarefas foram mais difíceis de serem realizadas, a origem das dificuldades, e priorizar mudanças de atitude das equipes.</td>
  </tr>
  <tr>
    <th>Análise</th>
    <td>
      <ul>
        <li></li>
        <li></li>
        <li></li>
      </ul>
    </td>
  </tr>
  <tr>
    <th>Providência</th>
    <td></td>
  </tr>
</table>

### Benefício 1.4.2 - Visão Macro do Projeto

#### Métrica 1.4.2.1 - Quantidade de Não-conformidades

<table>
  <tr>
    <th colspan="2">Quantidade de Não-conformidades</th>
  </tr>
  <tr>
    <th>Objetivo de Medição</th>
    <td>Avaliação e acompanhamento da situação de falhas encontradas no projeto</td>
  </tr>
  <tr>
    <th>Descrição</th>
    <td>A equipe de GQA, é responsável por apontar as não-conformidades do projeto, e através desa coleta poderá ser possível verificar a quantidade de não-conformidades para saber como está o andamento do projeto e onde deve-se haver um esforço para melhora.</td>
  </tr>
  <tr>
    <th>Fórmula</th>
    <td>
        Será composto do somatório de todas as não-conformidades encontradas.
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
    <td>Levantamento através da análise feito pela equipe de GQA de quantas não-conformidades foram encontradas</td>
  </tr>
  <tr>
    <th>Análise</th>
    <td>
        Serão levadas em consideração a quantidade de não-conformidades que foram encontradas, tendo em vista que o ideal é está métrica sempre estar menor a cada coleta, mostrando um engajamento da equipe em resolver as não conformidades e seguir o que foi planejado.
    </td>
  </tr>
  <tr>
    <th>Providência</th>
    <td>Avaliar o que está acontecendo caso a métrica não diminua ou aumente, tentando propor melhorias no processo para que seja sanada essas não-conformidades.</td>
  </tr>
</table>

#### Métrica 1.4.1.2 - Percentual de métricas coletadas

Métrica relatada no seguinte [link](https://github.com/UnbFeelings/unb-feelings-docs/wiki/GQM#23-n%C3%ADvel-quantitativo-m%C3%A9tricas-e-rastreabilidade).

#### Métrica 1.4.1.3 - Percentual de pontos concluidos

<table>
  <tr>
    <th colspan="2">Percentual de pontos entregues por sprints</th>
  </tr>
  <tr>
    <th>Objetivo de Medição</th>
    <td>Avaliação e acompanhamento da situação de falhas encontradas no projeto</td>
  </tr>
  <tr>
    <th>Descrição</th>
    <td>Calcula a razão entre pontos concluídos e pontos planejados por sprint</td>
  </tr>
  <tr>
    <th>Fórmula</th>
    <td>PES = (QPC/QPP) * 100,<br><br>
    Onde:<br><br>
    PES = percentual de pontos entregues por sprints<br>
    QPC = a quantidade de pontos concluídos<br>     QPP = a quantidade de pontos planejados<br></br>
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
    <td>Reunião de planejamento de sprint, avaliar a quantidade de pontos não concluídos.</td>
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
    <td>Verificar a quantidade de pontos não concluídos por _sprint_ para melhor se adequar o planejamento de sprints futuras.</td>
  </tr>
</table>
