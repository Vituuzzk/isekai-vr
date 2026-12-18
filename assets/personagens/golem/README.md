# GOLEM — O Guardião de Magma

- id no código: `golem` · pasta: `assets/personagens/golem/` · mana: 120

## Nomes (golpes e poderes)
- leve: PUNHO DE PEDRA
- pesado: PUNHO SÍSMICO
- especial: CORAÇÃO DE MAGMA (↙+CHUTE)
- assinatura: PELE DE MAGMA (↓+SOCO)
- berserk: MASMORRA VIVA (SOCO+CHUTE)
- sentenca: A MASMORRA DESABA
- comando: qcfL=ESFERA DE MAGMA, qcfH=ESFERA DE MAGMA MAIOR, dp=PUNHO ASCENDENTE, qcb=PASSO SÍSMICO, charge=MONTANHA EM MOVIMENTO, airDive=QUEDA DA MASMORRA

## Poses / animações
- padrao_sem_folha: idle, andar, correr, pular, dash, leve, pesado, defesa, dano, morte, vitoria, especial, berserk, entrada (sem folha própria ainda)

## Voz
- atual: sintetizada no código — f0=46Hz, formantes 300/520, rough=0.55, vol=1.1 · growl
- humores: atk, hurt, block, ko, win, berserk
- pacote gravado (pendente): `voz/entrada.mp3`, `voz/berserk.mp3`, `voz/vitoria.mp3`, `voz/dano.mp3`

## Arquivos (caminhos novos — o jogo usa estes)
- `assets/personagens/golem/cutscenes/.gitkeep` — 0 bytes
- `assets/personagens/golem/poses/batalha.webp` — 134226 bytes  ← antes: `assets/img-10-5395251ecc34.webp`
- `assets/personagens/golem/poses/poses.json` — 515 bytes
- `assets/personagens/golem/poses/retrato.webp` — 104680 bytes  ← antes: `assets/img-09-f7ad3b15ad0f.webp`
- `assets/personagens/golem/sprites/.gitkeep` — 0 bytes
- `assets/personagens/golem/voz/voz.json` — 531 bytes

## Como trocar/melhorar
- Pose: `poses/<pose>.webp` (idle, andar, leve…) é o 1º frame da folha, pra referência.
- Animação do jogo: folha em `sprites/folha.webp` (trocar mantendo o layout de frames).
- Voz: parâmetros em `voz/voz.json`; voz gravada entra como `voz/entrada.mp3`, `voz/berserk.mp3`, `voz/vitoria.mp3`, `voz/dano.mp3`.
- Cutscene: vídeo em `cutscenes/`.

## Notas
Sem folha própria ainda: luta com o retrato animado por código. Folha futura entra em sprites/ seguindo as poses padrão.
