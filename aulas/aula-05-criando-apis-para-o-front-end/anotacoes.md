# Aula 05 — Criando APIs para o front-end

[← Voltar ao índice](../../README.md) · [Abrir material da aula](material-aula-05.pdf)

## Objetivos da aula

- Revisar conceitos de API, HTTP, endpoint e JSON.
- Criar uma API REST com Express aplicando CRUD.
- Publicar backend no Render e conectar com front-end.
- Documentar e testar APIs com Postman.

## Resumo

A aula evolui da API simples para uma API CRUD de notas com Express.js, armazenamento em arquivo JSON, rotas REST, deploy no Render e consumo por front-end React. Também aborda documentação/testes de API com Postman.

## Revisão: conceitos base

### Métodos HTTP

| Método | Finalidade | Característica |
| --- | --- | --- |
| `GET` | Recuperar informações | Seguro, idempotente |
| `POST` | Criar novo recurso | Não idempotente |
| `PUT` | Substituir completamente recurso | Atualização completa |
| `PATCH` | Atualizar parcialmente recurso | Atualização parcial |
| `DELETE` | Remover recurso | Idempotente |

### Endpoint

URL específica que fornece acesso a recurso/funcionalidade da API. Ex.: `GET /usuarios`, `POST /usuarios`.

### JSON

Formato leve de troca de dados baseado em objetos (nome/valor) e arrays (listas ordenadas).

### Backend e web service

- **Servidor backend:** processa requisições, gerencia dados e fornece respostas; armazena/recupera dados, executa regras de negócio e fornece APIs.
- **Web service:** serviço acessível via HTTP/HTTPS para comunicação padronizada entre sistemas heterogêneos.

## Criando uma API REST com Express

### Preparação

```bash
npm install express
npm install cors express
```

```js
const express = require("express");
const cors = require("cors");
const app = express();

app.use(cors());
app.use(express.json());

app.get("/data-hora", (req, res) => {
  res.json({ dataHora: new Date().toISOString() });
});

app.listen(process.env.PORT || 3000);
```

- **CORS:** controla acesso entre domínios diferentes no navegador.
- **Express:** simplifica rotas, middlewares e criação de APIs/servidores.

## Projeto: API de notas (CRUD)

A evolução do projeto transforma a API de data/hora em uma aplicação de notas com CRUD (Create, Read, Update, Delete), usando JSON como armazenamento e `server.js` com Express.

### Rotas CRUD

| Operação | Método | Rota | Descrição |
| --- | --- | --- | --- |
| Listar | `GET` | `/api/notes` | Retorna todas as notas |
| Criar | `POST` | `/api/notes` | Cria nota (exige `titulo` e `texto`) |
| Obter por ID | `GET` | `/api/notes/:id` | Retorna nota específica |
| Atualizar | `PUT` | `/api/notes/:id` | Atualiza nota (exige `titulo` e `texto`) |
| Excluir | `DELETE` | `/api/notes/:id` | Remove nota; retorna 204 |

### Passos de implementação

1. Criar pasta `projeto-notas` e abrir no VS Code.
2. Instalar dependências: `npm install express`, `npm install body-parser`.
3. Criar `server.js` com rotas CRUD.
4. Criar `data.json` com notas iniciais.
5. Executar: `node server.js`.
6. Criar front-end React consumindo a API.
7. Publicar back-end no Render.
8. Substituir URL local pela URL do Render no React.
9. Publicar front-end na Vercel.

### Exemplo de `data.json`

```json
[
  {
    "id": "1",
    "titulo": "Lembretes",
    "texto": "Comprar leite e pão",
    "criadoEm": "2026-04-28T10:00:00Z"
  }
]
```

## Deploy no Render

1. Commit do projeto no GitHub.
2. Criar conta no [Render](https://dashboard.render.com/).
3. Criar Web Service conectado ao repositório.
4. Build Command: `node` / Start Command: `node api.js` (ou `node server.js`, conforme projeto).
5. Testar URL `*.onrender.com`.

## Documentando uma API com Postman

APIs devem ter documentação técnica descrevendo endpoints, métodos HTTP, parâmetros, formatos de resposta e exemplos.

**Postman:** ferramenta para criar, testar, documentar e monitorar requisições HTTP.

- Coleções de requisições para organização e compartilhamento.
- Variáveis de ambiente, scripts pré-request e testes automatizados.
- Documentação automática e integração CI/CD com Newman.
- Recursos avançados: Mock Servers, monitoramento, GraphQL, WebSockets, OAuth 2.0.

## Atividades

### Atividade 01 — Atualização do repositório

- Atualizar o repositório da disciplina com arquivos e alterações finais.
- Verificar envio correto e enviar link pelo formulário indicado na aula.

### Atividade 02 — CRUD com Express, Render, React e Postman

1. Realizar deploy do back-end no Render.
2. Construir front-end que consuma as rotas CRUD (criar, visualizar, editar, excluir notas).
3. Organizar documento com prints do código, aplicação funcionando, link do GitHub e deploy na Vercel.
4. Criar coleção no Postman documentando as quatro operações CRUD, com parâmetros e códigos de resposta.
5. Enviar documento/plataforma conforme orientação do professor (Canva).

**Referências de exemplo:**

- https://github.com/deivisontakatu/exemplo-api-backend
- https://github.com/deivisontakatu/exemplo-api-frontend

## Questões para refletir

- Quais são os riscos de segurança desse projeto e como mitigá-los?
- Usar arquivo JSON (`data.json`) é boa prática em produção? Vantagens e desvantagens.
- Quais limitações um servidor baseado em JSON teria com 10.000 registros?
- Por que concentrar tudo em `server.js` é problemático e como organizar melhor?

## Checklist de revisão

- [ ] Entendo CRUD e métodos HTTP correspondentes.
- [ ] Consigo criar rotas Express com CORS e JSON.
- [ ] Sei publicar API no Render e conectar ao front-end.
- [ ] Sei documentar endpoints no Postman.
- [ ] Entendo limitações de persistência em arquivo JSON.

## Referências

- SOUZA, Natan. *Bootstrap 4*. Casa do Código, 2018.
- MACHADO, Kheronn Khennedy. *Angular 11 e Firebase*. Casa do Código, 2021.
- EIS, Diego. *Guia Front-end*. Casa do Código, 2015.
- GONÇALVES, Edson. *Desenvolvendo aplicações Web com JSP...* Ciência Moderna, 2007.
- HARTCOPP, Patrícia Ferreira. *Métrica Web*. Contentus, 2020.
- NIEDERAUER, Juliano. *Desenvolvendo Websites com PHP*. Novatec, 2017.
- PREECE, J.; ROGERS, Y.; SHARP, H. *Design de Interação*. Bookman, 2013.
- SOUSA, Roque Fernando Marcos. *Canvas HTML 5*. Brasport, 2014.
