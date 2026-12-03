# Central de Jogos: Corrida e Pong

Uma central com dois jogos para duas pessoas jogarem no mesmo teclado, feita em Portugol Studio. Um deles é uma corrida de desviar de carros, o outro é um Pong com tema de beisebol.

Este projeto foi desenvolvido no SENAI, no Curso Técnico em Desenvolvimento de Sistemas (2026), e apresentado no Mundo SENAI.

<!-- IMAGEM: menu principal (docs/imagens/01-menu-principal.png) -->

## Como surgiu

Partimos de dois jogos clássicos: o Pong e aquelas corridas 2D em que o objetivo é desviar dos outros carros. Usamos inteligência artificial como apoio para montar a base, mas a maior parte do trabalho foi ajustar, testar e acrescentar coisas por conta própria: sistema de moedas, skins, melhorias, habilidades, clima, modo 3D, telas de menu, sons e visual.

A ideia era que cada jogo tivesse um motivo para ser jogado de novo, e por isso os dois têm algum tipo de progressão. Na corrida, você junta estrelas para comprar skins e melhorias. No Pong, você junta Strikecoins para comprar habilidades.

## Autores

- Jackson C. Giordani
- Lucas E. V. Bôas

## Corrida

Os dois jogadores correm ao mesmo tempo, com a tela dividida ao meio. Vence quem chegar mais longe. No caminho dá para desviar dos veículos, pegar estrelas e pegar galões de combustível, porque se o tanque secar a corrida acaba.

O que tem no jogo:

- Vidas, combustível, estrelas e velocímetro de cada jogador na tela
- Galões espalhados pela pista e um alarme sonoro quando o combustível está acabando
- Loja de skins com 24 carros para desbloquear
- Melhorias: vida extra, tanque maior, velocidade máxima e estrelas em dobro
- Modo Corrida 3D, com curvas, checkpoints, ciclo de dia e noite e chuva
- Recorde de distância e tela de fim de jogo

<!-- IMAGEM: menu da Corrida (docs/imagens/03-corrida-menu.png) -->

<!-- IMAGEM: corrida 2D em tela dividida (docs/imagens/04-corrida-2d.png) -->

<!-- IMAGEM: modo Corrida 3D (docs/imagens/05-corrida-3d.png) -->

<!-- IMAGEM: loja de skins (docs/imagens/06-corrida-skins.png) -->

<!-- IMAGEM: tela de melhorias (docs/imagens/07-corrida-melhorias.png) -->

### Controles da Corrida

| Ação | Jogador 1 | Jogador 2 |
|------|-----------|-----------|
| Acelerar | W | Seta para cima |
| Frear | S | Seta para baixo |
| Mover para os lados | A e D | Setas esquerda e direita |
| Confirmar nos menus | Enter | Enter |
| Sair | Esc | Esc |

Nas telas de skins e melhorias, as teclas de cada jogador aparecem na própria tela.

## Pong

É o Pong de sempre, só que com rebatedores de beisebol e algumas regras a mais. Quanto mais você rebate, mais Strikecoins ganha. Com elas dá para comprar habilidades no menu de Upgrades e usar durante a partida.

O que tem no jogo:

- Rebatedores animados, com início, meio e fim da rebatida
- Força da rebatida controlada por quanto tempo você segura o botão
- Menu de Upgrades com quatro habilidades
- Pausa, reinício rápido e músicas de lobby e de jogo

### Habilidades

| Habilidade | Custo | O que faz |
|------------|-------|-----------|
| Rebatida Aleatória | 3 Strikecoins | As rebatidas deixam de seguir um padrão |
| Aumento de Velocidade | 5 Strikecoins | Seu personagem se move mais rápido |
| Confusão | 8 Strikecoins | Inverte o controle do oponente |
| Congelamento | 5 Strikecoins | Diminui a velocidade do jogo para o oponente |

<!-- IMAGEM: menu do Pong (docs/imagens/08-pong-menu.png) -->

<!-- IMAGEM: partida de Pong (docs/imagens/09-pong-partida.png) -->

<!-- IMAGEM: tela de habilidades e upgrades (docs/imagens/10-pong-habilidades.png) -->

### Controles do Pong

| Ação | Jogador 1 | Jogador 2 |
|------|-----------|-----------|
| Mover | W e S | Setas para cima e para baixo |
| Rebater (segure para dar mais força) | Espaço | Enter |
| Usar habilidade | E | 0 |
| Comprar no menu de Upgrades | D | Seta para a direita |
| Pausar | P | P |
| Reiniciar | R | R |

## Como rodar

1. Instale o Portugol Studio.
2. Baixe ou clone este repositório.
3. Abra o arquivo `Menu.por` no Portugol Studio.
4. Confira se as pastas `Menu`, `corrida` e `pong` estão na mesma pasta do `Menu.por`. O código carrega imagens, sons e a fonte por caminho relativo, então sem elas o jogo não abre direito.
5. Execute o programa e escolha Corrida ou Pong no menu.

Dentro de qualquer jogo, a tecla Esc volta para o menu.

<!-- IMAGEM: caixa de informações do menu (docs/imagens/02-menu-info.png) -->

## Estrutura do projeto

```text
central-de-jogos/
├── Menu.por
├── Menu/
├── corrida/
│   ├── imagens/
│   └── sons/
├── pong/
│   ├── Fundos_e_Bola/
│   ├── Habilidades/
│   ├── Rebatedores/
│   ├── Sons/
│   └── PressStart2P.ttf
├── docs/
│   └── imagens/
└── README.md
```

## Observações

- O código está todo em um único arquivo, o `Menu.por`, que contém o menu principal e os dois jogos.
- Este é um projeto escolar, feito sem fins lucrativos. As imagens e os sons usados no jogo foram pegos da internet.
