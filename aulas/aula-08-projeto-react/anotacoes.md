# Aula 08 — Projeto React

[← Voltar ao índice](../../README.md) · [Abrir material da aula](material-aula-08.pdf)

## Objetivos da aula

- Revisar fundamentos de JavaScript aplicados ao React.
- Entender JSX, componentes, props e composição.
- Compreender DOM, Virtual DOM e reconciliação.
- Renderizar listas com `key` e aplicar renderização condicional.

## Resumo

A aula inicia com revisão de JavaScript e avança para fundamentos de React: JSX, componentes, props, Virtual DOM, listas/keys e renderização condicional. A atividade final pede uma aplicação React usando todos esses conceitos.

## Links complementares

- Conceitos: https://github.com/deivisontakatu/aula-react
- Exemplo: https://github.com/deivisontakatu/projeto-react
- Aplicação: https://projeto-react-five-swart.vercel.app/

## Revisão JavaScript

### Variáveis e tipos

- `var`: escopo de função/global; `let`: escopo de bloco; `const`: constante.
- Tipos: String, Number, Boolean, Undefined, Null, Object, Array, Symbol, BigInt.
- `typeof` verifica o tipo.

```js
const nome = "João";
let idade = 20;
const estudante = true;
console.log(typeof nome);
```

### Operadores

- **Aritméticos:** `+ - * / % ** ++ --`
- **Comparação:** `== === != !== > < >= <=`
- **Lógicos:** `&& || !`
- **Atribuição:** `= += -= *= /= %=`

### Condicionais

```js
if (nota >= 9) console.log("Excelente");
else if (nota >= 7) console.log("Aprovado");
else console.log("Reprovado");
```

### Repetição e funções

- `for`, `while`, `do...while`, `break`, `continue`.
- Funções: declaração, parâmetros, retorno e arrow functions.

### Arrays e objetos

- Arrays: listas ordenadas; métodos como `map`, `filter`.
- Objetos: pares chave/valor; acesso por ponto/colchetes.

### DOM

DOM (Document Object Model) representa o documento HTML no navegador e permite que JavaScript consulte/modifique elementos.

```js
const botao = document.querySelector("#botao");
botao.addEventListener("click", () => {
  document.querySelector("#mensagem").textContent = "Olá!";
});
```

## JSX

JSX é uma extensão de sintaxe para JavaScript que permite escrever estruturas semelhantes a HTML dentro do JavaScript.

```jsx
const nome = "João";
const saudacao = <h1>Olá, {nome}!</h1>;
```

### Regras importantes

- `className` em vez de `class`; `htmlFor` em vez de `for`.
- Tags sem conteúdo devem ser fechadas (`<img />`).
- Componente deve retornar um elemento raiz ou Fragment.
- Expressões JavaScript vão entre `{}`.

## Componentes

Componentes são unidades independentes e reutilizáveis da interface. Em React, geralmente são funções que retornam elementos React.

```jsx
function Cabecalho() {
  return <h1>Catálogo React</h1>;
}

function App() {
  return (
    <main>
      <Cabecalho />
      <p>Explore os principais conceitos.</p>
    </main>
  );
}
```

### Árvore de componentes

```text
App
├── Cabecalho
├── BarraDePesquisa
├── ListaDeConceitos
│   ├── CardConceito
│   └── CardConceito
└── Rodape
```

## Props

Props (properties) são dados recebidos por um componente. Permitem passar informações do pai para o filho e reutilizar componentes com conteúdos diferentes.

```jsx
function CardConceito({ titulo, descricao }) {
  return (
    <article>
      <h2>{titulo}</h2>
      <p>{descricao}</p>
    </article>
  );
}

<CardConceito titulo="JSX" descricao="Sintaxe para interfaces." />
```

**Fluxo de dados:** pai organiza e fornece dados; filho recebe props e apresenta. Tipos comuns: strings, números, booleanos, arrays, objetos, funções e elementos React.

## DOM e Virtual DOM

- **DOM:** estrutura do documento no navegador; pode ser modificada por JS.
- **Virtual DOM:** representação da interface em memória usada pelo React para coordenar atualizações.

### Atualização da interface

1. **Mudança:** interação/atualização de dados.
2. **Renderização:** React calcula nova descrição da interface.
3. **Reconciliação:** compara nova descrição com a anterior.
4. **Atualização:** aplica alterações necessárias ao DOM.

**Reconciliação:** React identifica elementos pela estrutura, tipo, posição e `key` em listas.

## Listas e keys

Use `map()` para transformar arrays em elementos JSX. `key` identifica elementos irmãos em listas.

```jsx
const alunos = [
  { id: 101, nome: "Ana" },
  { id: 102, nome: "Bruno" },
];

<ul>
  {alunos.map((aluno) => (
    <li key={aluno.id}>{aluno.nome}</li>
  ))}
</ul>
```

- Prefira `id` estável como key.
- Com filtros, mantenha keys associadas aos mesmos itens.
- Ao atualizar listas em estado, produza novos arrays (não mutar diretamente).

## Renderização condicional

Exibe, oculta ou altera partes da interface conforme condição.

### `if` / retorno antecipado

```jsx
function MensagemAcesso({ autenticado }) {
  if (autenticado) return <p>Bem-vindo de volta!</p>;
  return <p>Entre para continuar.</p>;
}
```

### Ternário

```jsx
{carregando ? <p>Buscando...</p> : <p>Busca finalizada.</p>}
```

### Condições com dados

```jsx
if (resultados.length === 0) return <p>Nenhum resultado encontrado.</p>;
```

## Atividade

Desenvolver uma aplicação React que utilize todos os conceitos estudados na aula: JSX, componentes, props, Virtual DOM, listas e renderização condicional.

Entregas:

- Repositório público no GitHub.
- README com descrição, funcionalidades e conceitos utilizados.
- Deploy (Vercel).

## Checklist de revisão

- [ ] Sei usar JSX e expressões JS.
- [ ] Crio componentes funcionais reutilizáveis.
- [ ] Passo dados por props.
- [ ] Entendo DOM, Virtual DOM e reconciliação.
- [ ] Renderizo listas com `key` estável.
- [ ] Aplico renderização condicional.

## Referências

- SOUZA, Natan. *Bootstrap 4*. Casa do Código, 2018.
- MACHADO, Kheronn Khennedy. *Angular 11 e Firebase*. Casa do Código, 2021.
- EIS, Diego. *Guia Front-end*. Casa do Código, 2015.
- GONÇALVES, Edson. *Desenvolvendo aplicações Web com JSP...* Ciência Moderna, 2007.
- HARTCOPP, Patrícia Ferreira. *Métrica Web*. Contentus, 2020.
- NIEDERAUER, Juliano. *Desenvolvendo Websites com PHP*. Novatec, 2017.
- PREECE, J.; ROGERS, Y.; SHARP, H. *Design de Interação*. Bookman, 2013.
- SOUSA, Roque Fernando Marcos. *Canvas HTML 5*. Brasport, 2014.
