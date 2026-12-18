# A CAÇADORA — O olho que não erra a presa

- id no código: `cacadora` · pasta: `assets/personagens/cacadora/` · mana: 115

## Nomes (golpes e poderes)
- leve: ARCO
- pesado: TIRO LANÇANTE
- especial: FLECHA DO DESTINO (↙+CHUTE)
- assinatura: FLECHA QUE MARCA (↓+SOCO)
- berserk: OLHO DA PRESA FINAL (SOCO+CHUTE)
- sentenca: FLECHA QUE ENCERRA A CAÇA
- comando: qcfL=FLECHA DE AURA, qcfH=FLECHA DE AURA MAIOR, dp=FLECHA ASCENDENTE, qcb=SALTO RECUADO, charge=DISPARO EM INVESTIDA, airDive=FLECHA DESCENDENTE

## Poses / animações
- padrao_sem_folha: idle, andar, correr, pular, dash, leve, pesado, defesa, dano, morte, vitoria, especial, berserk, entrada (sem folha própria ainda)

## Voz
- atual: sintetizada no código — f0=205Hz, formantes 820/1320, rough=0.08, vol=0.9
- humores: atk, hurt, block, ko, win, berserk
- pacote gravado (pendente): `voz/entrada.mp3`, `voz/berserk.mp3`, `voz/vitoria.mp3`, `voz/dano.mp3`

## Arquivos (caminhos novos — o jogo usa estes)
- `assets/personagens/cacadora/cutscenes/.gitkeep` — 0 bytes
- `assets/personagens/cacadora/poses/poses.json` — 521 bytes
- `assets/personagens/cacadora/poses/retrato.webp` — 99164 bytes  ← antes: `assets/img-05-4c1a5e3b1b91.webp`
- `assets/personagens/cacadora/sprites/.gitkeep` — 0 bytes
- `assets/personagens/cacadora/voz/voz.json` — 520 bytes

## Como trocar/melhorar
- Pose: `poses/<pose>.webp` (idle, andar, leve…) é o 1º frame da folha, pra referência.
- Animação do jogo: folha em `sprites/folha.webp` (trocar mantendo o layout de frames).
- Voz: parâmetros em `voz/voz.json`; voz gravada entra como `voz/entrada.mp3`, `voz/berserk.mp3`, `voz/vitoria.mp3`, `voz/dano.mp3`.
- Cutscene: vídeo em `cutscenes/`.

## Notas
Sem folha própria ainda: luta com o retrato animado por código. Folha futura entra em sprites/ seguindo as poses padrão.
