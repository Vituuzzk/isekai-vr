# Banco Isekai VR 3D
Personagens e animações reutilizáveis.
- rei-victor/modelo/rei-victor.glb (Meshy, sem textura/rig)
- rei-victor/texturas/rei-t-*.png (pose T frente/lado/costas)
- animacoes/: mocap do Victor (caminhada primeiro)
- rei-victor/modelo/rei-t-textura.glb (pose T COM textura PBR, 14MB, original)
- rei-victor/modelo/rei-t-otimizado.glb (decimado p/ celular: 62k triângulos, texturas reduzidas, 2,3MB — é o que o jogo carrega)
- Rig do Rei: procedural no jogo a partir da pose T (hips/torso/head/shR/elR/shL/elL/hipR/kneeR/hipL/kneeL/cape1-3 + espada), poses semânticas trocáveis por mocap
- Foco atual: só o Rei 100%; Mahoraga/Amaterasu pausados (pastas guardadas)
- rei-victor/modelo/rei-escuro.glb (cavaleiro escuro realista do Victor, Meshy, 86MB original) e rei-escuro-lite.glb (19MB)
- rei-victor/modelo/rei-escuro-otimizado.glb (2,5MB, ~53 mil faces — é o que o viewer/jogo carrega)
- rei-victor/modelo/rei-escuro-otimizado-victor.glb (72MB, arquivo que o Victor mandou — "otimizado" só no nome, não usar)
- rei-victor/animacoes/rei-victor-rig-especifico.json (esqueleto específico medido na malha em pose T, 27 ossos: corpo + capa 5 + tabardo 3 + espada; viewer Gravebound Knight Viewer aplica automático; Victor rejeitou rig padrão/genérico — só este vale)
- Pendente: capa com mais polígonos (pedido ao GPT; prompt atualizado em ~/workspace/proactivity/prompt-gpt-capa-rei-v2.md — esqueleto não precisa mais)
- Backup GitHub (17/12/2026): pasta banco-3d/ no repo Vituuzzk/isekai-vr; binários leves listados em MANIFESTO-BINARIOS.md (upload pelo navegador, conector só aceita texto)
