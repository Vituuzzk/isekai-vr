# GOBLIN — Pequeno, barulhento e covarde

- id no código: `goblin` · pasta: `assets/personagens/goblin/` · mana: 85

## Nomes (golpes e poderes)
- leve: CLAVA
- pesado: CLAVADA
- especial: BOMBA DE COVARDIA (↙+CHUTE)
- assinatura: BOMBINHA DE FUGA (↓+SOCO)
- berserk: FÚRIA DO BANDO (SOCO+CHUTE)
- sentenca: A BOMBA QUE ELE GUARDOU
- comando: qcfL=BOMBINHA, qcfH=BOMBINHA MAIOR, dp=CLAVADA ASCENDENTE, qcb=FUGA ARMADA, charge=CABEÇADA COVARDE, airDive=BOMBA HUMANA

## Poses / animações
- padrao_sem_folha: idle, andar, correr, pular, dash, leve, pesado, defesa, dano, morte, vitoria, especial, berserk, entrada (sem folha própria ainda)

## Voz
- atual: sintetizada no código — f0=252Hz, formantes 920/1620, rough=0.35, vol=0.85
- humores: atk, hurt, block, ko, win, berserk
- pacote gravado (pendente): `voz/entrada.mp3`, `voz/berserk.mp3`, `voz/vitoria.mp3`, `voz/dano.mp3`

## Arquivos (caminhos novos — o jogo usa estes)
- `assets/personagens/goblin/cutscenes/.gitkeep` — 0 bytes
- `assets/personagens/goblin/poses/poses.json` — 516 bytes
- `assets/personagens/goblin/poses/retrato.webp` — 67146 bytes  ← antes: `assets/img-07-dd12cb9b5620.webp`
- `assets/personagens/goblin/sprites/.gitkeep` — 0 bytes
- `assets/personagens/goblin/voz/voz.json` — 516 bytes

## Como trocar/melhorar
- Pose: `poses/<pose>.webp` (idle, andar, leve…) é o 1º frame da folha, pra referência.
- Animação do jogo: folha em `sprites/folha.webp` (trocar mantendo o layout de frames).
- Voz: parâmetros em `voz/voz.json`; voz gravada entra como `voz/entrada.mp3`, `voz/berserk.mp3`, `voz/vitoria.mp3`, `voz/dano.mp3`.
- Cutscene: vídeo em `cutscenes/`.

## Notas
Sem folha própria ainda: luta com o retrato animado por código. Folha futura entra em sprites/ seguindo as poses padrão.
