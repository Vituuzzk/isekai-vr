# REI VICTOR — O Escudo do Mundo

- id no código: `rei` · pasta: `assets/personagens/rei-victor/` · mana: 300

## Nomes (golpes e poderes)
- leve: CORTE REAL
- pesado: LANÇAR
- especial: CORTE DIVINO (↙+SOCO) / ESPADA DO REINO no domínio
- assinatura: MARCA DO REINO (↓+SOCO, cura 6%) / FEIXES DO REINO no domínio
- dominio_extra: CHUVA DE ESPADAS (↓↓+SOCO no domínio, 30 de mana)
- berserk: REINO QUE NÃO CAI (SOCO+CHUTE)
- supremo_berserk: SENTENÇA DO REINO (DEFESA+SOCO+CHUTE no Berserk, 100 de mana, 1× por round — chuva de espadas maior + feixes de luz + espada gigante do céu; telegrafado, defender/escapar)
- sentenca: DECRETO DO REINO QUE NÃO CAI — “Você vai perder... Agora.”
- comando: qcfL=LUA CRESCENTE, qcfH=LUA CRESCENTE MAIOR, dp=CORTE ASCENDENTE, qcb=CORTE DIVINO, charge=AVANÇO REAL, airDive=MERGULHO REAL

## Poses / animações
- folha: portrait (1 frames), parado (8 frames), andar (4 frames), correr (4 frames), pular (4 frames), dash (4 frames), leve (6 frames), pesado (5 frames), defesa (4 frames), hit (4 frames), morte (5 frames), especial (5 frames), efeito (4 frames)

## Voz
- atual: sintetizada no código — f0=92Hz, formantes 650/1080, rough=0.18, vol=1
- humores: atk, hurt, block, ko, win, berserk
- pacote gravado (pendente): `voz/entrada.mp3`, `voz/berserk.mp3`, `voz/vitoria.mp3`, `voz/dano.mp3`

## Arquivos (caminhos novos — o jogo usa estes)
- `assets/personagens/rei-victor/arena/arena.webp` — 57880 bytes  ← antes: `assets/arena-rei.webp`
- `assets/personagens/rei-victor/arena/dominio.webp` — 79834 bytes  ← antes: `assets/dominio-rei.webp`
- `assets/personagens/rei-victor/arena/efeitos-dominio.png` — 1979721 bytes  ← antes: `assets/efeitos-dominio-rei.png`
- `assets/personagens/rei-victor/arena/efeitos-dominio.webp` — 185496 bytes  ← antes: `assets/efeitos-dominio-rei.webp`
- `assets/personagens/rei-victor/cutscenes/berserk.mp4` — 762288 bytes  ← antes: `assets/rei-berserk.mp4`
- `assets/personagens/rei-victor/cutscenes/dominio-loop.mp4` — 908715 bytes  ← antes: `assets/dominio-rei-loop.mp4`
- `assets/personagens/rei-victor/folha-berserk-original.png` — 461562 bytes
- `assets/personagens/rei-victor/poses/andar.webp` — 8752 bytes
- `assets/personagens/rei-victor/poses/arte.webp` — 171738 bytes  ← antes: `assets/img-02-723a004df58a.webp`
- `assets/personagens/rei-victor/poses/batalha.webp` — 125024 bytes  ← antes: `assets/img-12-e73c0485a01d.webp`
- `assets/personagens/rei-victor/poses/correr.webp` — 6278 bytes
- `assets/personagens/rei-victor/poses/dano.webp` — 7170 bytes
- `assets/personagens/rei-victor/poses/dash.webp` — 5748 bytes
- `assets/personagens/rei-victor/poses/defesa.webp` — 7838 bytes
- `assets/personagens/rei-victor/poses/efeito.webp` — 6672 bytes
- `assets/personagens/rei-victor/poses/especial.webp` — 9366 bytes
- `assets/personagens/rei-victor/poses/idle.webp` — 10752 bytes
- `assets/personagens/rei-victor/poses/leve.webp` — 9068 bytes
- `assets/personagens/rei-victor/poses/morte.webp` — 8004 bytes
- `assets/personagens/rei-victor/poses/pesado.webp` — 7652 bytes
- `assets/personagens/rei-victor/poses/poses.json` — 4316 bytes
- `assets/personagens/rei-victor/poses/pular.webp` — 5922 bytes
- `assets/personagens/rei-victor/poses/retrato-folha.webp` — 43444 bytes
- `assets/personagens/rei-victor/poses/retrato.webp` — 106428 bytes  ← antes: `assets/img-14-3322e3a1f54d.webp`
- `assets/personagens/rei-victor/sprites/berserk-vermelha-fora-de-uso.webp` — 388620 bytes  ← antes: `assets/rei-berserk-sheet.webp`
- `assets/personagens/rei-victor/sprites/berserk-vermelha-original.png` — 461562 bytes  ← antes: `assets/personagens/rei-victor/folha-berserk-original.png`
- `assets/personagens/rei-victor/sprites/folha-copia-antiga.webp` — 1162406 bytes  ← antes: `assets/img-13-f89be083ee78.webp`
- `assets/personagens/rei-victor/sprites/folha.webp` — 1162402 bytes  ← antes: `assets/asset-276b795144ec.webp`
- `assets/personagens/rei-victor/sprites/idle-54-frames-removido.webp` — 400422 bytes  ← antes: `assets/asset-07644d2104a3.webp`
- `assets/personagens/rei-victor/sprites/rajada-corte-divino.mp4` — 471104 bytes  ← antes: `assets/rajada-rei.mp4`
- `assets/personagens/rei-victor/voz/voz.json` — 516 bytes

## Como trocar/melhorar
- Pose: `poses/<pose>.webp` (idle, andar, leve…) é o 1º frame da folha, pra referência.
- Animação do jogo: folha em `sprites/folha.webp` (trocar mantendo o layout de frames).
- Voz: parâmetros em `voz/voz.json`; voz gravada entra como `voz/entrada.mp3`, `voz/berserk.mp3`, `voz/vitoria.mp3`, `voz/dano.mp3`.
- Cutscene: vídeo em `cutscenes/`.

## Notas
Folha vermelha Berserk (rei-berserk-sheet.webp) fora de uso desde 18/12/2026 — arquivo mantido, jogo usa folha normal + aura. arena/dominio/efeitos embutidos no index.html; cópias locais de referência.
