# Aula 04 — Consumo de APIs no front-end

[← Voltar ao índice](../../README.md) · [Abrir material da aula](material-aula-04.pdf)

## Objetivos da aula

- Entender API, REST, HTTP, endpoint e JSON.
- Compreender o fluxo de uma requisição entre front-end e servidor.
- Criar e publicar uma API simples com Express e Render.
- Consumir uma API no front-end.

## Resumo

A aula apresenta como o front-end se comunica com serviços por HTTP/REST, usando JSON como formato de troca. Também mostra a criação de uma API com Node.js/Express, deploy no Render e consumo por uma aplicação front-end.

## API (Application Programming Interface)

Uma API é um conjunto de protocolos, rotinas e ferramentas para construção de software. Define como diferentes componentes de software devem interagir, permitindo que sistemas distintos se comuniquem.

### REST

REST (Representational State Transfer) é um estilo arquitetural para sistemas distribuídos na web. Princípios:

- Comunicação cliente-servidor sem estado (stateless).
- Uso padrão de métodos HTTP.
- Recursos identificados por URIs.
- Representações de dados (como JSON).

## Protocolo HTTP

HTTP (Hypertext Transfer Protocol) estabelece regras para troca de informações entre clientes (navegadores) e servidores.

- **Modelo cliente-servidor:** navegador faz requisições a servidores web.
- **Stateless:** cada requisição é independente.
- **Baseado em texto:** mensagens legíveis.

### Métodos HTTP

| Método | Finalidade | Características |
| --- | --- | --- |
| `GET` | Recuperar informações | Seguro, idempotente |
| `POST` | Criar novos recursos | Não idempotente |
| `PUT` | Substituir completamente um recurso | Atualização completa |
| `PATCH` | Atualizar parcialmente um recurso | Atualização parcial |
| `DELETE` | Remover um recurso | Idempotente |

## Fluxo de uma requisição na prática

1. **Navegador/Front-end:** usuário acessa a página ou clica em um botão.
2. **Requisição HTTP:** navegador envia requisição (GET, POST, PUT, DELETE).
3. **Servidor Express.js:** backend recebe, identifica rota e executa lógica.
4. **Banco de dados/API externa:** busca, grava ou atualiza informações.
5. **Resposta JSON:** servidor retorna dados em JSON.
6. **Atualização da tela:** front-end recebe resposta e exibe dados/mensagens.

## Endpoint

Endpoint é uma URL específica que fornece acesso a um recurso ou funcionalidade em uma API. Representa o ponto de comunicação entre cliente e servidor.

Exemplo:

```text
GET  /usuarios      -> lista usuários
POST /usuarios      -> adiciona usuário
```

## Repositórios de APIs públicas

Catálogos de APIs públicas ajudam a estudar e integrar dados reais em aplicações. Exemplo: [Free Public APIs](https://www.freepublicapis.com/).

## JSON (JavaScript Object Notation)

Formato leve de troca de dados:

- fácil para humanos ler/escrever;
- fácil para máquinas parsear/gerar.

Estruturas:

- objetos: pares nome/valor;
- arrays: listas ordenadas de valores.

```json
{
  "nome": "Ana",
  "ativo": true,
  "interesses": ["web", "javascript"]
}
```

## Servidor backend e web service

- **Servidor backend:** processa requisições, gerencia dados e fornece respostas para clientes. Funções: armazenar/recuperar dados, executar regras de negócio, fornecer APIs.
- **Web service:** serviço acessível via web (HTTP/HTTPS) que permite comunicação padronizada entre sistemas heterogêneos.

## Criando uma API REST com Express

### Preparação

```bash
npm install express
npm install cors express
```

- **Express:** framework minimalista para Node.js; facilita servidores, rotas e middlewares.
- **CORS:** mecanismo de segurança que controla acesso entre domínios diferentes no navegador.

### Exemplo `api.js`

```js
const express = require("express");
const cors = require("cors");

const app = express();
const port = process.env.PORT || 3000;

app.use(cors());
app.use(express.json());

app.get("/data-hora", (request, response) => {
  response.json({ dataHora: new Date().toISOString() });
});

app.listen(port, () => {
  console.log(`API executando na porta ${port}`);
});
```

```bash
node api.js
```

### Quando usar Express.js

- APIs REST eficientes, integração com bancos de dados e backends escaláveis.
- Páginas com templates e middlewares (autenticação, logs, erros).
- Prototipagem rápida.
- Evitar para tempo real pesado (preferir WebSockets) ou processamento pesado (workers).

## Render para deploy

Render é uma plataforma de hospedagem em nuvem com integração Git, deploy contínuo, SSL e suporte a Node.js/Python.

Passos básicos:

1. Commit do projeto no GitHub.
2. Criar conta em [dashboard.render.com](https://dashboard.render.com).
3. Criar novo **Web Service** e conectar o repositório.
4. Build Command: `node` / Start Command: `node api.js`.
5. Deploy e teste na URL `*.onrender.com`.

## Atividades

### Atividade 01 — Pesquisa de APIs no GitHub

- Pesquisar 10 projetos no GitHub que utilizem algum tipo de API.
- Clonar e analisar: framework utilizado e APIs consumidas.
- Criar arquivo Markdown com tabela detalhando projetos e informações.

### Atividade 02 — API de data e hora

1. Criar uma API com Express, definindo rota de consulta de data e hora.
2. Fazer deploy no Render, conectando ao repositório.
3. Desenvolver aplicação frontend que consuma essa API e apresente data e hora na tela.
4. Usar outro repositório para separar API e front-end.
5. Organizar documento com prints do código, aplicação funcionando, painéis Render/Vercel e links dos repositórios.

## Checklist de revisão

- [ ] Sei diferenciar API, REST, endpoint e web service.
- [ ] Conheço métodos HTTP e suas características.
- [ ] Entendo JSON e o fluxo de requisição.
- [ ] Consigo criar uma API Express com CORS.
- [ ] Sei publicar no Render e consumir no front-end.

## Referências

- SOUZA, Natan. *Bootstrap 4*. Casa do Código, 2018.
- MACHADO, Kheronn Khennedy. *Angular 11 e Firebase*. Casa do Código, 2021.
- EIS, Diego. *Guia Front-end*. Casa do Código, 2015.
- GONÇALVES, Edson. *Desenvolvendo aplicações Web com JSP...* Ciência Moderna, 2007.
- HARTCOPP, Patrícia Ferreira. *Métrica Web*. Contentus, 2020.
- NIEDERAUER, Juliano. *Desenvolvendo Websites com PHP*. Novatec, 2017.
- PREECE, J.; ROGERS, Y.; SHARP, H. *Design de Interação*. Bookman, 2013.
- SOUSA, Roque Fernando Marcos. *Canvas HTML 5*. Brasport, 2014.
