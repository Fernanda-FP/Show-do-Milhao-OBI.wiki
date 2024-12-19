# Diagrama de Classes e Artefato de Arquitetura

Para a criação do diagrama de classes e artefato de arquitetura, foi utilizado a aplicação [draw.io](https://app.diagrams.net/#).

## Diagrama de Classes 
![show do milhao obi-Page-1 drawio (6)](https://github.com/user-attachments/assets/46e56bca-a253-4309-9a00-009e2cd46051)

### Descrição das Classes:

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

