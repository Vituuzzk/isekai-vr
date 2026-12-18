# Padrões do ISEKAI VR

Pra não ficar bagunçado. Cada personagem mora na sua pasta:

```
assets/personagens/<nome>/
  sprites/     folhas de animação (sheet.webp)
  voz/         pacote de voz (entrada.mp3, berserk.mp3, vitoria.mp3, dano.mp3)
  cutscenes/   entrada.mp4, berserk.mp4
```

## Personagem
- Só entra com lore, ficha completa, mana, passiva e Berserk próprio.
- Nada de boneco vazio: Arena é dos personagens de lore (Victor e amigos);
  o mundo é dos reencarnados começando do zero.

## Animações (mínimo 12 por personagem)
idle, andar, correr, pular, dash/esquiva, ataque leve, ataque pesado,
defesa, dano, morte, vitória, especial. Berserk e entrada por cima disso.

## Berserk
É o tipo de despertar do jogo. Cada personagem tem o seu, com nome, cor,
frase e tela de ativação próprios. Alguns têm mais de um.
Bankai/Expansão de Domínio não são nome de sistema — só técnica especial
de quem tiver.

## Voz
Pacote por personagem: frase de entrada, frase do Berserk, vitória e
gritos de dano/esforço. Arquivos curtos em `voz/`, tocados nos momentos
certos, com opção de desligar nas configurações.

## Cutscenes
Entrada de cada personagem na Arena, ativação do Berserk e abertura do
mundo. Vídeo leve (~800 KB) em tela cheia quando houver vídeo; sem vídeo,
a tela animada do personagem assume.
**Não puláveis (pedido do Victor, 18/12/2026):** sem botão PULAR e sem
atalho — toque, clique, tecla (incl. Escape) e controle não cortam nem
avançam cutscene nenhuma. Ela só sai no fim natural dela; saída
antecipada só por erro/trava (vídeo que falha cai pra tela animada;
watchdog de não-começou/sem-avançar, teto de tempo e garantia
anti-congelamento no loop sempre devolvem a luta). Na abertura, o único
botão é o da tela de título, quando ela já terminou. No online, os dois
assistem até o fim e a luta volta pros dois juntos.

## Organização (18/12/2026)
Cada personagem tem pasta em `assets/personagens/<pasta>/` com
`poses/ sprites/ voz/ cutscenes/` + `README.md` e `poses/poses.json`,
`voz/voz.json`. O jogo carrega DESSES caminhos, com nomes claros
(`sprites/folha.webp`, `poses/idle.webp`, `cutscenes/berserk.mp4`).
Cenários e abertura ficam em `assets/mundo/`. O mapa completo
antigo→novo é `assets/personagens/manifest.json`.
Os arquivos antigos (`asset-…`, `img-…`) na raiz de `assets/` são só
compatibilidade (fallback `ASSET_FALLBACK` no index.html): não usar em
código novo e só apagar depois de conferir os novos no ar (200).
Arquivo novo nasce na pasta do personagem, com nome claro, registrado
no manifest.
