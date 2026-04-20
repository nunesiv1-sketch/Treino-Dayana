# Treino Dayana — PWA

Mesmo formato do seu (TREINO IVAN), agora para a Dayana. Identidade visual mantida do arquivo original: tema verde-limão, fonte Bebas Neue, assinatura "IVAN NUNES · ABRIL 2026".

## Recursos

- 5 treinos (A–E) já cadastrados
- Checkboxes de progresso por exercício (toque em "Marcar")
- Barra de progresso visual + aba que fica verde quando treino é concluído
- Botão "Vídeo" em cada exercício → abre busca no YouTube com query otimizada
- Timer de descanso no rodapé (30s / 45s / 60s / 90s) com beep e vibração
- Banner de parabéns ao final de cada treino
- Bloco "Estrutura da Semana" fixo na aba A
- Funciona 100% offline após primeira abertura
- Ícone próprio "D" verde na Tela de Início

## Deploy (mesmo processo do seu)

1. **Novo repositório** no GitHub: https://github.com/new
   - Nome sugerido: `treino-dayana`
   - Public + Add README
2. **Upload dos 5 arquivos:** `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`
3. **Settings → Pages → Deploy from branch → main / root → Save**
4. Aguarde 1-2 minutos, copie o link `https://SEU_USUARIO.github.io/treino-dayana/`
5. Passe o link pra Dayana. No iPhone dela:
   - Abrir no **Safari**
   - Compartilhar → **Adicionar à Tela de Início**
   - Pronto, vira app

## Diferença desta versão para o HTML original que você me passou

| Recurso | Original | PWA |
|---|---|---|
| Persistência de progresso | localStorage (salvava entre sessões) | Em memória (reseta ao fechar app) |
| Instalável na Tela de Início | ✗ | ✓ |
| Funciona offline | ✗ | ✓ |
| Ícone próprio | ✗ | ✓ |
| Timer de descanso | ✗ | ✓ |

**Observação sobre persistência:** removi o localStorage pra manter consistência com a sua versão. Se a Dayana preferir que o progresso dos checkboxes fique salvo entre sessões (ex: marcou 3 exercícios, fechou o app, volta e estão lá ainda), é trivial reativar — me avisa que ajusto.
