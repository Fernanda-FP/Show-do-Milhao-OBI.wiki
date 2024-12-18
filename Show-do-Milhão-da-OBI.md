# 1. Apresentação do Projeto

Este documento apresenta o modelo de projeto de Aplicação Web - Show do Milhão da OBI para apresentação na disciplina de **Projeto Integrador II. **

**Objetivos:** Esse projeto será uma aplicação web interativa baseada no famoso game show brasileiro Show do Milhão, com foco no conteúdo educacional da Olimpíada Brasileira de Informática (OBI). O objetivo é criar uma experiência de aprendizado divertida, onde os usuários podem responder a questões da OBI dentro do formato de um jogo de perguntas e respostas com a atmosfera do programa original.

# 2. Tecnologias Utilizadas
* 2.1 **Front-End:** Next.js (15.0.3)
* 2.2 **Back-End:** .NET(8.0)
* 2.3 **Banco de Dados:** MySQL
* 2.4 **Gerenciamento de Dependências:** npm (Node Package Manager)

# 3. Principais Funcionalidades
* 3.1 **Cadastro e Login de Usuário:** Antes de iniciar o jogo, o usuário deve realizar um cadastro no sistema, onde serão coletados nome, e-mail e senha. Após o cadastro, será necessário fazer login.
* 3.2 **Página de Usuário:** Após o login, o usuário é direcionado para uma página que contém informações sobre as partidas jogadas, quantidade de questões respondidas, erros cometidos, acertos, quantidade de ajudas utilizadas e paradas realizadas.
* 3.3 **Ranking:** Na página de Ranking, é exibido um ranking com os cinco jogadores que possuem maior pontuação.
* 2.4 **Tela do Jogo:** Nesta página, é exibida a pergunta da partida junto com quatro alternativas para escolha do usuário. A barra lateral de progresso é exibida junto com os botões de "parada" (que permite ao jogador encerrar a partida atual) e "ajuda" (que elimina duas alternativas incorretas).
* 3.5 **Estatísticas de Questões:** Nessa tela, são exibidas as questões e suas categorias que obtiveram maior número de acertos e erros

