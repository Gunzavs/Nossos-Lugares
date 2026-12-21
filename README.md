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
Envie o novo `index.html` para o repositório. Para os celulares pegarem a versão nova, troque o número em `const V=` (ex.: de `nl-v6` para `nl-v7`) (e assim por diante) no começo do arquivo `sw.js` (linha `const V=`).

## Sincronização entre os celulares
1. No celular de um dos dois, abra o app em **Configurações → Sincronizar** e siga o passo a passo "Primeira vez?" (3 minutos, grátis, uma vez só).
2. Toque em **Ativar e gerar link** e depois em **Enviar link**.
3. A outra pessoa abre o link no celular dela e toca em **Entrar**. Pronto: o que um adicionar, editar ou apagar aparece no outro.
