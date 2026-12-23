# Muralhas de Jericó

Pinball bíblico baseado em **Josué 6**, feito em HTML, CSS e JavaScript puro, num arquivo só. Funciona no celular (toque nas metades da tela) e no computador também (setas ou Z e M).

**Jogar:** abra o `index.html` no navegador ou use a página do GitHub Pages deste repositório.

## Como jogar
- Toque na metade esquerda ou direita da tela para mexer as alavancas.
- Segure o dedo (ou a barra de espaço) e solte para lançar a bolinha.
- O anel de passos em volta da cidade mostra quanto falta para completar uma volta.

O jogo tem três fases, na ordem de Josué 6:
1. **Seis dias:** cada volta completa ao redor da cidade conta um dia (Js 6:3).
2. **Sétimo dia:** a bolinha fica mais rápida e é preciso dar 7 voltas. Você ganha uma bola extra, e se a bolinha cair só se perde a volta que estava pela metade (Js 6:4, 15).
3. **Resgate de Raabe:** a muralha cai e há 30 segundos para acertar 3 vezes a casa do cordão vermelho, que se move. Cada acerto salva uma parte da família: o pai, a mãe e os irmãos (Js 6:22-25). Se o tempo acabar, você perde uma bola e o relógio recomeça.

Depois do resgate o jogo termina com a tela de vitória. Jericó não é reconstruída, porque Josué amaldiçoou quem fizesse isso (Js 6:26).

## Como a física funciona
A simulação roda 360 passos por segundo (dt = 1/360 s).

- **Gravidade:** a cada passo, `vy = vy + g·dt`. Com g = 1050, a bolinha ganha 1050 ÷ 360 ≈ 2,9 de velocidade para baixo por passo.
- **Batida na parede:** a velocidade é separada numa parte contra a parede (vn) e outra ao longo dela. Só a parte contra a parede muda: `v' = v − (1+e)·vn·n`, onde n é o vetor normal e e é o coeficiente de restituição. Se a bolinha bate de frente a 600 com e = 0,5, ela volta a 300.
- **Alavanca:** a mesma fórmula, com a velocidade da bolinha medida em relação à alavanca. A alavanca gira a 24 rad/s, então um ponto a 50 do pino anda a 24 × 50 = 1.200.
- **A volta na cidade:** a cada passo o jogo calcula o ângulo da bolinha em relação ao centro da cidade, `θ = atan2(Δy, Δx)`, e soma as pequenas mudanças. Quando a soma chega a 360°, conta uma volta.
- **Fase 2 mais difícil:** a gravidade sobe de 1050 para 1250, ou seja, cerca de 19% a mais, então a bolinha cai mais rápido.
- **Casa de Raabe em movimento:** a posição segue um seno, `x = xc + 45·sen(1,2·t)`. A casa vai 45 para cada lado e leva 2π ÷ 1,2 ≈ 5,2 segundos para ir e voltar.

## A história
Deus mandou o povo rodear Jericó uma vez por dia durante seis dias, com sete sacerdotes tocando trombetas. No sétimo dia deram sete voltas, o povo gritou e a muralha caiu. Raabe, que tinha escondido os espias, foi salva com toda a família (Josué 2 e 6).

> Hebreus 11:30 diz que foi pela fé que os muros de Jericó caíram, depois de rodeados por sete dias.
