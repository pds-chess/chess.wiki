## Coordinates
 * ### Requisitos:
   1. Coordenadas do tabuleiro (<número><número>);
 * ### Colaborações: -
***
## Color
 * ### Requisitos:
   1. Cor da peça (“White”, “Black”);
 * ### Colaborações: -
***
## Piece
 * ### Requisitos:
   1. Criar uma peça e posicioná-la corretamente no tabuleiro
   2. Descrever a movimentação da peça criada
   3. Validar o movimento desejado pelo jogador;
 * ### Colaborações:
  1. Coordinates
  2. Color;
***
## Player
 * ### Requisitos:
  1. Nome
  2. Lista de peças jogáveis
  3. Cor das peças
  4. Lista de peças capturadas;
 * ### Colaborações:
  1. Piece;
***
## Move
 * ### Requisitos:
  1. Mover uma peça existente para a coordenada desejada
  2. Salvar o movimento realizado no arquivo da partida;
 * ### Colaborações:
  1. Color
  2. Coordinates;
***
## History
 * ### Requisitos:
  1. Salva o estado do jogo, o identificando por um número (ID), em um arquivo
  2. Lista os movimentos que ocorreram no jogo salvo
  3. Lista os jogos que foram salvos;
 * ### Colaborações:
  1. Move
  2. Color
  3. Coordinates;
***
## Rook
 * ### Requisitos:
  1. Criar a peça “Torre” e posicioná-la corretamente no tabuleiro
  2. Como uma torre, validar o movimento desejado pelo jogador
  3. Saber se a torre foi movida;
 * ### Colaborações:
  1. Piece;
***
## Knight
 * ### Requisitos:
  1. Criar a peça “Cavalo” e posicioná-la corretamente no tabuleiro
  2. Como um cavalo, validar o movimento desejado pelo jogador;
 * ### Colaborações:
  1. Piece;
***
## Pawn
 * ### Requisitos:
  1. Criar a peça “Peão” e posicioná-la corretamente no tabuleiro
  2. Como um peão, validar o movimento desejado pelo jogador
  3. Validar e realizar o “En passant” de acordo com as regras tradicionais do xadrez;
 * ### Colaborações:
  1. Piece;
***
## Bishop
 * ### Requisitos:
  1. Criar a peça “Bispo” e posicioná-la corretamente no tabuleiro
  2. Como um bispo, validar o movimento desejado pelo jogador;
 * ### Colaborações:
  1. Piece;
***
## Queen
 * ### Requisitos:
  1. Criar a peça “Rainha” e posicioná-la corretamente no tabuleiro
  2. Como uma rainha, validar o movimento desejado pelo jogador;
 * ### Colaborações:
  1. Piece;
***
## King
 * ### Requisitos:
  1. Criar a peça “Rei” e posicioná-la corretamente no tabuleiro
  2. Como um rei, validar o movimento desejado pelo jogador
  3. Conferir se o rei está em cheque
  4. Validar e realizar o movimento “roque” (castle);
 * ### Colaborações:
  1. Piece
  2. Rook;
***
## Match
 * ### Requisitos:
  1. Iniciar uma partida
  2. Determinar qual jogador usará as peças brancas e qual usará as pretas
  3. Dizer quando o jogo terminou e mostrar quem ganhou ou se empatou
  4. Receber o movimento de uma peça e mostrar o tabuleiro atualizado;
 * ### Colaborações:
  1. Board
  2. History
  3. Player
  4. GameState;
***
## Board
 * ### Requisitos:
  1. Criar um tabuleiro jogável (matriz de ponteiros do tipo “Piece”)
  2. Atualizar o tabuleiro a cada jogada recebida
  3. Dizer qual peça está em determinada posição;
 * ### Colaborações:
  1. Piece
  2. Coordinates;
***
## Console
 * ### Requisitos:
  1. Iniciar o programa em uma interface no terminal (Menus);
 * ### Colaborações: -
***
## GameState
 * ### Requisitos:
  1. Dizer qual estado o jogo se encontra
 * ### Colaborações: -