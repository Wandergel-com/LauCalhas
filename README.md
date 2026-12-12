# Site Institucional — Lau Calhas e Rufos (Captação Regional Sumaré)

## Estrutura do Projeto
- `index.html`: Página única responsiva em HTML5, CSS3 e Vanilla JS puro (zero dependências externas de framework).
- `assets/`: Pasta opcional para hospedar localmente as imagens baixadas do Google Drive (`Logo.png`, `Antes e depois.png`, `Rufo1.png` a `Rufo10.png`, `Avaliação1.png`, `Avaliação2.png`, `Avaliação3.png`).

## Como as imagens funcionam
O código já está configurado com **carregamento duplo inteligente**:
1. Tenta carregar diretamente das miniaturas públicas do seu Google Drive.
2. Caso o navegador bloqueie ou esteja offline, faz fallback automático para a pasta local `assets/` (`assets/Avaliação1.png`, `assets/Avaliação2.png`, `assets/Avaliação3.png`, `assets/Antes e depois.png`, `assets/Rufo1.png`, etc.).

Para deploy em produção (Vercel, Netlify ou GitHub Pages), basta colocar os arquivos da pasta do Drive dentro de `assets/` mantendo os mesmos nomes originais.
