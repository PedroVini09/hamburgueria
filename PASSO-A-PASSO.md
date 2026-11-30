# Passo a passo — Café Aroma → Burger Brasa

Projeto simples (Express + SQLite). Nome "Burger Brasa" é provisório: troque quando souber o nome real.

## Como rodar
```bash
npm install
node server.js   # precisa de Node 22+ (usa node:sqlite)
```
Abra http://localhost:3010

## 1) Erro que impedia abrir o produto
- **Causa:** o `app.js` procurava `modal-imagem`, mas o HTML tinha `modal-image`; o JS dava erro ao abrir o modal.
- `app.js`: o `getElementById` agora usa `modal-image`.
- `index.html`: o botão de fechar do modal não fechava nada; adicionei `data-bs-dismiss="modal"`.
- `index.html`: `tabindex="1"` do modal virou `-1` (valor correto do Bootstrap).

## 2) Hamburgueria
- `index.html`: nome, textos do banner, botão e título trocados; removido um `<span>` solto no título "cardápio".
- `style.css`: cores trocadas (vermelho ketchup, mostarda, creme) e banner em degradê, sem foto de café.
- `app.js`: 8 produtos novos (lanches, porções e bebidas) com preços.
- `app.js` + `style.css`: imagens provisórias são emoji em um quadrado mostarda (no card, modal e carrinho).
- `server.js`: banco renomeado para `hamburgueria.db` e mensagem do servidor atualizada.
- `.gitignore`: ignora `node_modules/` e `*.db`.

## Ajustes depois da revisão
- `public/`: `index.html`, `app.js` e `style.css` foram para essa pasta, e o servidor só serve ela (antes dava para baixar `server.js` e o banco).
- `server.js`: o `PUT /api/carrinho` agora confere o corpo e responde 400 se vier algo inválido, em vez de dar erro 500.

## Extras (feitos depois)
- 9º produto (Cachorro Quente), subtotal por item no carrinho e campo "Observação" que vai na mensagem do WhatsApp (o campo é limpo ao finalizar).
- `public/img/`: fotos dos 9 produtos, com nomes simples; a foto da batata foi reduzida (777 KB → 120 KB).
- `public/app.js`: a função `htmlImagem` mostra a foto quando `imagem` é um caminho (ex.: `img/classico.jpg`) e o emoji quando não é.
- `public/index.html`: o campo de observação ficou acima da linha do Total.
- `public/img/banner.jpg` + `public/style.css`: o banner agora usa essa foto, com uma camada escura por cima para o texto ficar legível.
- Correção: `campoObservacao.ariaValueMax` era um erro de digitação; o certo é `campoObservacao.value`.

## 3) Bônus: pedido pelo WhatsApp
- `app.js`: constante `WHATSAPP_NUMERO` no topo (só dígitos, com 55 + DDD). **Hoje é um número de exemplo.**
- `app.js`: "Finalizar pedido" monta a mensagem (quantidade, produto, valor, total) e abre `wa.me` com ela.
- Depois de abrir o WhatsApp, o carrinho é limpo.

## Como testei
Abri o site com um navegador automático: antes da correção o modal dava erro; depois abre, adiciona ao carrinho, e a mensagem do WhatsApp sai assim:
```
2x Cheese Bacon - R$ 56,00
1x Batata Frita - R$ 14,00
*Total: R$ 70,00*
```
(O WhatsApp em si não abriu no teste porque a rede da máquina bloqueia o `wa.me`.)

## Pendências
- Trocar o número `WHATSAPP_NUMERO` e o nome da loja.
