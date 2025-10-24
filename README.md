# Batalha Naval em C / Battleship in C

Jogo de **Batalha Naval** desenvolvido em **C**, rodando no console/terminal.  
Battleship game developed in **C**, running in the console/terminal.

---

## Sobre / About

**PT-BR:**  
Este projeto implementa o clássico jogo *Batalha Naval*, com sistema de ataque por coordenadas, tabuleiro visível e oculto, e diferentes níveis de dificuldade.

**EN:**  
This project implements the classic *Battleship* game, featuring coordinate-based attacks, visible/hidden boards, and different difficulty levels.

---

## Como jogar / How to play

**PT-BR:**
1. Escolha a dificuldade
2. Observe o tabuleiro visível
3. Digite a coordenada do ataque (ex: `A, 5`)
4. Acerte os navios do inimigo antes que ele acerte os seus

**EN:**
1. Choose the difficulty
2. Check the visible board
3. Enter the attack coordinate (e.g., `A, 5`)
4. Hit all enemy ships before they destroy yours

---

## Compilação / Compilation (Dev-C++)

**PT-BR:**  
Abra o projeto no **Dev-C++**, clique em **Compile & Run (F11)** e o jogo iniciará no console.

**EN:**  
Open the project in **Dev-C++**, click **Compile & Run (F11)** and the game will start in the console.

---

## Funções do jogo / Game features

| Função (PT-BR) | Function (EN) |
|---------------|---------------|
| Tabuleiro no console | Board in console view |
| Ataque por coordenadas | Coordinate-based attacks |
| Dificuldades | Difficulty levels |
| Feedback de acerto/erro | Hit/Miss feedback |
| Turnos entre jogadores | Player turns |

---

## Exemplo do tabuleiro / Board example
|   |  A  |  B  |  C  |  D  |  E  |  F  |  G  |  H  |  I  |  J  |
|---|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
| 0 | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| 1 | [ ] | [X] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [0] | [ ] |
| 2 | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| 3 | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| 4 | [ ] | [ ] | [ ] | [ ] | [ ] | [X] | [ ] | [ ] | [ ] | [ ] |
| 5 | [ ] | [ ] | [0] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| 6 | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| 7 | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| 8 | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| 9 | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |




Legenda / Legend:
- `[X]` = Acertou / Hit
- `[O]` = Errou / Miss
- `[]` = Água / Water

---

## Autor / Author

**Matheus Pupia**

---

## Licença / License

Este projeto utiliza a licença **MIT**.  
This project is released under the **MIT License**.
