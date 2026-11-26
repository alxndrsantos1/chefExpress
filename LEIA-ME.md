# Leandrão X-Tudão 🐱🍔

Jogo do estande da SNEC ExpoDev. O chef Leandrão atende gatinhos famintos: monte os lanches na ordem certa antes que eles cansem de esperar!

**Jogar online:** https://chef-express.onrender.com

## Arquivos
- `index.html`: o jogo inteiro.
- `img/leandrao.jpeg`: arte do chef Leandrão (1152×1536). Sem ela, o jogo usa um desenho provisório.
- `manifest.webmanifest` e `sw.js`: deixam o jogo instalável e funcionando **sem internet**.
- `fonts/`: fonte Fredoka (licença SIL Open Font License).
- `icons/`: ícones do app.

## Publicação (Render)
O site é publicado pelo Render a partir da branch `main` deste repositório.
Todo commit novo na `main` vira uma publicação nova automaticamente.

**Ao publicar uma versão nova**, aumente o número em `const CACHE = 'chef-express-v3'` no `sw.js`
(v3 → v4…). Assim, os aparelhos que já instalaram o jogo baixam a atualização.

## Instalar no tablet/celular (funciona offline)
1. Abra https://chef-express.onrender.com no aparelho, **com internet**.
2. Instale:
   - **Android (Chrome):** botão "📲 Instalar" na tela inicial do jogo, ou menu ⋮ → "Instalar app".
   - **iPad/iPhone (Safari):** botão Compartilhar → "Adicionar à Tela de Início".
3. Abra pelo ícone uma vez com internet. Depois disso, funciona sem Wi-Fi.

## Dicas para o estande
- **Ranking:** botão "🏆 Ranking" na tela inicial. Para zerar, clique duas vezes em "Top Chefs da Feira" na tela do ranking.
- O ranking fica salvo **no próprio aparelho**.
- Parado 60s na tela de resultado → volta sozinho para o início.
- **Teclado:** `1`–`9` e `0` ingredientes • `←` `→` trocar pedido • `Backspace` limpar prato • `Enter` jogar.

## Ajustes rápidos (início do `<script>` no index.html)
`SOLO_DURATION`, `DUEL_DURATION`, `MAX_COMBO`, `VIP_CHANCE`, `IDLE_RETURN_MS`.

**Expressões do chef:** se quiser desenhos diferentes para feliz e bravo, coloque os arquivos em `img/`
e preencha `CHEF_IMAGES` no index.html, por exemplo:
`{ normal: 'img/leandrao.jpeg', happy: 'img/leandrao-feliz.png', angry: 'img/leandrao-bravo.png' }`.
Use o mesmo tamanho e enquadramento da arte original para os recortes continuarem certos.
