# Aula 03 — Projetos com frameworks front-end

[← Voltar ao índice](../../README.md) · [Abrir material da aula](material-aula-03.pdf)

## Objetivos da aula

- Entender o que são frameworks front-end e por que utilizá-los.
- Diferenciar framework e biblioteca.
- Comparar React, Angular, Vue e Next.js.
- Criar projetos com diferentes tecnologias e compreender suas estruturas.
- Importar/adaptar projetos existentes e versionar no GitHub.

## Resumo

A aula compara frameworks front-end, mostra suas características comuns (componentização, reatividade, rotas, build, integração com APIs) e apresenta a criação de projetos em React, Angular, Vue e Next.js. A atividade propõe desenvolver o mesmo tema nas quatro tecnologias e comparar os resultados.

## Introdução aos frameworks front-end

Um framework front-end é um conjunto de ferramentas, bibliotecas e convenções que padronizam o desenvolvimento de interfaces web. Fornece estrutura pré-definida, acelerando a criação de aplicações complexas.

| Sem framework | Com framework |
| --- | --- |
| Código manual, difícil manutenção, repetição | Componentes reutilizáveis, estado gerenciado, atualizações eficientes |

## Framework × biblioteca

| Framework | Biblioteca |
| --- | --- |
| Controla o fluxo (inversão de controle) | Você controla quando chamar |
| Exige estrutura definida | Flexível, sem imposições |
| Ex.: Angular, Vue | Ex.: React, jQuery |

- **Biblioteca:** você chama `ReactDOM.render()` quando quiser.
- **Framework:** Angular decide quando renderizar componentes.

## Por que utilizar um framework?

- **Produtividade:** soluções prontas para roteamento, estado e renderização.
- **Boas práticas:** código organizado em componentes e padrões reconhecidos.
- **Manutenção:** Virtual DOM (React), Change Detection (Angular) e otimizações internas.
- **Comunidade e suporte:** documentação, plugins e soluções para problemas comuns.

## Características comuns

- **Estrutura organizada:** separação de HTML/CSS/JS e componentização.
- **Componentização:** componentes independentes e reutilizáveis.
- **Programação reativa:** UI atualizada automaticamente quando o estado muda.
- **Build e bundling:** minificação, transpilação e combinação de arquivos.
- **Sistema de rotas:** SPAs com navegação suave.
- **Integração com APIs:** chamadas assíncronas e sincronização de dados.
- **Documentação e comunidade:** tutoriais, plugins e suporte.
- **Padrões de design e acessibilidade:** componentes com boas práticas.
- **Suporte a testes:** testes unitários e de integração.

## Comparação entre tecnologias

| Tecnologia | Tipo | Destaques | Conhecimentos úteis |
| --- | --- | --- | --- |
| **React** | Biblioteca | JSX, componentes, hooks, Virtual DOM, ecossistema flexível | HTML e JavaScript |
| **Angular** | Framework completo | TypeScript, CLI, roteamento, HTTP client, DI, MVC | TypeScript e POO |
| **Vue** | Framework progressivo | Reatividade, SFC, adoção gradual, curva suave | JavaScript/TypeScript |
| **Next.js** | Framework baseado em React | Rotas por arquivos, SSR, Server Components, otimizações, full-stack | React |

A escolha depende de complexidade, curva de aprendizado, desempenho, suporte da comunidade e necessidades do projeto.

## React

Biblioteca do Facebook (2013) para interfaces dinâmicas e eficientes. Baseada em componentes e Virtual DOM.

### Conceitos fundamentais

- **JSX:** usa `{}` para expressões JS, `className` em vez de `class`, tags fechadas (`<img />`).
- **useState:** gerencia estado em componentes funcionais.
- **useEffect:** lida com efeitos colaterais (ex.: chamadas de API).
- **Virtual DOM:** cópia em memória do DOM; React compara e aplica apenas diferenças.
- **Context API:** estados menores/compartilhados; **Redux:** estados globais complexos.

