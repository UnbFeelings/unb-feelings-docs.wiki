## 1. Relatório de Desempenho da Sprint 2 Release 3
### 1.1 Identificadores da Sprint

* _Número da Sprint: 2_
* _Release: 3_
* _Planejamento da Sprint: [Planejamento]_
* _Data: 26/06/2018 até 03/06/2018_
* _Resultados de Coleta de Métricas: [Resultados][Métricas]_

#### 1.1.1 Responsáveis

Jeferson Alves

### 1.2 Desempenho
#### 1.2.1 Processo

O objetivo GQM quanto ao processo (ver [Plano GQM]) é __Garantir que o processo seja adequado ao contexto da equipe__. Desta forma, busca-se saber se a equipe de desenvolvimento está aderindo ao processo desenhado.
Para responder esta questão elaborou-se a métrica de aderência ao processo, esta consiste na razão do número de atividades realizadas pelo número de atividades planejadas. Ao coletar a métrica verificou-se que seu valor foi 100%, indicando aderência total ao processo. Este resultado é considerado ótimo e permanece o mesmo desde a sprint anterior, e é substancialmente maior que na sprint 2 da segunda Release. Os artefatos planejados também foram todos entregues.

A totalidade das métricas planejadas puderam ser coletadas nesta sprint, de forma que a métrica associada à coleta atingiu o valor de 100%. O percentual de melhorias das métricas foi considerado bom, assumindo o valor de 72,2%.

#### 1.2.2 Produto

Os objetivos para o produto são __Garantir que o software atenda as necessidades do cliente__ e __Garantir a manutenibilidade__, para talb busca-se saber se o produto atende as necessidades do cliente, se o código está testado, segue boas práticas de programação e quanto está documentado.

Das histórias planejadas para a sprint foram entregues um total de 88.89%, sendo que o valor é o mesmo para 
histórias relacionadas ao frontend e backend. Importante notar que na sprint passada a equipe não conseguiu entregar nenhuma história e nesta, mesmo planejando com as dívidas da sprint anterior, conseguiram entregar um bom percentual, isso provavelmente decorre do aumento do conhecimento nas tecnologias do projeto. O percentual de código testado se manteve inalterado com relação a sprint anterior, os valores são idênticos para backend e frontend, isso indica que o novo código introduzido ao realizar as histórias foi testado na mesma proporção.

A complexidade ciclomática sofreu um ligeiro aumento chegando ao valor de 1,5%. Erros de folha de estilo não foram identificados, como nas sprints passadas. Observou-se aumento na duplicação de código, especificamente no frontend da aplicação, essa métrica atingiu o valor 7. Esses valores indicam queda na qualidade do código adicionado.

Na API, o percentual de documentação dos endpoints que vinha de uma queda de 3 pontos percentuais na transição entre a sprint 3 da realease 2 e a sprint 1 da release 3, teve ligeiro aumento. Isso indica que endpoints não documentados em sprints anteriores ou possíveis endpoints adicionados, foram documentados nesta sprint.

O percentual de comentários se manteve constante em relação a sprint anterior, indicando a manutenção do padrão de codificação da equipe. Em geral as métricas de código se manteram estáveis, isto pode ser causa de uma baixa quantidade de código adicionado ou manutenção dos padrões de programação da equipe.

#### 1.2.3 Equipe

O objetivo GQM com relação a equipe é __Monitorar a equipe de desenvolvimento__, buscando para isso saber se este é satisfatório. Para isso foi monitorado o burndown e velocity da equipe de desenvolvimento.

O burndown traz a visão sobre o progresso do desenvolvimento num dado período, no período em questão todas as issues foram fechadas ao fim da sprint fazendo o burndown cair bruscamente. O velocity fechou em 24 pontos, um valor substancial, tendo em vista que o mesmo foi 0 na sprint passada. Historicamente o valor costumava beirar 8 pontos, e isso sugere que existiram mudanças nos critérios de pontuação ou mesmo dificuldade por parte da equipe com as tecnologias.

### 1.3 Melhorias Propostas

|Métrica|Melhoria Proposta|
|:--:|:--:|
|Percentual de aderência ao processo| Manter o ritmo de trabalho|
|Percentual de artefatos planejados concluídos por sprint|Documentar artefatos realizados ou o motivo da não realização|
|Percentual de métricas coletadas| Manter o ritmo de trabalho e documentar ferramentas e procedimentos de coleta para que novas equipes possam se apropriar com rapidez|
|Percentual de melhoria de métricas|Seguir demais propostas, pois esta métrica é afetada pelas demais|
|Percentual de critérios de aceitação concluídos por feature|Identificar nos pull requests os critérios atendidos pelo incremento entregue|
|Percentual de histórias entregues por sprints|As histórias entregues vem aumentando e a familiaridade com as tecnologias parece ter influenciado. Propõem-se a contínua troca de conhecimento, com a manutenção e possível intensificação dos pareamentos, além de planejar as sprints considerando a capacidade de equipe e não os desejos do cliente|
|Percentual de código testado|Manter a entrega de testes junto às funcionalidades e testar códigos ainda não testados|
|Complexidade Ciclomática|Modularizar funções e componentes grandes e complexas aplicando técnicas de clean code|
|Número de erros referentes a folha de estilo proposta|Integração de ferramenta de folha de estilo no CI da aplicação e/ou nas plataformas de desenvolvimento. Recomenda-se optar por ferramentas que apontem os erros e auxiliem na correção|
|Duplicação de código|A duplicação ocorreu geralmente no frontend, e uma recomendação é o uso dos padrões React para desenvolvimento|
|Percentual de endpoints documentados|A documentação dos endpoints têm sido satisfatória restando apenas documentar o poucos ainda sem documentação|
|Percentual de comentários no código|Ferramentas de folha de estilo podem também identificar necessidade de comentários|
|Burndown|Fechar a issue em questão após concluído o seu mínimo funcional|

[Plano GQM]:https://github.com/UnbFeelings/unb-feelings-docs/wiki/GQM
[Planejamento]:https://github.com/UnbFeelings/unb-feelings-docs/wiki/Planejamento-da-Sprint-2-Release-3
[Métricas]:https://github.com/UnbFeelings/unb-feelings-docs/wiki/M%C3%A9tricas-Sprint-2-Release-3
[api]:https://github.com/UnbFeelings/unb-feelings-api
[app]:https://github.com/UnbFeelings/unb-feelings-web-app