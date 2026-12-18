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
- folha_desperta: transform (5 frames), portrait (1 frames), idle (4 frames), andar (4 frames), pular (3 frames), leve (3 frames), pesado (3 frames), especial (4 frames), defesa (3 frames), esquiva (3 frames), hit (3 frames), morte (2 frames, fallback), efeito (5 frames)
- folha_morte_desperta: cambalear (6 frames), cair (6 frames), corpo (5 frames), queimando (5 frames), dissolvendo (5 frames) — K.O. da forma desperta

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
- `assets/personagens/mahoraga/poses/desperto-andar.webp` — 5642 bytes
- `assets/personagens/mahoraga/poses/desperto-dano.webp` — 6036 bytes
- `assets/personagens/mahoraga/poses/desperto-defesa.webp` — 6168 bytes
- `assets/personagens/mahoraga/poses/desperto-efeito.webp` — 12636 bytes
- `assets/personagens/mahoraga/poses/desperto-especial.webp` — 10846 bytes
- `assets/personagens/mahoraga/poses/desperto-esquiva.webp` — 5354 bytes
- `assets/personagens/mahoraga/poses/desperto-idle.webp` — 7494 bytes
- `assets/personagens/mahoraga/poses/desperto-leve.webp` — 7004 bytes
- `assets/personagens/mahoraga/poses/desperto-morte.webp` — 6704 bytes
- `assets/personagens/mahoraga/poses/desperto-pesado.webp` — 7196 bytes
- `assets/personagens/mahoraga/poses/desperto-pular.webp` — 5816 bytes
- `assets/personagens/mahoraga/poses/desperto-retrato-folha.webp` — 27648 bytes
- `assets/personagens/mahoraga/poses/desperto-transformacao.webp` — 12814 bytes
- `assets/personagens/mahoraga/poses/efeito.webp` — 5254 bytes
- `assets/personagens/mahoraga/poses/especial.webp` — 6974 bytes
- `assets/personagens/mahoraga/poses/esquiva.webp` — 4054 bytes
- `assets/personagens/mahoraga/poses/idle.webp` — 8568 bytes
- `assets/personagens/mahoraga/poses/leve.webp` — 6258 bytes
- `assets/personagens/mahoraga/poses/morte.webp` — 4542 bytes
- `assets/personagens/mahoraga/poses/pesado.webp` — 6818 bytes
- `assets/personagens/mahoraga/poses/poses.json` — 11697 bytes
- `assets/personagens/mahoraga/poses/pular.webp` — 4880 bytes
- `assets/personagens/mahoraga/poses/retrato-desperto.webp` — 28436 bytes  ← antes: `assets/img-18-11854a7bbb8f.webp`
- `assets/personagens/mahoraga/poses/retrato-folha.webp` — 20618 bytes
- `assets/personagens/mahoraga/poses/retrato.webp` — 21838 bytes  ← antes: `assets/img-17-1862e78afc1b.webp`
- `assets/personagens/mahoraga/poses/vista.webp` — 7716 bytes
- `assets/personagens/mahoraga/sprites/folha-copia-antiga.webp` — 315750 bytes  ← antes: `assets/img-15-d0e5d2825a5f.webp`
- `assets/personagens/mahoraga/sprites/folha-desperta-copia-antiga.webp` — 235774 bytes  ← antes: `assets/img-16-b9630fcfb088.webp`
- `assets/personagens/mahoraga/sprites/folha-desperta.webp` — 351708 bytes  ← antes: `assets/asset-fca5572880b8.webp`
- `assets/personagens/mahoraga/sprites/folha.webp` — 298260 bytes  ← antes: `assets/asset-e5003802f7ac.webp`
- `assets/personagens/mahoraga/voz/voz.json` — 555 bytes

## Como trocar/melhorar
- Pose: `poses/<pose>.webp` (idle, andar, leve…) é o 1º frame da folha, pra referência.
- Animação do jogo: folha em `sprites/folha.webp` (trocar mantendo o layout de frames).
- Voz: parâmetros em `voz/voz.json`; voz gravada entra como `voz/entrada.mp3`, `voz/berserk.mp3`, `voz/vitoria.mp3`, `voz/dano.mp3`.
- Cutscene: vídeo em `cutscenes/`.

## Notas
Duas formas na mesma pasta: inicial e desperta (mahoraga2). Nome do Berserk final ainda não revelado — não inventar.

## Folha desperta nova (18/12/2026)
- Folha nova do Mahoraga desperto (aura roxa, roda, poses claras) enviada pelo Victor: original transparente em `sprites/folha-desperta-original.webp`.
- Repacotada em `sprites/folha-desperta.webp` (793×1653, mesmos slots/coordenadas da folha anterior — o fallback antigo continua válido até o upload binário; escala por frame compensada no `MAHO2_FRAMES`).
- Folha anterior guardada em `sprites/folha-desperta-anterior.webp`. Poses `poses/desperto-*.webp` recortadas da folha nova (+ extras: desperto-correr, desperto-chama, desperto-espinhos).
- Forma inicial (`sprites/folha.webp`) não mudou.
- `assets/personagens/mahoraga/poses/desperto-morte-cair.webp` — 11794 bytes
- `assets/personagens/mahoraga/poses/desperto-morte-cambalear.webp` — 10272 bytes
- `assets/personagens/mahoraga/poses/desperto-morte-corpo.webp` — 6704 bytes
- `assets/personagens/mahoraga/poses/desperto-morte-dissolvendo.webp` — 8258 bytes
- `assets/personagens/mahoraga/poses/desperto-morte-queimando.webp` — 9994 bytes
- `assets/personagens/mahoraga/sprites/folha-morte-desperta-original.webp` — 344020 bytes
- `assets/personagens/mahoraga/sprites/folha-morte-desperta.webp` — 197668 bytes
