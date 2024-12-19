# Diagrama de Classes e Artefato de Arquitetura

Para a criação do diagrama de classes e artefato de arquitetura, foi utilizado a aplicação [draw.io](https://app.diagrams.net/#).

## Diagrama de Classes 
![show do milhao obi-Page-1 drawio (6)](https://github.com/user-attachments/assets/46e56bca-a253-4309-9a00-009e2cd46051)

### Descrição das Classes

**Cadastro (interface)**

* Atributos:
  * nome: String
  *  email: String
  *  senha: String

* Métodos:
  * cadastrarUser()
  * Detalhes: Representa uma interface para ações de cadastro de usuários.

**Usuário**

* Atributos:
  * id: int
  * nome: String
  * email: String
  * senha: String

* Métodos:
  * cadastrarUser()
  * loginUser()

* Relacionamento:
  * Associação com Cadastro.
  * Agregação com Jogador.

**Jogador (especialização de Usuário)**

* Atributos:
  * partidasJogadas: Int
  * partidasGanhas: Int
  * pontuacao: Int

* Métodos:
  * iniciarPartida()
  * Relacionamento:
  * Associação com Ranking.
  * Agregação com Partida.

**Administrador (especialização de Usuário)**

* Métodos:
  * gerenciarPergunta()
  * gerenciarUsuario()
  * Relacionamento:
  * Associação com Usuário.
  * Ranking

* Atributos:
  * Jogadores: List<Jogadores>

* Métodos:
  * mostraTop5()
  * Relacionamento:
  * Associação com Jogador.

**Partida**

* Atributos:
  * id: int
  * pergunta: List<Pergunta>
  * pontuacao: int
  * estado: String

* Métodos:
  * pararPartida()
  * solicitarAjuda()
  * respostaPergunta()
* Relacionamento:
  * Agregação com Pergunta e Jogador.
  * Dependência com Ajuda e Mensagem.

**Pergunta**

* Atributos:
  * categoria: String
  * enunciado: String
  * alternativa: String
  * respostaCorreta: String

* Métodos:
  * validarResposta()

* Relacionamento:
  * Agregação com Partida.

**Ajuda**

* Métodos:
  * excluirAlternativas()
  * Relacionamento:
  * Dependência com Partida.

**Mensagem**

* Métodos:
  * situacaoPartida()
  * Relacionamento:
  * Dependência com Partida.


## Artefato de Arquitetura
![show do milhao obi-Página-2 drawio (2)](https://github.com/user-attachments/assets/fddb7e5d-6715-4917-a3f5-5c3ae25064c0)

### Detalhamento da Arquitetura

**Front - end**

* Tecnologia Utilizada
  * **Next.js:** Framework baseado em React, conhecido por sua capacidade de renderização no lado do servidor (SSR) e performance otimizada.
  * **Material UI:** Biblioteca de componentes visuais estilizados seguindo as diretrizes do Material Design.

* Principais Funcionalidades
  * Exibir a interface do jogo, como as perguntas, alternativas, pontuação e ranking.
  * Comunicação com a camada de back-end por meio de solicitações HTTP.

**Back-end**

* Tecnologia Utilizada

  * **.NET Framework/Core:** Plataforma robusta para desenvolvimento de APIs RESTful e processamento de lógica de negócios.
* Principais Componentes

  * **Lógica de Negócios:** Regras como validação de respostas, cálculo da pontuação e gerenciamento de partidas e rankings.
  * **APIs:** Exposição de endpoints para as funcionalidades da aplicação, enviar perguntas e receber respostas, atualizar pontuações e rankings.
  * **Validação:** Garantir que os dados enviados pelo front-end estão no formato correto, prevenir entradas inválidas ou maliciosas.
  * **Autenticação:** Controlar o acesso dos usuários com segurança.

**Banco de Dados**

* Tecnologia Utilizada

  * **MySQL:** Banco de dados relacional eficiente para aplicações de médio e grande porte.

* Tabelas e Dados Armazenados

  * **usuarios:** Dados dos usuários cadastrados, como nome, email e senha.
  * **perguntas:** Enunciados das perguntas, categorias e alternativas.
  * **partidas: **Histórico das partidas jogadas, incluindo as respostas e resultados.
  * **premios:** Informações sobre recompensas para cada nível de pontuação.
  * **ranking:** Registro das pontuações dos jogadores, ordenadas para exibição.

* Interação com o Back-End
  * Responder às consultas feitas pelas APIs do back-end.
  * Atualizar tabelas conforme os jogadores interagem com a aplicação.
