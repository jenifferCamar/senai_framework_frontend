# Aula 09 — Projeto React 02

[← Voltar ao índice](../../README.md) · [Abrir material da aula](material-aula-09.pdf)

## Objetivos da aula

- Gerenciar estado com `useState`.
- Trabalhar com formulários e campos controlados.
- Usar `useEffect` para sincronização com sistemas externos.
- Consumir APIs e organizar navegação com React Router.

## Resumo

A aula dá continuidade ao React, abordando estado, eventos, formulários controlados, efeitos colaterais, consumo de APIs e roteamento com React Router. A atividade pede uma aplicação integrando esses conceitos.

## Links complementares

- Conceitos: https://github.com/deivisontakatu/aula-react
- Exemplo: https://github.com/deivisontakatu/projeto-react
- Aplicação: https://projeto-react-five-swart.vercel.app/

## State e useState

**State** é informação que o componente guarda e que pode mudar durante o uso. Quando o estado muda, o React renderiza novamente o componente.

### Por que variável comum não basta?

Variáveis comuns não disparam nova renderização e são recriadas a cada execução do componente.

### useState

Hook que permite guardar informações mutáveis. Retorna `[valor, setValor]`.

```jsx
import { useState } from "react";

function Contador() {
  const [contador, setContador] = useState(0);
  return (
    <section>
      <p>Valor: {contador}</p>
      <button onClick={() => setContador(contador + 1)}>Incrementar</button>
    </section>
  );
}
```

## Formulários

Formulários permitem que o usuário informe dados para a aplicação. Em React, usam campos HTML, eventos e estado.

### Campos controlados

O valor do campo é controlado pelo estado do React.

```jsx
const [nome, setNome] = useState("");

<input
  value={nome}
  onChange={(e) => setNome(e.target.value)}
/>
```

- `onChange` detecta digitação.
- `e.target.value` obtém o texto.
- `setNome(...)` atualiza o estado.

### Envio do formulário

```jsx
function enviar(e) {
  e.preventDefault();
  alert("Enviado com sucesso!");
}

<form onSubmit={enviar}>
  <button type="submit">Enviar</button>
</form>
```

`preventDefault()` impede o recarregamento automático da página.

## useEffect

Efeitos permitem executar ações fora da renderização, sincronizando com sistemas externos: título da aba, timers, eventos, APIs etc.

```jsx
useEffect(() => {
  document.title = "Aula React";
}, []);
```

- **Função de efeito:** executada após renderização conforme dependências.
- **Array de dependências:** controla quando o efeito roda. `[]` executa na montagem; `[dep]` quando `dep` muda.
- **Limpeza:** retornar função para liberar recursos (listeners, timers, assinaturas).

```jsx
useEffect(() => {
  window.addEventListener("resize", atualizar);
  return () => {
    window.removeEventListener("resize", atualizar);
  };
}, []);
```

## Consumo de APIs

APIs permitem comunicação entre sistemas. No front-end, `fetch()` realiza requisições HTTP.

```jsx
useEffect(() => {
  async function carregar() {
    try {
      const resposta = await fetch("/api/itens");
      if (!resposta.ok) throw new Error("Erro HTTP");
      const dados = await resposta.json();
      setItens(dados);
    } catch (erro) {
      setErro(erro.message);
    }
  }
  carregar();
}, []);
```

### Envio com POST

```js
await fetch("/api/notes", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ titulo, texto }),
});
```

Boas práticas: tratar erros de rede, verificar status HTTP e representar estados de carregamento/erro/vazio.

## React Router

Biblioteca para organizar navegação em aplicações React, associando URLs a componentes sem recarregar todo o documento.

### Conceitos

- **Rota:** regra que associa caminho a interface.
- **URL:** endereço da página atual.
- **Link:** navegação entre rotas.
- **Parâmetro:** parte variável do caminho (`/conceitos/:id`).
- **Rota aninhada:** rota dentro de estrutura pai.

### Configuração básica

```jsx
import { BrowserRouter, Routes, Route, Link } from "react-router-dom";

<BrowserRouter>
  <nav>
    <Link to="/">Início</Link>
    <Link to="/sobre">Sobre</Link>
  </nav>
  <Routes>
    <Route path="/" element={<Inicio />} />
    <Route path="/sobre" element={<Sobre />} />
  </Routes>
</BrowserRouter>
```

### Parâmetros de rota

```jsx
import { useParams } from "react-router-dom";

const { id } = useParams();
```

## Atividade

Desenvolver uma aplicação React que utilize todos os conceitos estudados nesta aula: State e `useState`, Formulários, `useEffect`, Consumo de APIs e React Router.

Entregas:

- Repositório público no GitHub.
- README com descrição, funcionalidades e conceitos utilizados.
- Deploy (Vercel).

## Checklist de revisão

- [ ] Uso `useState` sem mutação direta.
- [ ] Formulários são controlados e usam `preventDefault`.
- [ ] `useEffect` tem dependências corretas e limpeza quando necessário.
- [ ] Requisições tratam loading/erro/sucesso.
- [ ] Rotas estão configuradas com React Router.

## Referências

- SOUZA, Natan. *Bootstrap 4*. Casa do Código, 2018.
- MACHADO, Kheronn Khennedy. *Angular 11 e Firebase*. Casa do Código, 2021.
- EIS, Diego. *Guia Front-end*. Casa do Código, 2015.
- GONÇALVES, Edson. *Desenvolvendo aplicações Web com JSP...* Ciência Moderna, 2007.
- HARTCOPP, Patrícia Ferreira. *Métrica Web*. Contentus, 2020.
- NIEDERAUER, Juliano. *Desenvolvendo Websites com PHP*. Novatec, 2017.
- PREECE, J.; ROGERS, Y.; SHARP, H. *Design de Interação*. Bookman, 2013.
- SOUSA, Roque Fernando Marcos. *Canvas HTML 5*. Brasport, 2014.
