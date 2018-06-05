## 1. Introdução
Esta página tem por objetivo armazenar as métricas de melhoria de processo para a primeira melhoria proposta, que podem ser encontradas neste [link](https://github.com/UnbFeelings/unb-feelings-docs/wiki/M%C3%A9tricas-para-avaliar-a-Melhoria-do-Processo), bem como analisar se os benefícios esperados com as mudanças foram realmente alcançados.

## 2. Métricas coletadas
Vale ressaltar que algumas das métricas de melhoria definidas não foram coletadas para essa Sprint, devido a impossibilidade de fazê-lo, levando em conta que a Sprint já havia começado e terminado algum tempo antes destas métricas estarem definidas de fato.

### 2.1. Sprint 2

#### 2.1.1. Métrica X

#### 2.1.2. Métrica X

#### 2.1.3. Métrica de Manutenibilidade

#### 2.1.3.1 Aderência aos Padrões de Código

##### 2.1.3.1.1 Percentual de código testado

O percentual de código testado foi obtido da análise a partir da ferramenta incluída na integração contínua, o [coveralls][coveralls].

A cobertura de testes no [Repositório do APP][Repositório do APP] é de 38% na branch develop.

A cobertura de testes no [Repositório da API][Repositório da API] é de 86.832% na branch develop.

##### 2.1.3.1.2 Número de erros referentes a folha de estilo proposta

O número de erros foi obtido através da análise realizada pela ferramenta [eslint][eslint] incluída na integração contínua.

O número de erros encontrados pelo [eslint][eslint] no [Repositório do APP][Repositório do APP] foi 0.

Não há folha de estilo configurada na integração contínua do [Repositório da API][Repositório da API].

#### 2.1.3.2 Complexidade ciclomática

A complexidade ciclomática foi obtida através da análise na ferramenta [Sonar][Sonar].

No [Repositório do APP][Repositório do APP] a ferramenta reportou uma complexidade ciclomática de 180, dividida em 141 métodos, caracterizando uma complexidade de 1.27 por método.

No [Repositório da API], a ferramenta reportou uma complexidade ciclomática de 149, dividida em 94 métodos, caracterizando uma complexidade de 1.58 por método.

#### 2.1.3.3 Duplicação de código

A porcentagem de duplicação de código foi obtida através da análise realizada pela ferramenta [sonar][sonar].

No [Repositório do APP], não foram encontrados blocos de código duplicado segundo a análise da ferramenta [sonar].

No [Repositório da API], também não foram encontrados blocos de código duplicado.

### 2.2. Sprint 3

#### 2.2.1. Métrica X

#### 2.2.2. Métrica X

#### 2.2.3. Métrica de Manutenibilidade

#### 2.2.3.1 Aderência aos Padrões de Código

##### 2.2.3.1.1 Percentual de código testado

O percentual de código testado foi obtido da análise a partir da ferramenta incluída na integração contínua, o [coveralls][coveralls].

A cobertura de testes no [Repositório do APP][Repositório do APP] é de 23.96% na branch develop.

A cobertura de testes no [Repositório da API][Repositório da API] é de 87.405% na branch develop.


##### 2.2.3.1.2 Número de erros referentes a folha de estilo proposta

O número de erros foi obtido através da análise realizada pela ferramenta [eslint][eslint] incluída na integração contínua.

O número de erros encontrados pelo [eslint][eslint] no [Repositório do APP][Repositório do APP] foi 0.

Não há folha de estilo configurada na integração contínua do [Repositório da API][Repositório da API].

#### 2.2.3.2 Complexidade ciclomática

A complexidade ciclomática foi obtida através da análise na ferramenta [Sonar][Sonar].

No [Repositório do APP][Repositório do APP] a ferramenta reportou uma complexidade ciclomática de 244, dividida em 186 métodos, caracterizando uma complexidade de 1.31 por método.

No [Repositório da API], a ferramenta reportou uma complexidade ciclomática de 165, dividida em 102 métodos, caracterizando uma complexidade de 1.61 por método.

#### 2.2.3.3 Duplicação de código

A porcentagem de duplicação de código foi obtida através da análise realizada pela ferramenta [sonar][sonar].

No [Repositório do APP], não foram encontrados blocos de código duplicado segundo a análise da ferramenta [sonar].

No [Repositório da API], também não foram encontrados blocos de código duplicado.

### 2.4. Satisfação da Alta Gerência
#### 2.4.1. Avaliação das apresentações parciais

Não foi possível realizar a coleta da métrica pois não foram disponibilizados pela Alta Gerência as notas de apresentação parcial e os tópicos insatisfatórios. Assim, essa métrica tem sua análise e providência também impedidas.


## 3. Análise da Mudança


---

[eslint]:https://eslint.org/
[sonar]:https://www.sonarqube.org/
[coveralls]:https://coveralls.io/github/UnbFeelings/
[Repositório da API]:https://github.com/UnbFeelings/unb-feelings-api
[Repositório do APP]:https://github.com/UnbFeelings/unb-feelings-web-app