## Angular

Framework completo do Google, com TypeScript nativo.

### Destaques

- Roteamento, HTTP client, injeção de dependência.
- Arquitetura com componentes, módulos e serviços.
- Data binding: `[(ngModel)]`, `{{ }}`.
- Angular CLI para geração e build.

### Criação

```bash
npm install -g @angular/cli
ng new meu-app-angular
cd meu-app-angular
code .
ng serve
```

### Estrutura

- `node_modules/`: dependências.
- `public/`: arquivos estáticos.
- `src/`: código-fonte (componentes, serviços, módulos).
- `angular.json`: configuração do workspace/build.
- `tsconfig*.json`: configurações TypeScript.
- `src/app/`: componentes principais; `main.ts`: inicializa a aplicação.

## Vue

Framework progressivo, com reatividade automática e Single-File Components (`.vue`).

### Criação

```bash
npm create vue@latest
cd meu-projeto-vue
npm install
code .
npm run dev
```

### Estrutura

- `src/components/`: componentes reutilizáveis.
- `src/assets/`: arquivos processados pelo Vite.
- `App.vue`: componente raiz.
- `main.js`: monta a aplicação.
- `index.html`: ponto de montagem da SPA.
- `vite.config.js`: configuração do Vite.

## Next.js

Framework baseado em React com recursos full-stack.

### Destaques

- Roteamento baseado em arquivos.
- Renderização no servidor (SSR) e Server Components.
- Otimização de imagens e fontes.
- Layouts, APIs e recursos de backend.

### Criação

```bash
npx create-next-app@latest meu-projeto
cd meu-projeto
code .
npm run dev
```

Com App Router, a pasta `app/` concentra páginas/layouts; `page.js` define páginas e as pastas determinam rotas.

## Importando projetos

Projetos open source/templates aceleram o início e mostram boas práticas. Fontes: GitHub, Vercel Templates, CodeSandbox.

Antes de reutilizar:

1. Verificar a licença.
2. Ler a documentação.
3. Identificar framework e versão.
4. Instalar dependências.
5. Executar e compreender o código.
6. Adaptar e registrar a origem.

```bash
git clone <url>
```

## Atividade

Desenvolver, em grupo, quatro projetos Web sobre o mesmo tema, usando React, Vue, Angular e Next.js. Cada projeto deve ter página funcional, responsiva e organizada, com componentes e recursos básicos da tecnologia.

Entregas:

1. Projeto React.
2. Projeto Vue.
3. Projeto Angular.
4. Projeto Next.js.
5. Cópia adaptada de projeto de outro repositório.

Requisitos: versionar com Git, publicar no GitHub, manter histórico de commits e elaborar comparação entre as quatro tecnologias.

## Checklist de revisão

- [ ] Sei diferenciar framework e biblioteca.
- [ ] Entendo componentização, reatividade, rotas e build.
- [ ] Sei criar projetos com Angular, Vue e Next.js.
- [ ] Reconheço estruturas principais de cada tecnologia.
- [ ] Consigo comparar tecnologias com critérios técnicos.

## Referências

- SOUZA, Natan. *Bootstrap 4*. Casa do Código, 2018.
- MACHADO, Kheronn Khennedy. *Angular 11 e Firebase*. Casa do Código, 2021.
- EIS, Diego. *Guia Front-end*. Casa do Código, 2015.
- GONÇALVES, Edson. *Desenvolvendo aplicações Web com JSP...* Ciência Moderna, 2007.
- HARTCOPP, Patrícia Ferreira. *Métrica Web*. Contentus, 2020.
- NIEDERAUER, Juliano. *Desenvolvendo Websites com PHP*. Novatec, 2017.
- PREECE, J.; ROGERS, Y.; SHARP, H. *Design de Interação*. Bookman, 2013.
- SOUSA, Roque Fernando Marcos. *Canvas HTML 5*. Brasport, 2014.
