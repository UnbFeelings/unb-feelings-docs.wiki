## 1. Épico 01

### 1.1. Feature 01

#### 1.1.1. (E01F01US01) - Eu, como usuário, desejo publicar em um perfil de um usuário para poder apoiar um perfil.

**Critérios de Aceitação**
- O usuário deve ser capaz de apoiar outro perfil de forma anônima.
- O usuário deve ser capaz de postar uma mensagem nesse perfil.

### 1.2. Feature 02

#### 1.2.1. (E01F02US01) - Eu, como usuário, desejo visualizar os apoios dados ao meu perfil para saber qual o feedback dos demais alunos para com meu sentimento.

**Critérios de Aceitação**
(Caixa de entrada)
- O usuário apoiado deve ser capaz de visualizar os apoios prestados a ele.
- Outros usuários não devem ser capazes de visualizar os apoios de outros perfis.

#### 1.2.2. (E01F02US02) - Eu, como usuário, desejo visualizar os apoios que foram prestados através do meu perfil para visualizar os feedbacks que enviei aos outros alunos.

**Critérios de Aceitação**
(Caixa de saída)
- O usuário apoiado deve ser capaz de visualizar os apoios que ele prestou.
- Outros usuários não devem ser capazes de visualizar os apoios que um usuário específico prestou.

#### 1.2.3. (E01F02US03) - Eu, como usuário, desejo excluir apoio prestado à mim por outro perfil para apagar um feedback que não foi do meu agrado.

**Critérios de Aceitação**
- Com base na visualização dos apoios, o usuário deve ser capaz de excluir um apoio do seu perfil.

## 2. Épico 02

### 2.1. Feature 01

#### 2.1.1 (E02F01US01) - Eu, como usuário, desejo bloquear perfil de um outro usuário para evitar receber mensagens indesejadas de um usuário em específico.

**Critérios de Aceitação**
- Um usuário deve ser capaz de bloquear um perfil de um outro usuário em um apoio feito por um usuário.
Exemplo:
![image](https://user-images.githubusercontent.com/20937537/41513130-474c1aa6-726d-11e8-9703-c6ff39e71e47.png)

- Deve existir uma confirmação para bloqueio de usuários.

- Dado um usuário X que bloqueou um usuário Y:
  - O usuário X não deve ser capaz de acessar informações referentes ao usuário Y;
  - O usuário Y não deve ser capaz de acessar informações referentes ao usuário X.

### 2.2. Feature 02

#### 2.2.1. (E02F02US01) - Eu, como usuário, desejo visualizar uma lista de usuários que bloqueei para poder desbloquear um usuário já bloqueado.

**Critérios de Aceitação**
- O usuário deve ser capaz de visualizar todos os usuários que foram bloqueados por ele.

#### 2.2.2. (E02F02US02) - Eu, como usuário, desejo desbloquear um usuário que foi bloqueado anteriormente para retomar a interação com ele.

**Critérios de Aceitação**
- O usuário deve ser capaz de desbloquear um usuário.
- O usuário deve ser alertado do desbloqueio de outro usuário.

- Dado um usuário X que desbloqueou um usuário Y:
  - O usuário X deve ser capaz de acessar informações referentes ao usuário Y;
  - O usuário Y deve ser capaz de acessar informações referentes ao usuário X.