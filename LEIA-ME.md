# Leandrão X-Tudão 🐱🍔

Jogo do estande da SNEC ExpoDev. O chef Leandrão atende gatinhos famintos: monte os lanches na ordem certa antes que eles cansem de esperar!

**Jogar online:** https://leandrao-x-tudao.onrender.com

## Arquivos
- `index.html`: o jogo inteiro.
- `img/leandrao-recorte.webp`: arte do Leandrão sem o fundo cinza (usada no jogo).
- `img/leandrao.jpeg`: arte original (1152×1536), usada como plano B se o recorte não carregar.
- `manifest.webmanifest` e `sw.js`: deixam o jogo instalável e funcionando **sem internet**.
- `fonts/`: fontes Fredoka, Lilita One e Patrick Hand (todas com licença SIL Open Font License).
- `icons/`: ícones do app.
- `firestore.rules`: regras de segurança do placar online (cole no Firebase).

## Publicação (Render)
O site é publicado pelo Render a partir da branch `main` deste repositório.
Todo commit novo na `main` vira uma publicação nova automaticamente.

**Ao publicar uma versão nova**, aumente o número em `const CACHE = 'chef-express-v6'` no `sw.js`
(v6 → v7…). Assim, os aparelhos que já instalaram o jogo baixam a atualização.

## Ranking online com login Google (Firebase)
- **Sem login:** dá para jogar normalmente, mas a pontuação **não entra** no ranking.
- **Com login Google:** a melhor pontuação de cada jogador vai para um placar único, igual em todos os aparelhos.
- **Sem internet:** o jogo funciona, mas não salva no ranking.
- **Modo feira:** quando o jogo volta sozinho para o início por inatividade, ele sai da conta Google
  (`KIOSK_LOGOUT_ON_IDLE` no index.html).

### Como ativar (uma vez só)
1. Acesse https://console.firebase.google.com e clique em **Criar projeto** (pode desativar o Google Analytics).
2. **Authentication** → Começar → **Google** → Ativar → escolha o e-mail de suporte → Salvar.
3. Em **Authentication → Configurações → Domínios autorizados**, adicione `leandrao-x-tudao.onrender.com`.
4. **Firestore Database** → Criar banco de dados → modo **produção** → região `southamerica-east1` (São Paulo).
5. Na aba **Regras** do Firestore, apague tudo, cole o conteúdo do arquivo `firestore.rules` e clique em **Publicar**.
6. **Configurações do projeto** (engrenagem) → **Seus apps** → ícone `</>` (Web) → registre o app (sem Hosting).
   Copie o objeto `firebaseConfig` que aparece.
7. No `index.html`, troque `const FIREBASE_CONFIG = null;` por esse objeto, por exemplo:
   `const FIREBASE_CONFIG = { apiKey: "...", authDomain: "...", projectId: "...", storageBucket: "...", messagingSenderId: "...", appId: "..." };`
   (Esses dados não são senha: o Firebase foi feito para eles ficarem no site. Quem protege o placar são as regras.)
8. Suba o `index.html` no GitHub e aumente a versão no `sw.js`.

**Zerar o ranking online:** Firestore Database → apague a coleção `scores`.

**Limite honesto:** as regras impedem que alguém mexa na pontuação dos outros ou diminua a própria,
mas, como o jogo roda no navegador, uma pessoa com conhecimento técnico conseguiria enviar uma pontuação
falsa para a própria conta. Se isso acontecer, apague o documento dela na coleção `scores`.

## Instalar no tablet/celular (funciona offline)
1. Abra https://leandrao-x-tudao.onrender.com no aparelho, **com internet**.
2. Instale:
   - **Android (Chrome):** botão "📲 Instalar" na tela inicial do jogo, ou menu ⋮ → "Instalar app".
   - **iPad/iPhone (Safari):** botão Compartilhar → "Adicionar à Tela de Início".
3. Abra pelo ícone uma vez com internet. Depois disso, funciona sem Wi-Fi.

## Dicas para o estande
- **Ranking:** botão "🏆 Ranking" na tela inicial. Sem Firebase, o ranking é do aparelho (para zerar, clique duas vezes em "Top Chefs da Feira").
- O ranking fica salvo **no próprio aparelho**.
- Parado 60s na tela de resultado → volta sozinho para o início.
- **Teclado:** `1`–`9` e `0` ingredientes • `←` `→` trocar pedido • `Backspace` limpar prato • `Enter` jogar.

## Ajustes rápidos (início do `<script>` no index.html)
`SOLO_DURATION`, `DUEL_DURATION`, `MAX_COMBO`, `VIP_CHANCE`, `IDLE_RETURN_MS`.

**Expressões do chef:** se quiser desenhos diferentes para feliz e bravo, coloque os arquivos em `img/`
e preencha `CHEF_IMAGES` no index.html, por exemplo:
`{ normal: 'img/leandrao.jpeg', happy: 'img/leandrao-feliz.png', angry: 'img/leandrao-bravo.png' }`.
Use o mesmo tamanho e enquadramento da arte original para os recortes continuarem certos.
