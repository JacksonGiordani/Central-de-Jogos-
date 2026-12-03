# Central de Jogos: Corrida e Pong

Uma central com dois jogos para duas pessoas jogarem no mesmo teclado, feita em Portugol Studio. Um deles é uma corrida de desviar de carros, o outro é um Pong com tema de beisebol.

Este projeto foi desenvolvido no SENAI, no Curso Técnico em Desenvolvimento de Sistemas (2026), e apresentado no Mundo SENAI.

<img width="789" height="925" alt="Menu_Principal" src="https://github.com/user-attachments/assets/73639cca-3591-4ace-80f9-a389219df1a3" />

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

<img width="805" height="627" alt="Corrida_Menu" src="https://github.com/user-attachments/assets/58021e6e-2013-4ea7-9a8b-99e16681363a" />

<img width="802" height="626" alt="Corrida_2D" src="https://github.com/user-attachments/assets/745b80e9-42d4-4d7a-a035-2509d9230f2d" />

<img width="802" height="627" alt="Corrida_3D" src="https://github.com/user-attachments/assets/edb0f573-16c3-4f27-8a59-9a0e1fb00f8e" />

<img width="801" height="630" alt="Corrida_Skins" src="https://github.com/user-attachments/assets/606e3251-617a-4372-8f38-2031de7c0ee7" />

<img width="804" height="627" alt="Corrida_Melhorias" src="https://github.com/user-attachments/assets/f264eb3b-2b2c-45ec-96b4-8dbaa8080ecb" />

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

<img width="1919" height="1079" alt="Menu_Pong" src="https://github.com/user-attachments/assets/b5f61093-8482-4b53-8230-5f69569f8c0f" />

<img width="1919" height="1079" alt="Partida_Pong" src="https://github.com/user-attachments/assets/45f6b2c7-93aa-4c10-b267-956eb11b07ac" />


<img width="1919" height="1079" alt="Melhorias_Pong" src="https://github.com/user-attachments/assets/d136bb5a-a1a6-4cda-8d91-5e06772ca372" />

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

<img width="786" height="929" alt="Info_Menu" src="https://github.com/user-attachments/assets/0847ba01-5d00-4158-82d8-ddce13729873" />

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
