# A SOMBRA — Um passado que ninguém conhece

- id no código: `sombra` · pasta: `assets/personagens/sombra/` · mana: 125

## Nomes (golpes e poderes)
- leve: ADAGAS
- pesado: LANÇAR
- especial: DANÇA DAS ADAGAS (↙+CHUTE)
- assinatura: SUMIÇO VELADO (↓+SOCO)
- berserk: DOMÍNIO SEM LUZ (SOCO+CHUTE)
- sentenca: NOITE SEM VOLTA
- comando: qcfL=LÂMINA DE ENERGIA, qcfH=LÂMINA DE ENERGIA MAIOR, dp=ADAGA ASCENDENTE, qcb=PASSO SEM LUZ, charge=INVESTIDA VELADA, airDive=QUEDA SILENCIOSA

## Poses / animações
- padrao_sem_folha: idle, andar, correr, pular, dash, leve, pesado, defesa, dano, morte, vitoria, especial, berserk, entrada (sem folha própria ainda)

## Voz
- atual: sintetizada no código — f0=104Hz, formantes 560/940, rough=0.1, vol=0.8 · breathy
- humores: atk, hurt, block, ko, win, berserk
- pacote gravado (pendente): `voz/entrada.mp3`, `voz/berserk.mp3`, `voz/vitoria.mp3`, `voz/dano.mp3`

## Arquivos (caminhos novos — o jogo usa estes)
- `assets/personagens/sombra/cutscenes/.gitkeep` — 0 bytes
- `assets/personagens/sombra/poses/poses.json` — 518 bytes
- `assets/personagens/sombra/poses/retrato.webp` — 67582 bytes  ← antes: `assets/img-06-d7e10d652a12.webp`
- `assets/personagens/sombra/sprites/.gitkeep` — 0 bytes
- `assets/personagens/sombra/voz/voz.json` — 536 bytes

## Como trocar/melhorar
- Pose: `poses/<pose>.webp` (idle, andar, leve…) é o 1º frame da folha, pra referência.
- Animação do jogo: folha em `sprites/folha.webp` (trocar mantendo o layout de frames).
- Voz: parâmetros em `voz/voz.json`; voz gravada entra como `voz/entrada.mp3`, `voz/berserk.mp3`, `voz/vitoria.mp3`, `voz/dano.mp3`.
- Cutscene: vídeo em `cutscenes/`.

## Notas
Sem folha própria ainda: luta com o retrato animado por código. Folha futura entra em sprites/ seguindo as poses padrão.
