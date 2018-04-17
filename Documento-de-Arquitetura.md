# Documento de Arquitetura

## Sumário
1. [Introdução](#1-introdu%C3%A7%C3%A3o)   
  1.1. [Finalidade](#11-finalidade)     
  1.2. [Escopo](#12-escopo)             
  1.3. [Visão geral](#13-vis%C3%A3o-geral)      
2. [Representação da Arquitetura](#2-representa%C3%A7%C3%A3o-da-arquitetura)     
3. [Metas e Restrições da Arquitetura](#3-metas-e-restri%C3%A7%C3%B5es-da-arquitetura)   
    3.1 [Metas](#31-metas)      
    3.2 [Restrições](#32-restri%C3%A7%C3%B5es)
4. [Visão Lógica](#4-visão-lógica)
5. [Desempenho](#5-desempenho)          
6. [Qualidade](#6-qualidade)     
***
## 1. Introdução
### 1.1. Finalidade
<div align="justify">Este documento fornece uma visão arquitetural abrangente do projeto UnB-Feelings, usando diversas visões de arquitetura para representar diferentes características do sistema. Assim como define e registra as decisões arquiteturais significativas tomadas em relação ao sistema.</div>

### 1.2. Escopo
<div align="justify">Este documento abrange assuntos relacionados as metas e restrições da arquitetur, uma visão lógica, descreve a estrutura geral do modelo de implementação, fornece uma perspectiva do modelo de classes do sistema, e por fim descreve características de desempenho e qualidade.</div>

### 1.3. Visão Geral
<div align="justify">Este artefato apresenta uma visão geral e detalhada da arquitetura do software que será desenvolvido. Para isso apresenta visões diferentes, são elas: lógica, de implementação e de dados, além de alguns requisitos de desempenho e qualidade.</div>

## 2. Representação da Arquitetura 
<div align="justify">Para desenvolver o projeto serão utilizados dois modelos de arquitetura, um no desenvolvimento da API REST e outro no desenvolvimento da aplicação front-end.
No desenvolvimento da API REST será utilizado o framework Django em conjunto com o Django REST framework. O Django é um framework que utiliza da arquitetura MTV (Model-Template-View). Porém, no projeto não utilizaremos a camada template do Django, pois o React fará esse papel. Essa ligação entre o React e a API REST, será feita através de métodos do protocolo HTTP através da URL.
</div>

![](https://i.imgur.com/8zbPwsy.png)
![](https://i.imgur.com/jalFLNB.png)

## 3. Metas e Restrições da Arquitetura
### 3.1. Metas  
<div align="justify">O produto deverá ser capaz de manter as publicações anônimas e também deverá suportar o acesso de qualquer dispositivo com acesso a internet. O software deve possuir testes que validem suas funcionalidades e deve atender aos requisitos não funcionais.</div>  

### 3.2. Restrições  
<div align="justify"> O desenvolvimento do sistema será dividido em back-end e front-end. O back-end será desenvolvido em python, versão 3.6, com a framework de Django Rest Framework, versão 3.3.7. 
</div>  

<div align="justify"> O front-end do projeto será desenvolvido em javascript, utilizado o framework React. Para utilização do sistema o usuário deverá possuir conexão com a internet.
</div>  

## 4. Visão Lógica

### 4.1. Diagrama de classes

![Diagrama de classes](https://i.imgur.com/ScfAfbS.png)

## 5. Desempenho   
<div align="justify">O desempenho do sistema será afetado por fatores como a velocidade da conexão do usuário com a internet, a quantidade de requisições sendo realizadas a partir dos filtros utilizados durante as buscas das publicações.</div>     

## 6. Qualidade  
<div align="justify">O desenvolvimento do sistema deve estar em conformidade a arquitetura proposta pela equipe de desenvolvimento e também deverá respeitar as métricas de qualidade estabelecidas pela equipe de qualidade.</div>  