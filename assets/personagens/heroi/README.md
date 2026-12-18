# SEU HERÓI — O Reencarnado

- id no código: `heroi` · pasta: `assets/personagens/heroi/` · mana: 110

## Nomes (golpes e poderes)
- leve: CORTE
- pesado: LANÇAR
- especial: HABILIDADE ÚNICA (↙+CHUTE)
- assinatura: ECO DO REENCARNADO (↓+SOCO)
- berserk: DESPERTAR DO REENCARNADO (SOCO+CHUTE)
- sentenca: ÚLTIMO STATUS
- comando: qcfL=ONDA DE AURA, qcfH=ONDA DE AURA MAIOR, dp=CORTE ASCENDENTE, qcb=PASSO RECUADO, charge=INVESTIDA, airDive=MERGULHO

## Poses / animações
- padrao_sem_folha: idle, andar, correr, pular, dash, leve, pesado, defesa, dano, morte, vitoria, especial, berserk, entrada (sem folha própria ainda)

## Voz
- atual: sintetizada no código — f0=118Hz, formantes 680/1120, rough=0.12, vol=0.95
- humores: atk, hurt, block, ko, win, berserk
- pacote gravado (pendente): `voz/entrada.mp3`, `voz/berserk.mp3`, `voz/vitoria.mp3`, `voz/dano.mp3`

## Arquivos (caminhos novos — o jogo usa estes)
- `assets/personagens/heroi/cutscenes/.gitkeep` — 0 bytes
- `assets/personagens/heroi/poses/batalha.webp` — 84454 bytes  ← antes: `assets/img-11-c79d7680718f.webp`
- `assets/personagens/heroi/poses/poses.json` — 520 bytes
- `assets/personagens/heroi/poses/retrato.webp` — 60732 bytes  ← antes: `assets/img-04-a607b6348d52.webp`
- `assets/personagens/heroi/sprites/.gitkeep` — 0 bytes
- `assets/personagens/heroi/voz/voz.json` — 520 bytes

## Como trocar/melhorar
- Pose: `poses/<pose>.webp` (idle, andar, leve…) é o 1º frame da folha, pra referência.
- Animação do jogo: folha em `sprites/folha.webp` (trocar mantendo o layout de frames).
- Voz: parâmetros em `voz/voz.json`; voz gravada entra como `voz/entrada.mp3`, `voz/berserk.mp3`, `voz/vitoria.mp3`, `voz/dano.mp3`.
- Cutscene: vídeo em `cutscenes/`.

## Notas
Sem folha própria ainda: luta com o retrato animado por código. Folha futura entra em sprites/ seguindo as poses padrão.
