NYX Cell Counter — PWA Universal Android + iPhone

Objetivo:
Esta versão foi preparada para abrir tanto no Android quanto no iPhone como Web App/PWA.

Importante:
Não distribua como arquivo HTML solto para iPhone. O iOS pode abrir HTML local em modo preview/Quick Look e não executar JavaScript.
Publique estes arquivos em uma hospedagem HTTPS.

Arquivos:
- index.html
- manifest.webmanifest
- sw.js
- icons/

Onde publicar:
1. GitHub Pages
2. Netlify
3. Vercel
4. Firebase Hosting
5. Servidor próprio com HTTPS

Instalação no Android:
1. Abra a URL no Chrome.
2. Menu ⋮.
3. Instalar app ou Adicionar à tela inicial.

Instalação no iPhone:
1. Abra a URL no Safari.
2. Toque em Compartilhar.
3. Adicionar à Tela de Início.

Observações:
- Fullscreen automático no iPhone é limitado pelo Safari/iOS. Instalado na tela inicial, o app fica com comportamento mais limpo.
- Offline funciona depois do primeiro carregamento se o navegador permitir service worker.
