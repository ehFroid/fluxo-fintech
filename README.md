# Fluxo – Fintech (FIAP Fase 4)

Tela **Nova Receita** do projeto Fintech *Fluxo*, recriada a partir do protótipo da Fase 2
com **HTML**, **CSS** e **Tailwind CSS**.

## Como abrir

Basta abrir o arquivo `index.html` no navegador (duplo clique).
Não precisa de internet, servidor nem instalação: o Tailwind já está compilado em `css/style.css`.

## Estrutura

```
index.html        → estrutura da tela (HTML)
css/style.css     → CSS final gerado pelo Tailwind (usado pelo HTML)
src/input.css     → fonte do Tailwind: cores da identidade visual e componentes
img/              → logo e avatar (SVG)
package.json      → scripts para recompilar o CSS
```

## Responsividade

- **Desktop (≥ 1024px):** menu lateral fixo com as seções do sistema.
- **Celular e tablet:** cabeçalho com logo e menu inferior de navegação; formulário ocupa a largura da tela.

## Recompilar o CSS (opcional)

```bash
npm install
npm run build   # gera css/style.css
npm run dev     # recompila automaticamente ao salvar
```

## Tecnologias

HTML5 · CSS3 · Tailwind CSS v4
