# Projeto Final TecInfo (18/05/2026)

> **Contexto da atividade:** Entrega final da disciplina. Você irá construir do zero uma **Landing Page** ou **SPA (Single Page Application)** completa, reunindo tudo o que foi aprendido ao longo do semestre: estrutura HTML semântica, Flexbox, Grid, posicionamento CSS, pseudo-classes e componentes visuais. O projeto é de **tema livre** — pode ser uma empresa real que você admira, um negócio fictício, um portfólio pessoal ou um projeto inspirado nos designs do Figma da disciplina.

---

### [Feature] — Projeto Final — Landing Page / SPA em HTML e CSS

#### Contexto (User Story)

Como estudante de front-end,  
Eu quero construir uma landing page ou SPA completa em HTML e CSS,  
Para demonstrar os conhecimentos adquiridos na disciplina e apresentar um projeto real no meu portfólio no GitHub.

---

#### Design de Referência

Você tem **duas opções** de referência — escolha apenas uma:

**Opção A — Figma da disciplina**
Utilize um dos modelos de landing page disponibilizados no Figma enviado pelo professor. Reproduza o layout escolhido.

**Opção B — Empresa ou site real**
Escolha uma empresa ou produto que você admira e reproduza (ou se inspire em) a landing page dela. Inclua um comentário no HTML indicando a referência:
```html
<!-- Referência visual: [Nome da empresa/site] — [URL] -->
```

