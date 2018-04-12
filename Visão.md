# Unb Feelings 

# Documento de Visão

* [Documento de Visão](#documento-de-visão)
  * [Histórico de Revisão](#histórico-de-revisão)
  * [1: Introdução](#1-introdução)
     * [1.1 Propósito](#11propósito)
     * [1.2 Escopo](#12escopo)
     * [1.3 Definições, acrônimos e abreviações](#13definições-acrônimos-e-abreviações)
     * [1.4 Referências](#14-referências)
     * [1.5 Visão Geral](#15-visão-geral)
   * [2: Posicionamento](#2-posicionamento)
     * [2.1 Oportunidade de Negócios](#21-oportunidade-de-negócios)
     * [2.2 Instrução do Problema](#22-instrução-do-problema)
     * [2.3 Instrução de Posição do Produto](#23-instrução-de-posição-do-produto)
   * [3:  Descrições da Parte Interessada e do Usuário](#3--descrições-da-parte-interessada-e-do-usuário)
     * [3.1 Resumo da Parte Interessada](#31-resumo-da-parte-interessada)
     * [3.2  Resumo do Usuário](#32--resumo-do-usuário)
     * [3.3 Ambiente do Usuário](#33-ambiente-do-usuário)
     * [3.4 Perfis das Partes Interessadas](#34-perfis-das-partes-interessadas)
     * [3.5 Perfil dos Usuários](#35-perfil-dos-usuários)
     * [3.6 Principais Necessidades da Parte Interessada ou do Usuário](#36-principais-necessidades-da-parte-interessada-ou-do-usuário)
     * [3.7 Alternativas e Concorrência](#37alternativas-e-concorrência)
   * [4: Visão Geral do Produto](#4visão-geral-do-produto)
     * [4.1 Perspectiva do Produto](#41perspectiva-do-produto)
     * [4.2 Resumo das Capacidades](#42resumo-das-capacidades)
     * [4.3 Licenciamento e Instalação](#43licenciamento-e-instalação)
   * [5: Recursos do Produto](#5recursos-do-produto)
   * [6: Restrições](#6-restrições)
     * [6.1 Restrições de sistema](#61-restrições-de-sistema)
     * [6.2 Restrições externas](#62-restrições-externas)
     * [6.3 Restrições de design](#63-restrições-de-design)
   * [7: Faixas de Qualidade](#7faixas-de-qualidade)
   * [8: Precedência e Prioridade](#8precedência-e-prioridade)
   * [9: Outros Requisitos do Produto](#9outros-requisitos-do-produto)
     * [9.1 Requisitos do Sistema](#91requisitos-do-sistema)
     * [9.2 Requisitos de Desempenho](#92requisitos-de-desempenho)


## Histórico de Revisão

|Data | Versão | Descrição | Autores |
|  ---  |  ---  |  ---  |  ---  |
|08/04/2018 | 0.0.1 | Abertura do documento | Mariana de Souza Mendes |
|08/04/2018 | 0.0.3 | Introdução e posicionamento | Mariana de Souza Mendes |
|12/04/2018 | 0.0.5 | Descrição da parte interessada e do usuário | Mariana de Souza Mendes |

## 1: Introdução

### 1.1	Propósito

O propósito deste documento é definir e especificar, de maneira ampla, as características pertinentes à aplicação solicitada pelo stakeholders do projeto. Este documento possui como objetivo definir o escopo, os recursos e o público alvo, que serão englobados pelo sistema, além das razões que levam às necessidades do mesmo. Visa explicar detalhes sobre a aplicação a ser desenvolvida: suas características, funcionalidades, como os usuários se relacionam nesse meio e possíveis restrições no desenvolvimento.

### 1.2	Escopo
O __UnB Feelings__ foi inspirado em hashtags utilizadas em redes sociais (como [Twitter](https://twitter.com/), [Facebook](https://www.facebook.com/) e [Instagram](https://www.instagram.com/)) para descrever situações típicas ou excêntricas que aconteceram na universidade.
O software possui como objetivo diagnosticar o estado psicológico de alunos e professores da Universidade de Brasília através de notificações voluntárias e de forma anonima para que o aluno ou professor não se sinta constrangido.

### 1.3	Definições, acrônimos e abreviações

| Abreviação | Definição |
| --------   | ------    |
|  UnB	| Universidade de Brasília |


### 1.4 Referências

### 1.5 Visão Geral

Este documento está organizado de maneira a se compreender primeiramente as funções e objetivos do projeto, seguidos pelos perfis de usuário e equipe de desenvolvimento. Por fim, são descritas as características técnicas da aplicação. Está organizado em: posicionamento, descrição da parte interessada e do usuário, visão geral e recursos do produto, restrições, faixas de qualidade, procedência e prioridade, requisitos e documentação do produto e apêndice.

## 2: Posicionamento

### 2.1 Oportunidade de Negócios

O UnB Feelings busca diagnosticar o estado psicológico de alunos e professores da Universidade de Brasília através de notificações voluntárias e compartilhá-las de forma anonima para que ninguém se sinta envergonhado e que os alunos ou professores possam ver que outras pessoas também podem sentir o mesmo. Também busca descrever situações típicas ou excêntricas que aconteceram na universidade.


### 2.2 Instrução do Problema

|  |  |
|---|---|
|**O problema é que**| a faculdade mexe bastante com o psicológico dos alunos e/ou professores |
|**O que afeta**| o próprio psicológico, o andamento das disciplinas e a convivência na faculdade |
|**Isso causa**| problemas psicológicos, desinteresse nas matérias e na faculdade |
|**E uma possível solução é**| a criação de um software que buscará diagnosticar o estado psicológico do usuário e de forma anonima irá compartilhar isso.|

### 2.3 Instrução de Posição do Produto


|  |  |
|--------|--------|
|**Para** | Alunos, professores e/ou funcionários |
|**Que**| que necessitam compartilhar o sentimento trazido pela faculdade |
|**O**| UnB Feelings |
|**É uma**| uma ferramenta que disponibiliza ao usuário a opção de compartilhar esse sentimento de forma anonima acerca de uma aula e/ou sobre o seu dia na faculdade. O usuário também pode ver seu próprio diagnóstico e assim analisar o dia ou aula que lhe causa mais estresse. O usuário também pode visualizar o sentimento de outros e apoiá-la. |
|**Diferente**| de outras ferramentas e das próprias redes sociais onde o usuário não consegue compartilhar algo de forma anonima e também não consegue um diagnóstico dos seus sentimentos. |

***
## 3:  Descrições da Parte Interessada e do Usuário
***

### 3.1 Resumo da Parte Interessada

| Nome | Descrição | Responsabilidade |
|------|------------|-----------------|
|Equipe de Desenvolvimento|Estudantes da Universidade de Brasília da disciplina Métodos de Desenvolvimento de Software|Participar de forma ativa, implementando o software descrito neste documento.|
|  |  |
|Clientes|Alunos(as), professores(as) e funcionários da Universidade de Brasília|Fazer o uso da aplicação|

### 3.2  Resumo do Usuário

| Nome | Descrição | Parte Interessada |
|------|-----------|-------------------|
| Aluno(a) | Estudante da UnB | Usuário |
| Professor(a) | Professor da UnB | Usuário |
| Funcionário(a) | Funcionário da UnB | Usuário |

### 3.3 Ambiente do Usuário

O acesso aos serviços da aplicação poderá ser feito por navegadores de internet, como o Mozilla Firefox, Google Chrome, Apple Safari.

### 3.4 Perfis das Partes Interessadas

#### 3.4.1 Equipe de desenvolvimento

|   |  |
|------------------------|--------------------|
| **Representantes** | Eliseu Egewarth, Gabriela Gama, Halê Valente, Renata Souza, Victor Arnaud, Mariana Mendes|
| **Descrição** | Desenvolvedores |
| **Tipo** | Estudantes da Universidade de Brasília da disciplina de Métodos de Desenvolvimento de Software |
| **Responsabilidade** | Desenvolvimento e Implementação da aplicação
| **Critério de sucesso** | Entregar o software com todas as suas funcionalidades dentro do prazo |
| **Envolvimento** | Alto |
| **Comentários ou problemas** | Dificuldades com o uso de novas ferramentas e linguagens de programação. |

#### 3.4.2 - Usuários do Aplicativo

|               |                |
|---------------|----------------|
|**Representantes** | Alunos(as), professores(as) e funcionários(as) da Universidade de Brasília |
| **Descrição**| Usuários que irão usufruir da aplicação e de suas informações.
|**Tipo** | Alunos(as), professores(as) e funcionários(as) |
|**Responsabilidade** | Usar a aplicação de forma a divulgar seus sentimentos a cerca da universidade em geral|
| **Critério de sucesso** | Fazer com que o usuário consiga compartilhar o que sente na faculdade de forma anonima|
| **Envolvimento** | Alto |
| **Comentários ou problemas** | - |

### 3.5 Perfil dos Usuários

#### 3.5.1 - Alunos da UnB

|               |           |
|---------------|----------|
| **Representante** | Usuários |
| **Descrição** | Alunos(as) da UnB |
| **Tipo** | Usuário |
| **Responsabilidade** | Usar a aplicação de forma a divulgar seus sentimentos a cerca da universidade em geral|
| **Critérios de sucesso** | Ser capaz de utilizar o sistema para divulgar seus sentimentos de forma anonima e/ou apoiar outro usuário |
| **Envolvimento** | Baixo |
| **Comentários ou Problemas** | - |

#### 3.5.2 - Professores(as) da UnB

|               |           |
|---------------|----------|
| **Representante** | Usuários |
| **Descrição** | Professores(as) da UnB |
| **Tipo** | Usuário |
| **Responsabilidade** | Usar a aplicação de forma a divulgar seus sentimentos a cerca da universidade em geral|
| **Critérios de sucesso** | Ser capaz de utilizar o sistema para divulgar seus sentimentos de forma anonima e/ou apoiar outro usuário |
| **Envolvimento** | Baixo |
| **Comentários ou Problemas** | - |

#### 3.5.3 - Funcionários(as) da UnB

|               |           |
|---------------|----------|
| **Representante** | Usuários |
| **Descrição** | Funcionários(as) da UnB |
| **Tipo** | Usuário |
| **Responsabilidade** | Usar a aplicação de forma a divulgar seus sentimentos a cerca da universidade em geral|
| **Critérios de sucesso** | Ser capaz de utilizar o sistema para divulgar seus sentimentos de forma anonima e/ou apoiar outro usuário |
| **Envolvimento** | Baixo |
| **Comentários ou Problemas** | - |


### 3.6 Principais Necessidades da Parte Interessada ou do Usuário

| Necessidade | Prioridades | Interesses | Solução atual | Solução proposta |
|-------------|-------------|------------|---------------|------------------|

### 3.7	Alternativas e Concorrência


## 4:	Visão Geral do Produto

### 4.1	Perspectiva do Produto

### 4.2	Resumo das Capacidades

### 4.3	Licenciamento e Instalação

A distribuição do software se dará sob a licença do MIT. Tal licença é aberta quanto a permissão para edição, visualização e utilização do software.

## 5:	Recursos do Produto

## 6: Restrições

### 6.1 Restrições de sistema

### 6.2 Restrições externas

### 6.3 Restrições de design

## 7:	Faixas de Qualidade


## 8:	Precedência e Prioridade


## 9:	Outros Requisitos do Produto


### 9.1	Requisitos do Sistema


### 9.2	Requisitos de Desempenho

