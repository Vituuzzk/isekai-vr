# MAHORAGA / MAHORAGA DESPERTO — A Sombra que se Adapta

- id no código: `mahoraga` · pasta: `assets/personagens/mahoraga/` · mana: 300

## Nomes (golpes e poderes)
- leve: LÂMINA / LÂMINA DESPERTA
- pesado: LANÇAR
- especial: EXPANSÃO DE DOMÍNIO / EXPANSÃO DESPERTA (↓↓+CHUTE)
- assinatura: GIRAR A RODA (↓+SOCO)
- berserk: FORMA DESPERTA aos 50% + ??? (reservado, não revelado)
- sentenca: A RODA DECIDE / JUÍZO DA FORMA DESPERTA
- comando: qcfL=ONDA DA RODA, qcfH=ONDA DA RODA MAIOR, dp=LÂMINA ASCENDENTE, qcb=RECUO DA SOMBRA, charge=INVESTIDA DA RODA, airDive=QUEDA DA RODA

## Poses / animações
- folha: portrait (1 frames), idle (4 frames), vista (4 frames), andar (5 frames), correr (5 frames), pular (5 frames), leve (4 frames), pesado (2 frames), defesa (3 frames), esquiva (3 frames), hit (3 frames), morte (4 frames), especial (5 frames), efeito (5 frames)
- folha_desperta: transform (5 frames), portrait (1 frames), idle (4 frames), andar (4 frames), pular (3 frames), leve (3 frames), pesado (3 frames), especial (4 frames), defesa (3 frames), esquiva (3 frames), hit (3 frames), morte (2 frames), efeito (5 frames)

## Voz
- atual: sintetizada no código — f0=57Hz, formantes 420/760, rough=0.75, vol=1.15 · growl
- humores: atk, hurt, block, ko, win, berserk
- pacote gravado (pendente): `voz/entrada.mp3`, `voz/berserk.mp3`, `voz/vitoria.mp3`, `voz/dano.mp3`

## Arquivos (caminhos novos — o jogo usa estes)
- `assets/personagens/mahoraga/cutscenes/.gitkeep` — 0 bytes
- `assets/personagens/mahoraga/poses/andar.webp` — 4634 bytes
- `assets/personagens/mahoraga/poses/arte.webp` — 169778 bytes  ← antes: `assets/img-03-99edc88bbfa5.webp`
- `assets/personagens/mahoraga/poses/correr.webp` — 4710 bytes
- `assets/personagens/mahoraga/poses/dano.webp` — 5004 bytes
- `assets/personagens/mahoraga/poses/defesa.webp` — 5056 bytes
- `assets/personagens/mahoraga/poses/desperto-andar.webp` — 2856 bytes
- `assets/personagens/mahoraga/poses/desperto-dano.webp` — 3694 bytes
- `assets/personagens/mahoraga/poses/desperto-defesa.webp` — 3482 bytes
- `assets/personagens/mahoraga/poses/desperto-efeito.webp` — 6916 bytes
- `assets/personagens/mahoraga/poses/desperto-especial.webp` — 6152 bytes
- `assets/personagens/mahoraga/poses/desperto-esquiva.webp` — 4182 bytes
- `assets/personagens/mahoraga/poses/desperto-idle.webp` — 5052 bytes
- `assets/personagens/mahoraga/poses/desperto-leve.webp` — 3418 bytes
- `assets/personagens/mahoraga/poses/desperto-morte.webp` — 1232 bytes
- `assets/personagens/mahoraga/poses/desperto-pesado.webp` — 3858 bytes
- `assets/personagens/mahoraga/poses/desperto-pular.webp` — 2864 bytes
- `assets/personagens/mahoraga/poses/desperto-retrato-folha.webp` — 19426 bytes
- `assets/personagens/mahoraga/poses/desperto-transformacao.webp` — 8196 bytes
- `assets/personagens/mahoraga/poses/efeito.webp` — 5254 bytes
- `assets/personagens/mahoraga/poses/especial.webp` — 6974 bytes
- `assets/personagens/mahoraga/poses/esquiva.webp` — 4054 bytes
- `assets/personagens/mahoraga/poses/idle.webp` — 8568 bytes
- `assets/personagens/mahoraga/poses/leve.webp` — 6258 bytes
- `assets/personagens/mahoraga/poses/morte.webp` — 4542 bytes
- `assets/personagens/mahoraga/poses/pesado.webp` — 6818 bytes
- `assets/personagens/mahoraga/poses/poses.json` — 8953 bytes
- `assets/personagens/mahoraga/poses/pular.webp` — 4880 bytes
- `assets/personagens/mahoraga/poses/retrato-desperto.webp` — 20056 bytes  ← antes: `assets/img-18-11854a7bbb8f.webp`
- `assets/personagens/mahoraga/poses/retrato-folha.webp` — 20618 bytes
- `assets/personagens/mahoraga/poses/retrato.webp` — 21838 bytes  ← antes: `assets/img-17-1862e78afc1b.webp`
- `assets/personagens/mahoraga/poses/vista.webp` — 7716 bytes
- `assets/personagens/mahoraga/sprites/folha-copia-antiga.webp` — 315750 bytes  ← antes: `assets/img-15-d0e5d2825a5f.webp`
- `assets/personagens/mahoraga/sprites/folha-desperta-copia-antiga.webp` — 235774 bytes  ← antes: `assets/img-16-b9630fcfb088.webp`
- `assets/personagens/mahoraga/sprites/folha-desperta.webp` — 226262 bytes  ← antes: `assets/asset-fca5572880b8.webp`
- `assets/personagens/mahoraga/sprites/folha.webp` — 298260 bytes  ← antes: `assets/asset-e5003802f7ac.webp`
- `assets/personagens/mahoraga/voz/voz.json` — 555 bytes

## Como trocar/melhorar
- Pose: `poses/<pose>.webp` (idle, andar, leve…) é o 1º frame da folha, pra referência.
- Animação do jogo: folha em `sprites/folha.webp` (trocar mantendo o layout de frames).
- Voz: parâmetros em `voz/voz.json`; voz gravada entra como `voz/entrada.mp3`, `voz/berserk.mp3`, `voz/vitoria.mp3`, `voz/dano.mp3`.
- Cutscene: vídeo em `cutscenes/`.

## Notas
Duas formas na mesma pasta: inicial e desperta (mahoraga2). Nome do Berserk final ainda não revelado — não inventar.