> **Referências de código da disciplina** (pasta `tutorial` no repositório):
> - Navbar: [`tutorial/receitas/receitas.html`](https://github.com/Winnicius-Moura/tecinfo/blob/main/tutorial/receitas/receitas.html)
> - Banner com position: [`tutorial/receitas/receitas.html`](https://github.com/Winnicius-Moura/tecinfo/blob/main/tutorial/receitas/receitas.html)
> - Cards com Flexbox/Grid: [`tutorial/receitas/receitas.css`](https://github.com/Winnicius-Moura/tecinfo/blob/main/tutorial/receitas/receitas.css)
> - Layout de página completo: [`tutorial/defaultPage/pages/defaultPage.html`](https://github.com/Winnicius-Moura/tecinfo/blob/main/tutorial/defaultPage/pages/defaultPage.html)

---

#### Estrutura Esperada da Página

A página deve ter **no mínimo 5 seções** na seguinte ordem recomendada. Você pode renomear os textos e adaptar o conteúdo ao seu tema, mas a estrutura de elementos e classes deve seguir a especificação abaixo.

```
+----------------------------------------------------------+
|  SEÇÃO 1 — Navbar: logo + links de navegação             |
+----------------------------------------------------------+
|  SEÇÃO 2 — Banner: imagem de fundo + título + subtítulo  |
+----------------------------------------------------------+
|  SEÇÃO 3 — Sobre: texto descritivo do produto/empresa    |
+----------------------------------------------------------+
|  SEÇÃO 4 — Cards: grade de produtos, serviços ou features|
+----------------------------------------------------------+
|  SEÇÃO 5 — Contato: formulário ou dados de contato       |
+----------------------------------------------------------+
|  FOOTER: links e informações da empresa                  |
+----------------------------------------------------------+
```

---

#### Especificação Técnica

**Estrutura de arquivos do projeto:**

```
projeto-final-seunome/
  index.html        ← página principal (único arquivo HTML obrigatório)
  style.css         ← todos os estilos (arquivo CSS externo obrigatório)
```

O `index.html` deve referenciar o CSS externo com:
```html
<link rel="stylesheet" href="style.css">
```

Não use `<style>` diretamente no HTML.

---

### Seção 1 — Navbar

**Elementos obrigatórios:**

| Elemento | Classe | Conteúdo |
|---|---|---|
| `<header>` | `class="header"` | Elemento raiz da navbar |
| `<nav>` | `class="navbar"` | Container interno |
| `<div>` | `class="navbar-logo"` | Nome ou logo da marca |
| `<ul>` | `class="navbar-links"` | Lista de links (mín. 3, máx. 5) |
| `<li>` + `<a>` | `class="nav-link"` | Cada link âncora para sua seção (`href="#sobre"`, `href="#cards"`, etc.) |

**CSS obrigatório:** `.header`, `.navbar` (Flexbox, `justify-content: space-between`), `.navbar-logo`, `.navbar-links` (sem marcadores, em linha), `.nav-link` (sem sublinhado, com `:hover`).

---

### Seção 2 — Banner

**Elementos obrigatórios:**

| Elemento | Classe | Conteúdo |
|---|---|---|
| `<section>` | `id="banner"` + `class="banner"` | Container do banner |
| `<img>` | `class="banner-image"` | Imagem de fundo (URL do Unsplash) |
| `<div>` | `class="banner-overlay"` | Camada escura semitransparente |
| `<div>` | `class="banner-content"` | Agrupa título e subtítulo |
| `<h1>` | `class="banner-title"` | Título principal da página |
| `<p>` | `class="banner-subtitle"` | Subtítulo ou slogan |

**CSS obrigatório:** `.banner` (`position: relative`, altura mínima `300px`), `.banner-image` (`object-fit: cover`), `.banner-overlay` (`position: absolute`, `rgba(0,0,0,0.45)`), `.banner-content` (`position: absolute`, centralizado com `transform: translate(-50%, -50%)`), `.banner-title` (branco, `font-size` ≥ `2rem`), `.banner-subtitle` (cor clara).

---

### Seção 3 — Sobre

**Elementos obrigatórios:**

| Elemento | Classe | Conteúdo |
|---|---|---|
| `<section>` | `id="sobre"` + `class="sobre"` | Container da seção |
| `<h2>` | `class="sobre-titulo"` | Título da seção (ex.: "Quem somos", "Sobre o produto") |
| `<p>` | `class="sobre-texto"` | Parágrafo descritivo (texto real, não Lorem ipsum) |

**CSS obrigatório:** `.sobre` (padding confortável, fundo de cor diferente do banner), `.sobre-titulo`, `.sobre-texto` (largura máxima para não ocupar toda a tela em monitores grandes — sugestão: `max-width: 700px; margin: 0 auto`).

---

### Seção 4 — Cards

**Elementos obrigatórios:**

| Elemento | Classe | Conteúdo |
|---|---|---|
| `<section>` | `id="cards"` + `class="cards-section"` | Container da seção |
| `<h2>` | `class="cards-titulo"` | Título da seção (ex.: "Nossos Serviços", "Produtos") |
| `<div>` | `class="cards-grid"` | Grade de cards (mín. 3 cards) |
| `<div>` (×3 mín.) | `class="card"` | Card individual |
| `<h3>` | `class="card-titulo"` | Título do card |
| `<p>` | `class="card-descricao"` | Descrição do card |

**CSS obrigatório:** `.cards-grid` deve usar **Flexbox** (`flex-wrap: wrap`) **ou** **Grid** (`grid-template-columns: repeat(...)`) — escolha um e justifique no comentário do CSS. `.card` com fundo branco, cantos arredondados e sombra suave.

> **Dica:** Consulte [`tutorial/receitas/receitas.css`](https://github.com/Winnicius-Moura/tecinfo/blob/main/tutorial/receitas/receitas.css) para ver os dois modelos (Grid e Flexbox) comentados lado a lado.

---

### Seção 5 — Contato

**Elementos obrigatórios:**

| Elemento | Classe | Conteúdo |
|---|---|---|
| `<section>` | `id="contato"` + `class="contato"` | Container da seção |
| `<h2>` | `class="contato-titulo"` | Título (ex.: "Entre em contato") |
| `<p>` | `class="contato-descricao"` | Texto introdutório |
| `<div>` | `class="contato-info"` | Agrupa os dados de contato |
| `<p>` (×1 mín.) | `class="contato-item"` | Cada informação: e-mail, telefone, endereço, rede social etc. |

> **Observação:** Formulário HTML (`<form>`, `<input>`, `<button>`) é **opcional** — se quiser incluir, fique à vontade, mas não é obrigatório para esta entrega.

**CSS obrigatório:** `.contato` (padding, fundo diferente das seções vizinhas), `.contato-titulo`, `.contato-info` (layout em coluna ou linha, você decide).

---

### Seção 6 — Footer

**Elementos obrigatórios:**

| Elemento | Classe | Conteúdo |
|---|---|---|
| `<footer>` | `class="footer"` | Elemento raiz do rodapé |
| `<p>` | `class="footer-copy"` | Texto de copyright (ex.: `© 2026 NomeDaEmpresa`) |
| `<ul>` | `class="footer-links"` | Lista de links do rodapé (mín. 2) |
| `<li>` + `<a>` | `class="footer-link"` | Cada link do rodapé |

**CSS obrigatório:** `.footer` (fundo escuro ou diferenciado, padding, `text-align: center`), `.footer-links` (sem marcadores, em linha com Flexbox, centralizado), `.footer-link` (sem sublinhado, cor clara compatível com o fundo).

---

#### Regras de Negócio

| Regra | Detalhe |
|---|---|
| Mínimo de seções | A página deve ter **exatamente as 6 seções** especificadas: navbar, banner, sobre, cards, contato e footer. |
| CSS externo obrigatório | Nenhum `<style>` no HTML — todos os estilos devem estar no `style.css`. |
| Sem JavaScript obrigatório | JS não é exigido. Os links da navbar podem usar âncoras (`href="#sobre"`) para rolagem suave. |
| Texto real | Todas as seções devem ter texto real relacionado ao tema escolhido. Não use "Lorem ipsum". |
| Imagem real | O banner deve ter uma imagem real (URL do Unsplash ou outra fonte livre). |
| Cards mínimos | A `.cards-grid` deve ter **no mínimo 3** `.card`. |
| Tema livre | Empresa real, negócio fictício, portfólio pessoal ou modelo do Figma — escolha o que preferir. |
| Nomenclatura | As classes e IDs especificados neste ticket são **obrigatórios**. Você pode adicionar classes extras, mas não pode renomear as obrigatórias. |

---

#### Critérios de Aceite

**Seção 1 — Navbar**
- [ ] `<header class="header">` com `<nav class="navbar">` dentro.
- [ ] `.navbar-logo` com nome ou logo da marca.
- [ ] `.navbar-links` com no mínimo 3 links `<a class="nav-link">`.
- [ ] Layout Flexbox na navbar com logo à esquerda e links à direita.
- [ ] Efeito `:hover` nos links.

**Seção 2 — Banner**
- [ ] `<section id="banner" class="banner">` com imagem real.
- [ ] `.banner-overlay` cobrindo toda a área do banner.
- [ ] `.banner-content` centralizado vertical e horizontalmente com `transform`.
- [ ] Texto do banner legível sobre a imagem.

**Seção 3 — Sobre**
- [ ] `<section id="sobre" class="sobre">` com título e parágrafo reais.
- [ ] Texto com `max-width` para boa leitura em telas largas.

**Seção 4 — Cards**
- [ ] `<section id="cards" class="cards-section">` com no mínimo 3 cards.
- [ ] `.cards-grid` usando Flexbox ou Grid.
- [ ] Cada `.card` com `.card-titulo` e `.card-descricao`.

**Seção 5 — Contato**
- [ ] `<section id="contato" class="contato">` com dados de contato reais ou fictícios coerentes.
- [ ] No mínimo 1 `.contato-item` com informação de contato.

**Seção 6 — Footer**
- [ ] `<footer class="footer">` com `.footer-copy` e `.footer-links`.
- [ ] No mínimo 2 links no footer.

**Geral**
- [ ] O arquivo `index.html` referencia `style.css` externamente via `<link>`.
- [ ] Nenhum `<style>` no HTML.
- [ ] O código está em uma branch separada no GitHub dentro da pasta `projeto-final-seunome` (ver seção **Entrega**).

---

#### Entrega via GitHub

1. Crie uma branch com o nome `dev` ou `feature/projeto-final-[seu-nome]` (ex.: `dev`, `feature/projeto-final-carlos`).
2. Dentro dessa branch, crie uma pasta chamada `projeto-final-[seu-nome]` (ex.: `projeto-final-carlos`).
3. Coloque os arquivos `index.html` e `style.css` dentro dessa pasta.
4. **Não faça merge para a `main`** — a entrega é feita na branch separada.
5. Envie o link da branch ou do commit ao professor.

```bash
# Exemplo de fluxo Git
git checkout -b dev
mkdir projeto-final-carlos
# (coloque os arquivos index.html e style.css na pasta)
git add projeto-final-carlos/
git commit -m "feat: implementa projeto final - landing page"
git push origin dev
```

**Estrutura esperada no repositório:**
```
projeto-final-carlos/
  index.html
  style.css
```

> Se preferir uma branch com seu nome no lugar de `dev`, use `feature/projeto-final-[seu-nome]`. O importante é **não estar na `main`**.

---

#### DoD

- [ ] Arquivo `index.html` aberto diretamente no Chrome: todas as 6 seções visíveis sem quebras de layout.
- [ ] Navegação pela navbar: clicar em um link rola a página até a seção correta.
- [ ] DevTools aberto (F12): sem erros no console e sem falha no carregamento de imagens ou fontes externas.
- [ ] Cards exibidos em grade (Flexbox ou Grid) com no mínimo 3 itens.
- [ ] Footer visível no final da página com copyright e links.
- [ ] Branch criada no GitHub com a pasta `projeto-final-[seu-nome]` contendo `index.html` e `style.css`.
- [ ] Código revisado pelo Tech Lead (professor).

---

#### Recursos

| Recurso | Link / Caminho |
|---|---|
| Referência — Navbar | [tutorial/receitas/receitas.html](https://github.com/Winnicius-Moura/tecinfo/blob/main/tutorial/receitas/receitas.html) |
| Referência — Banner | [tutorial/receitas/receitas.html](https://github.com/Winnicius-Moura/tecinfo/blob/main/tutorial/receitas/receitas.html) |
| Referência — Cards (Flexbox/Grid) | [tutorial/receitas/receitas.css](https://github.com/Winnicius-Moura/tecinfo/blob/main/tutorial/receitas/receitas.css) |
| Referência — Layout completo | [tutorial/defaultPage/pages/defaultPage.html](https://github.com/Winnicius-Moura/tecinfo/blob/main/tutorial/defaultPage/pages/defaultPage.html) |
| Figma da disciplina | Link enviado pelo professor |
| Banco de imagens gratuitas | https://unsplash.com |
| Flexbox — guia visual | https://css-tricks.com/snippets/css/a-guide-to-flexbox/ |
| Grid — guia visual | https://css-tricks.com/snippets/css/complete-guide-grid/ |
| Google Fonts (opcional) | https://fonts.google.com |
| Devicons CDN (opcional) | https://devicon.dev |
