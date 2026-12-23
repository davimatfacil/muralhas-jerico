# Muralhas de Jericó

Pinball bíblico baseado em **Josué 6**, feito em HTML, CSS e JavaScript puro, num arquivo só. Funciona no celular (toque nas metades da tela) e no computador também (setas ou Z e M).

**Jogar:** abra o `index.html` no navegador ou use a página do GitHub Pages deste repositório.

## Como jogar
- Toque na metade esquerda ou direita da tela para mexer as alavancas.
- Segure o dedo (ou a barra de espaço) e solte para lançar a bolinha.
- Cada volta da bolinha ao redor da cidade conta um dia.
- No sétimo dia a muralha cai e começa a fase bônus: 25 segundos com pontos em dobro e a casa de Raabe, a do cordão vermelho (Josué 2:18 e 6:25).

## Como a física funciona
A simulação roda 360 passos por segundo (dt = 1/360 s).

- **Gravidade:** a cada passo, `vy = vy + g·dt`. Com g = 1050, a bolinha ganha 1050 ÷ 360 ≈ 2,9 de velocidade para baixo por passo.
- **Batida na parede:** a velocidade é separada numa parte contra a parede (vn) e outra ao longo dela. Só a parte contra a parede muda: `v' = v − (1+e)·vn·n`, onde n é o vetor normal e e é o coeficiente de restituição. Se a bolinha bate de frente a 600 com e = 0,5, ela volta a 300.
- **Alavanca:** a mesma fórmula, com a velocidade da bolinha medida em relação à alavanca. A alavanca gira a 24 rad/s, então um ponto a 50 do pino anda a 24 × 50 = 1.200.
- **A volta na cidade:** a cada passo o jogo calcula o ângulo da bolinha em relação ao centro da cidade, `θ = atan2(Δy, Δx)`, e soma as pequenas mudanças. Quando a soma chega a 360°, conta um dia.

## A história
Deus mandou o povo rodear Jericó uma vez por dia durante seis dias, com sete sacerdotes tocando trombetas. No sétimo dia deram sete voltas, o povo gritou e a muralha caiu (Josué 6). No jogo, cada volta vale um dia, para a partida não ficar longa demais.

> Hebreus 11:30 diz que foi pela fé que os muros de Jericó caíram, depois de rodeados por sete dias.
