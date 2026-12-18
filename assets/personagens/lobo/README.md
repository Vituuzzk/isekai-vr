# LOBO — Ele caça quem foge

- id no código: `lobo` · pasta: `assets/personagens/lobo/` · mana: 95

## Nomes (golpes e poderes)
- leve: MORDIDA
- pesado: INVESTIDA
- especial: UIVO DA FENDA (↙+CHUTE)
- assinatura: FAREJAR A PRESA (↓+SOCO)
- berserk: FOME DA FENDA (SOCO+CHUTE)
- sentenca: DEVORAR A FENDA
- comando: qcfL=ONDA DO UIVO, qcfH=ONDA DO UIVO MAIOR, dp=MORDIDA ASCENDENTE, qcb=RECUO DA FOME, charge=INVESTIDA DA FENDA, airDive=MERGULHO DA PRESA

## Poses / animações
- padrao_sem_folha: idle, andar, correr, pular, dash, leve, pesado, defesa, dano, morte, vitoria, especial, berserk, entrada (sem folha própria ainda)

## Voz
- atual: sintetizada no código — f0=74Hz, formantes 460/820, rough=0.65, vol=1 · growl
- humores: atk, hurt, block, ko, win, berserk
- pacote gravado (pendente): `voz/entrada.mp3`, `voz/berserk.mp3`, `voz/vitoria.mp3`, `voz/dano.mp3`

## Arquivos (caminhos novos — o jogo usa estes)
- `assets/personagens/lobo/cutscenes/.gitkeep` — 0 bytes
- `assets/personagens/lobo/poses/poses.json` — 514 bytes
- `assets/personagens/lobo/poses/retrato.webp` — 57640 bytes  ← antes: `assets/img-08-45548528159b.webp`
- `assets/personagens/lobo/sprites/.gitkeep` — 0 bytes
- `assets/personagens/lobo/voz/voz.json` — 528 bytes

## Como trocar/melhorar
- Pose: `poses/<pose>.webp` (idle, andar, leve…) é o 1º frame da folha, pra referência.
- Animação do jogo: folha em `sprites/folha.webp` (trocar mantendo o layout de frames).
- Voz: parâmetros em `voz/voz.json`; voz gravada entra como `voz/entrada.mp3`, `voz/berserk.mp3`, `voz/vitoria.mp3`, `voz/dano.mp3`.
- Cutscene: vídeo em `cutscenes/`.

## Notas
Sem folha própria ainda: luta com o retrato animado por código. Folha futura entra em sprites/ seguindo as poses padrão.
