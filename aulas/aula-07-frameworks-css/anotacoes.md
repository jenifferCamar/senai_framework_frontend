# Aula 07 — Frameworks CSS

[← Voltar ao índice](../../README.md) · [Abrir material da aula](material-aula-07.pdf)

## Objetivos da aula

- Aplicar CSS externo e compreender propriedades básicas.
- Entender Box Model, Flexbox e responsividade.
- Conhecer frameworks CSS e a abordagem Utility-First do Tailwind.
- Utilizar classes do Tailwind para construir interfaces.

## Resumo

A aula cobre fundamentos de CSS (formas de aplicação, propriedades, Box Model, Flexbox, responsividade) e introduz frameworks CSS, com foco em Tailwind CSS e sua abordagem Utility-First.

## CSS (Cascading Style Sheets)

CSS define cores, fontes, margens, alinhamentos, larguras, alturas e elementos flutuantes, garantindo páginas organizadas e responsivas.

### Sintaxe

```css
seletor { propriedade: valor; }
```

- **Seletor:** indica em qual tag/elemento a regra será aplicada.
- **Propriedade:** atributo a ser modificado (ex.: `background-color`).
- **Valor:** configuração desejada (ex.: `#FF0000`).

## Formas de aplicação do CSS

| Forma | Como | Uso |
| --- | --- | --- |
| **Inline** | atributo `style` no elemento | testes/ajustes pontuais |
| **Interno** | tag `<style>` no HTML | estilo de uma única página |
| **Externo** | arquivo `.css` com `<link>` | recomendado para projetos |

```html
<link rel="stylesheet" href="estilos.css">
```

## Propriedades básicas

- `color`: cor do texto.
- `background-color`: cor de fundo.
- `font-family`: família da fonte.
- `font-size`: tamanho do texto.
- `margin`: espaço externo.
- `padding`: espaço interno.
- `border`: borda.
- `width` / `height`: dimensões.
- `display`: `block`, `inline`, `flex`.
- `position`: `static`, `relative`, `absolute`, `fixed`.
- `top/right/bottom/left`: posicionamento.
- `text-align`: alinhamento do texto.

### Class e ID

- **Classe:** reutilizável em múltiplos elementos (`.botao-primario`).
- **ID:** elemento único, âncora ou manipulação específica (`#cabecalho-principal`).

## Box Model

Descreve as caixas geradas pelos elementos HTML:

| Área | Função |
| --- | --- |
| **Content** | Texto e imagens |
| **Padding** | Espaço entre conteúdo e borda |
| **Border** | Linha que envolve padding e conteúdo |
| **Margin** | Espaço entre a borda e outros elementos |

**Por que aplicar:** controlar tamanho, criar espaçamento, evitar sobreposição, construir layouts previsíveis e facilitar adaptação a telas.

## Flexbox

Módulo de layout unidimensional para organizar itens em linhas ou colunas.

### Propriedades principais

- `flex-direction`: `row | column`
- `justify-content`: `flex-start`, `center`, `space-between`, `space-around`
- `align-items`: `flex-start`, `center`, `flex-end`
- `flex-wrap`: quebra de linha
- `gap`: espaçamento entre itens

## Layouts responsivos

Técnica de design que adapta o conteúdo para diferentes tamanhos de tela (celular, tablet, desktop). Melhora usabilidade e reduz necessidade de versões separadas por dispositivo.

## Frameworks CSS

Conjunto de recursos, padrões, classes e componentes que facilita a criação e padronização de interfaces web.

- **Layout:** grid, Flexbox, responsividade.
- **Estilos:** cores, espaços, tipografia.
- **Componentes:** botões, cards, navbar.

## Tailwind CSS

Framework CSS baseado no conceito **Utility-First**: pequenas classes com responsabilidade específica, combinadas para construir interfaces.

### O problema do CSS manual

No CSS manual, é preciso criar e manter regras para botões, cards, formulários, grid, espaçamentos e tipografia.

### Propósitos do Tailwind

- Reduzir tempo de desenvolvimento com classes utilitárias no HTML.
- Aumentar flexibilidade da interface.
- Facilitar customização (cores, espaçamentos, tipografia).
- Promover reutilização e consistência.
- Simplificar desenvolvimento responsivo (Mobile First).

### Exemplo Utility-First

```html
<button class="bg-blue-600 text-white px-6 py-3 rounded-lg">
  Enviar
</button>
```

| Classe | Função |
| --- | --- |
| `bg-blue-600` | cor de fundo |
| `text-white` | cor do texto |
| `px-6 py-3` | padding |
| `rounded-lg` | bordas arredondadas |

### Instalação/uso

- **Play CDN (testes):** `<script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>`
- **Tailwind CLI:** instalação via npm e integração ao build.
- **Integração com frameworks:** Next.js, Angular, Laravel, etc., com configuração específica.
- **Tailwind IntelliSense:** extensão com autocompletar, visualização de estilos e apoio ao desenvolvimento.

### Classes

Cada classe representa uma regra/conjunto específico de estilos, combinada no atributo `class`. Referência: https://tailwind.build/classes

## Atividades

### Atividade 01 — Box Model e Flexbox

1. Criar projeto com `index.html` e `style.css`, incluindo CSS externo via `<link>`.
2. Adicionar 20 elementos e atribuir valores em `content`, `padding`, `border` e `margin`.
3. Adicionar 20 propriedades/configurações de Flexbox para organizar elementos de forma responsiva.

### Atividade 02 — Tailwind CSS

1. Criar projeto usando pelo menos 30 classes diferentes do Tailwind CSS.
2. Usar classes para cores, tipografia, espaçamentos, dimensões, bordas, posicionamento, Flexbox, grid e responsividade.
3. Organizar entrega em repositório e documentar em Markdown com prints do código, aplicação funcionando, lista de classes com funções e link do projeto.

## Checklist de revisão

- [ ] Sei aplicar CSS externo, interno e inline.
- [ ] Entendo Box Model (content, padding, border, margin).
- [ ] Sei usar propriedades principais de Flexbox.
- [ ] Entendo responsividade e Utility-First.
- [ ] Sei usar classes básicas do Tailwind.

## Referências

- SOUZA, Natan. *Bootstrap 4*. Casa do Código, 2018.
- MACHADO, Kheronn Khennedy. *Angular 11 e Firebase*. Casa do Código, 2021.
- EIS, Diego. *Guia Front-end*. Casa do Código, 2015.
- GONÇALVES, Edson. *Desenvolvendo aplicações Web com JSP...* Ciência Moderna, 2007.
- HARTCOPP, Patrícia Ferreira. *Métrica Web*. Contentus, 2020.
- NIEDERAUER, Juliano. *Desenvolvendo Websites com PHP*. Novatec, 2017.
- PREECE, J.; ROGERS, Y.; SHARP, H. *Design de Interação*. Bookman, 2013.
- SOUSA, Roque Fernando Marcos. *Canvas HTML 5*. Brasport, 2014.
