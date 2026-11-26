# Chef Express 🐱🍔

Jogo do estande da SNEC ExpoDev. Os clientes são gatinhos famintos: monte os lanches na ordem certa antes que eles cansem de esperar!

## Arquivos
- `index.html`: o jogo inteiro.
- `manifest.webmanifest` e `sw.js`: deixam o jogo instalável e funcionando **sem internet**.
- `fonts/`: fonte Fredoka (licença SIL Open Font License).
- `icons/`: ícones do app.

## Jogar rapidinho (sem instalar)
Abra o `index.html` no navegador. Tudo funciona, exceto a instalação como app.

## Instalar no tablet/celular da feira (funciona offline)
A instalação só funciona com o jogo publicado num endereço **https**. O jeito mais fácil:
1. Acesse https://app.netlify.com/drop e arraste a pasta `chef_express` inteira (é grátis).
2. Abra o link gerado no tablet, **com internet**, uma vez.
3. Instale:
   - **Android (Chrome):** botão "📲 Instalar" na tela inicial do jogo, ou menu ⋮ → "Instalar app".
   - **iPad/iPhone (Safari):** botão Compartilhar → "Adicionar à Tela de Início".
4. Pronto: o jogo abre em tela cheia pelo ícone, mesmo sem Wi-Fi.

Também funciona no GitHub Pages ou em qualquer hospedagem de site estático.

## Dicas para o estande
- **Zerar o ranking:** clique duas vezes em "🏆 Top Chefs da Feira" na tela inicial.
- O ranking fica salvo **no próprio aparelho**.
- Parado 60s na tela de resultado → volta sozinho para o início.
- **Teclado:** `1`–`9` e `0` ingredientes • `←` `→` trocar pedido • `Backspace` limpar prato • `Enter` jogar.

## Ajustes rápidos (início do `<script>` no index.html)
`SOLO_DURATION`, `DUEL_DURATION`, `MAX_COMBO`, `VIP_CHANCE`, `IDLE_RETURN_MS`.

**Ao publicar uma versão nova**, troque `chef-express-v1` por `chef-express-v2` no `sw.js`. Assim os aparelhos que já instalaram baixam a atualização.
