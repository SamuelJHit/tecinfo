# Banner TecInfo (18/05/2026)

> **Contexto da atividade:** Nesta atividade você irá criar um banner hero — aquela faixa larga no topo de uma página que combina uma imagem de fundo com um texto sobreposto. É um componente muito comum em sites reais e é uma ótima oportunidade para praticar posicionamento CSS com `position: relative` e `position: absolute`. O arquivo deve ser entregue em uma branch separada no GitHub.

---

### [Feature] — Banner — Implementar banner hero em HTML e CSS

#### Contexto (User Story)

Como estudante de front-end,  
Eu quero implementar um banner hero com imagem de fundo e texto sobreposto em HTML e CSS,  
Para praticar posicionamento CSS e criar um componente visual presente em praticamente todos os sites modernos.

---

#### Design de Referência

O banner ocupa toda a largura da tela e tem uma altura fixa. Sobre a imagem aparece um texto centralizado (título e subtítulo), legível graças a uma camada escura semitransparente sobreposta à imagem.

```
+----------------------------------------------------------+
|                                                          |
|   [imagem de fundo cobrindo toda a área]                 |
|                                                          |
|              Título Principal do Banner                  |
|         Um subtítulo descritivo bem curto aqui           |
|                                                          |
+----------------------------------------------------------+
```

> **Referência de código:** Consulte o arquivo [`tutorial/receitas/receitas.html`](https://github.com/Winnicius-Moura/tecinfo/blob/main/tutorial/receitas/receitas.html) no repositório da disciplina para ver o padrão de banner com `position: relative` e `position: absolute` que foi demonstrado em sala de aula.

---

#### Especificação Técnica

O arquivo deve se chamar `banner.html` e conter o **HTML do componente** junto com os **estilos CSS** dentro de uma tag `<style>` no `<head>`.

**Estrutura HTML — elementos obrigatórios e ordem:**

| Ordem | Elemento | Classe / Atributo | Conteúdo |
|---|---|---|---|
| 1 | `<div>` | `class="banner"` | Container raiz do banner |
| 2 | `<img>` | `class="banner-image"` | Imagem de fundo do banner |
| 3 | `<div>` | `class="banner-overlay"` | Camada escura semitransparente sobre a imagem |
| 4 | `<div>` | `class="banner-content"` | Agrupa o texto centralizado |
| 5 | `<h1>` | `class="banner-title"` | Título principal do banner |
| 6 | `<p>` | `class="banner-subtitle"` | Subtítulo ou descrição breve |

**Fonte da imagem:** Use qualquer imagem do Unsplash. Escolha uma que faça sentido com o seu tema (pode ser natureza, tecnologia, culinária, esportes — tema livre). Copie a URL diretamente do Unsplash no atributo `src`.

**Estilos CSS — comportamento visual esperado:**

**`.banner`**
O container do banner usa `position: relative` para que os elementos filhos posicionados absolutamente se ancorem nele. A largura é `100%` e a altura deve ser `300px`.

**`.banner-image`**
A imagem ocupa toda a área do banner: `width: 100%`, `height: 100%` e `object-fit: cover` para não distorcer. Use `display: block` para remover o espaço padrão abaixo de imagens inline.

**`.banner-overlay`**
Camada semitransparente preta posicionada sobre a imagem para garantir que o texto seja legível. Ela deve cobrir toda a área do banner: use `position: absolute`, `top: 0`, `left: 0`, `width: 100%`, `height: 100%`. A cor de fundo deve ser `rgba(0, 0, 0, 0.45)`.

**`.banner-content`**
Container do texto, posicionado absolutamente no centro exato do banner. Use `position: absolute`, `top: 50%`, `left: 50%` e `transform: translate(-50%, -50%)` para centralizar. Alinhe o texto ao centro com `text-align: center`.

**`.banner-title`**
Título grande e em branco. Use `font-size` de pelo menos `2rem`, `color: white`, `font-weight: bold` e `text-shadow` para legibilidade extra: `2px 2px 6px rgba(0,0,0,0.6)`.

**`.banner-subtitle`**
Subtítulo menor abaixo do título. Use `color: #f0f0f0`, `font-size: 1rem` e `margin-top: 0.5rem`.

> A tag `<style>` deve ser posicionada dentro do `<head>`.

---

#### Regras de Negócio

| Regra | Detalhe |
|---|---|
| Imagem obrigatória | O banner deve ter uma `<img class="banner-image">` com uma URL real (Unsplash ou outra fonte livre). |
| Overlay obrigatório | A `<div class="banner-overlay">` é obrigatória para garantir contraste e legibilidade do texto. |
| Texto real | O `<h1>` e o `<p>` devem conter texto real, não "Lorem ipsum". Escreva algo relacionado ao tema da imagem escolhida. |
| Tema livre | A escolha da imagem, título e subtítulo é completamente livre. |

---

#### Critérios de Aceite

- [ ] O arquivo se chama exatamente `banner.html`.
- [ ] Existe `<div class="banner">` como container raiz.
- [ ] Existe `<img class="banner-image">` com `src` apontando para uma URL real.
- [ ] Existe `<div class="banner-overlay">` com `position: absolute` cobrindo toda a área.
- [ ] Existe `<div class="banner-content">` centralizada com `position: absolute` + `transform`.
- [ ] Existe `<h1 class="banner-title">` com texto real e cor branca.
- [ ] Existe `<p class="banner-subtitle">` com texto real.
- [ ] A `<style>` está no `<head>` e contém os seletores: `.banner`, `.banner-image`, `.banner-overlay`, `.banner-content`, `.banner-title`, `.banner-subtitle`.
- [ ] Ao abrir no navegador, o texto aparece nitidamente sobre a imagem, centralizado vertical e horizontalmente.
- [ ] O código está em uma branch separada no GitHub (ver seção **Entrega**).

---

#### Entrega via GitHub

1. Crie uma branch com o nome `feature/banner-[seu-nome]` (ex.: `feature/banner-maria`).
2. Faça o commit do arquivo `banner.html` nessa branch.
3. **Não faça merge** para a `main` — a entrega é feita na branch separada.
4. Envie o link da branch ou do commit ao professor.

```bash
# Exemplo de fluxo Git
git checkout -b feature/banner-maria
git add banner.html
git commit -m "feat: implementa banner hero"
git push origin feature/banner-maria
```

---

#### DoD

- [ ] Arquivo aberto diretamente no Chrome: banner com imagem, overlay e texto centralizado visíveis.
- [ ] DevTools aberto (F12): sem erros no console e sem falha no carregamento da imagem.
- [ ] Texto legível sobre a imagem em diferentes tamanhos de tela.
- [ ] Branch criada no GitHub com o arquivo commitado.
- [ ] Código revisado pelo Tech Lead (professor).

---

#### Recursos

| Recurso | Link / Caminho |
|---|---|
| Exemplo de banner em sala | [tutorial/receitas/receitas.html](https://github.com/Winnicius-Moura/tecinfo/blob/main/tutorial/receitas/receitas.html) (bloco do banner com `position`) |
| Banco de imagens gratuitas | https://unsplash.com |
| Explicação sobre position | https://developer.mozilla.org/pt-BR/docs/Web/CSS/position |
| Flexbox — guia visual | https://css-tricks.com/snippets/css/a-guide-to-flexbox/ |
