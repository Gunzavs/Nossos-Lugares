# Nossos Lugares

App do casal: mapa das viagens, lugares que queremos ir, galeria de fotos e sincronização entre os dois celulares.

## Como publicar no GitHub Pages
1. Entre em github.com e crie um repositório novo (ex.: `nossos-lugares`), público.
2. Clique em **Add file → Upload files** e envie TODOS os arquivos desta pasta (inclusive `.nojekyll`, se aparecer).
3. Clique em **Commit changes**.
4. Vá em **Settings → Pages**. Em **Branch**, escolha `main` e a pasta `/ (root)` e clique em **Save**.
5. Espere 1 a 2 minutos. O endereço será `https://SEU-USUARIO.github.io/nossos-lugares/`.

## Instalar no celular
- **Android (Chrome):** abra o endereço, toque nos 3 pontinhos e em **Instalar app**.
- **iPhone (Safari):** abra o endereço, toque em Compartilhar e em **Adicionar à Tela de Início**.

## Gerar o APK (opcional)
1. Entre em pwabuilder.com e cole o endereço do GitHub Pages.
2. Clique em **Package for stores → Android** e baixe o arquivo.

## Atualizar o app depois
Envie o novo `index.html` para o repositório. Para os celulares pegarem a versão nova, troque `nl-v1` por `nl-v2` (e assim por diante) na primeira linha de `sw.js`.

## Sincronização entre os celulares
Usa um banco gratuito do Firebase. Em **Configurações** do app há o campo para colar a configuração e o código do casal.
