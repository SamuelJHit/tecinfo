# Navbar TecInfo (18/05/2026)

> **Contexto da atividade:** Primeira atividade prática de HTML e CSS. Você irá criar uma barra de navegação (navbar) do zero, seguindo um modelo de design previamente compartilhado no Figma da disciplina **ou** reproduzindo a navbar de uma empresa/site real que você escolher como referência. O arquivo produzido deverá ser entregue em uma branch separada no GitHub.

---

### [Feature] — Navbar — Implementar barra de navegação em HTML e CSS

#### Contexto (User Story)

Como estudante de front-end,  
Eu quero implementar uma barra de navegação em HTML e CSS,  
Para praticar a estrutura semântica de navegação e os principais conceitos de layout com Flexbox.

---

#### Design de Referência

Você tem **duas opções** de design — escolha apenas uma:

**Opção A — Figma da disciplina**
Utilize um dos modelos disponibilizados no Figma enviado pelo professor. Reproduza fielmente o modelo escolhido.

**Opção B — Empresa real**
Escolha a navbar de um site ou empresa que você admira (ex.: Spotify, GitHub, Nubank, iFood) e a reproduza. Inclua um comentário no HTML indicando qual empresa serviu de inspiração:
```html
<!-- Referência: navbar do site [Nome da Empresa] -->
```

> **Referência de código:** Consulte os arquivos [`tutorial/receitas/receitas.html`](https://github.com/Winnicius-Moura/tecinfo/blob/main/tutorial/receitas/receitas.html) e [`tutorial/receitas/receitas.css`](https://github.com/Winnicius-Moura/tecinfo/blob/main/tutorial/receitas/receitas.css) no repositório da disciplina para ver um exemplo de navbar com logo, links e Flexbox que foi construído em sala de aula.

---

#### Especificação Técnica

O arquivo deve se chamar `navbar.html` e conter o **HTML do componente** junto com os **estilos CSS** dentro de uma tag `<style>` no `<head>`.

**Estrutura HTML — elementos obrigatórios e ordem:**

| Ordem | Elemento | Classe / Atributo | Conteúdo |
|---|---|---|---|
| 1 | `<header>` | `class="header"` | Elemento raiz da navbar |
| 2 | `<nav>` | `class="navbar"` | Container interno da navegação |
| 3 | `<div>` | `class="navbar-logo"` | Logo ou nome do site (texto ou `<img>`) |
| 4 | `<ul>` | `class="navbar-links"` | Lista de links de navegação |
| 5 | `<li>` (repetível, mín. 3) | — | Item de menu |
| 6 | `<a>` (dentro de cada `<li>`) | `class="nav-link"` | Link do menu com `href="#"` |

**Estilos CSS — comportamento visual esperado:**

**`.header`**
A navbar ocupa toda a largura da tela. Escolha uma cor de fundo que combine com o seu design (pode ser escuro, claro ou colorido).

**`.navbar`**
Os elementos dentro da navbar ficam dispostos em linha (logo à esquerda, links à direita) usando Flexbox. Use `justify-content` para distribuir logo e links nas extremidades e `align-items` para centralizar verticalmente.

**`.navbar-logo`**
Texto ou imagem de identidade do site. Deve ter destaque visual: use `font-weight: bold` se for texto ou defina uma largura adequada se for `<img>`.

**`.navbar-links`**
Lista sem marcadores (`list-style: none`), disposta em linha com Flexbox e `gap` entre os itens.

**`a.nav-link`**
Sem sublinhado (`text-decoration: none`). Cor do texto compatível com o fundo da navbar. Adicione `padding` lateral para que os links sejam confortáveis de clicar.

**`a.nav-link:hover`**
Ao passar o mouse, o link deve ter alguma resposta visual: mudança de cor, underline, fundo levemente diferente — escolha de acordo com o seu design. Use `transition` para suavizar o efeito.

> A tag `<style>` deve ser posicionada dentro do `<head>`.

---

#### Regras de Negócio

| Regra | Detalhe |
|---|---|
| Mínimo de links | A `<ul class="navbar-links">` deve conter **no mínimo 3** e **no máximo 5** itens `<li>`. |
| Logo obrigatório | O `<div class="navbar-logo">` deve conter texto ou uma `<img>`. |
| Sem JavaScript | Não é necessário JavaScript nesta atividade. Os links podem apontar para `href="#"`. |
| Liberdade criativa | Você pode adicionar classes extras e estilos adicionais além dos obrigatórios, desde que a nomenclatura obrigatória seja mantida. |
| Referência de design | Indique no código (comentário HTML) qual modelo seguiu: Figma da disciplina ou empresa de referência. |

---

#### Critérios de Aceite

- [ ] O arquivo se chama exatamente `navbar.html`.
- [ ] O elemento raiz da navbar é `<header class="header">`.
- [ ] Dentro do `<header>` existe `<nav class="navbar">`.
- [ ] Existe `<div class="navbar-logo">` com texto ou `<img>`.
- [ ] Existe `<ul class="navbar-links">` com no mínimo 3 `<li>` contendo `<a class="nav-link">`.
- [ ] A `<style>` está no `<head>` e contém os seletores: `.header`, `.navbar`, `.navbar-logo`, `.navbar-links`, `.nav-link`.
- [ ] O layout usa Flexbox na `.navbar` para posicionar logo e links.
- [ ] Há efeito visual no `:hover` dos links.
- [ ] O resultado visual no navegador é compatível com o design de referência escolhido.
- [ ] O código está em uma branch separada no GitHub (ver seção **Entrega**).

---

#### Entrega via GitHub

1. Crie uma branch com o nome `feature/navbar-[seu-nome]` (ex.: `feature/navbar-joao`).
2. Faça o commit do arquivo `navbar.html` nessa branch.
3. **Não faça merge** para a `main` — a entrega é feita na branch separada.
4. Envie o link da branch ou do commit ao professor.

```bash
# Exemplo de fluxo Git
git checkout -b feature/navbar-joao
git add navbar.html
git commit -m "feat: implementa navbar"
git push origin feature/navbar-joao
```

---

#### DoD

- [ ] Arquivo aberto diretamente no Chrome: navbar exibida corretamente, sem quebras de layout.
- [ ] DevTools aberto (F12): sem erros no console.
- [ ] Efeito `:hover` nos links funcionando ao passar o mouse.
- [ ] Branch criada no GitHub com o arquivo commitado.
- [ ] Código revisado pelo Tech Lead (professor).

---

#### Recursos

| Recurso | Link / Caminho |
|---|---|
| Exemplo de navbar em sala | [tutorial/receitas/receitas.html](https://github.com/Winnicius-Moura/tecinfo/blob/main/tutorial/receitas/receitas.html) + [receitas.css](https://github.com/Winnicius-Moura/tecinfo/blob/main/tutorial/receitas/receitas.css) |
| Figma da disciplina | Link enviado pelo professor |
| Flexbox — guia visual | https://css-tricks.com/snippets/css/a-guide-to-flexbox/ |
| Google Fonts (opcional) | https://fonts.google.com |
