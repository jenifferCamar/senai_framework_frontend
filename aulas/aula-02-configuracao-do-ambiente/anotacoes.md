# Aula 02 — Configuração do ambiente de desenvolvimento

[← Voltar ao índice](../../README.md) · [Abrir material da aula](material-aula-02.pdf)

## Objetivos da aula

- Entender versionamento, versionamento semântico e Git.
- Configurar ferramentas do ambiente: Git, VS Code, Node.js e npm.
- Criar e compreender a estrutura de um projeto React.
- Publicar uma aplicação com deploy na Vercel.

## Resumo

A aula prepara o ambiente de desenvolvimento front-end: controle de versão com Git/GitHub, editor (VS Code), runtime (Node.js), gerenciador de pacotes (npm/npx) e fluxo de criação/publicação de projeto React na Vercel.

## Versionamento

### Versionamento × backup

| Versionamento | Backup |
| --- | --- |
| Histórico de cada alteração | Cópia pontual do estado atual |
| Quem, quando e por quê mudou | Sem rastreio de autoria |
| Colaboração simultânea | Arquivo único, sem merge |
| Reversão granular | Restauração total apenas |

Versionamento registra histórico completo, rastreabilidade e colaboração segura.

### O caos antes do versionamento

- Arquivos duplicados sem contexto (`versao_final_agora_sim2.zip`).
- Código perdido por alterações sem controle.
- Conflitos entre desenvolvedores no mesmo arquivo.
- Ausência de histórico.

### Benefícios

- **Trabalho simultâneo:** vários desenvolvedores atuam sem sobrescrever trabalho.
- **Menos retrabalho:** conflitos identificados cedo.
- **Auditoria e rastreabilidade:** quem alterou o quê, quando e por quê.
- **Recuperação de versões:** voltar a qualquer ponto do histórico.

### Conceito

Versionamento é o processo de atribuir um identificador único a cada versão de um documento ou software. Pode ser numérico (v1.0, v1.1, v2.0) ou baseado em datas. Registra o que foi alterado, por quem e quando, garantindo rastreabilidade e auditoria.

## Versionamento semântico (SemVer)

Padrão **MAJOR.MINOR.PATCH** (ex.: `2.1.3`):

| Parte | Significado | Exemplo |
| --- | --- | --- |
| **MAJOR** | Mudança incompatível com versões anteriores | `2.0.0` |
| **MINOR** | Nova funcionalidade compatível | `1.1.0` |
| **PATCH** | Correção de bug sem alteração na API | `1.0.1` |

- `1.0.0`: lançamento público estável.
- `0.x.x`: desenvolvimento inicial.
- Exemplo: `1.0.0` → `1.1.0` (funcionalidade compatível) → `1.1.1` (bug fix) → `2.0.0` (mudança incompatível).

### Exemplos de alterações no código

- **Bug fix:** correção de erros.
- **New feature:** nova funcionalidade.
- **Feature enhancement:** melhoria em funcionalidade existente.
- **Refactoring:** reorganização do código.
- **Performance:** otimização de velocidade/eficiência.
- **Security patch:** correção de vulnerabilidades.
- **Dependency update:** atualização de bibliotecas/frameworks.
- **Adding tests:** inclusão de testes automatizados.

## Git e controle de versão

### O que é Git?

Sistema de controle de versão de arquivos, instalado no computador e utilizado via linha de comando. Permite sincronizar com repositórios online, registrar versões, acompanhar mudanças e restaurar versões anteriores.

### Instalação e configuração

```bash
git --version
git config --global user.name "<Nome>"
git config --global user.email "<Email>"
```

No VS Code: aba Controle de Código-Fonte; instalar Git se solicitado.

### Tags

Marcadores para pontos específicos do histórico, como versões estáveis.

- **Leve (lightweight):** apenas nome para um commit.
- **Anotada (annotated):** armazena data, autor e mensagem.

```bash
git tag
git tag 1.0.0
git push origin <nome da tag>
```

### Boas práticas Git

- Commits pequenos e frequentes.
- Mensagens de commit claras (o que e por quê).
- Manter a branch principal estável.
- Usar branches para funcionalidades e correções.
- Testes automatizados antes de merge.

## IDE e Visual Studio Code

IDE (Integrated Development Environment) reúne recursos para desenvolver, testar, executar e depurar software. O VS Code é um editor de código que, por extensões e ferramentas integradas, oferece recursos típicos de IDE (terminal, depuração, controle de código-fonte).

## Node.js e npm

### Node.js

Ambiente de execução JavaScript no backend/servidor. Permite usar JavaScript no servidor e no navegador, facilitando integração front/back.

```bash
node --version
```

### npm e npx

- **npm (Node Package Manager):** gerenciador de pacotes do Node.js; instala, atualiza e remove bibliotecas/frameworks; usa `package.json` para registrar dependências.
- **npx:** executador de pacotes npm; permite executar pacotes sem instalação global permanente.

## Criando um projeto React

```bash
npx create-react-app meu-projeto-react
cd meu-projeto-react
code .
npm start
```

O `create-react-app` gera estrutura com Webpack, Babel, servidor de desenvolvimento, scripts de build/teste e estrutura básica de pastas.

### Estrutura básica

| Caminho | Função |
| --- | --- |
| `node_modules/` | Pacotes instalados; usar `npm i` para instalar dependências |
| `public/` | Arquivos HTML, JSON, imagens e estáticos |
| `src/` | Código JS/React do projeto |
| `src/index.js` | Ponto de entrada do React (renderiza App no DOM) |
| `src/App.js` | Componente raiz da aplicação |
| `src/App.css` | Estilos do componente App |
| `src/index.css` | Estilos globais |
| `.gitignore` | Arquivos/pastas ignorados pelo Git |
| `package.json` / `package-lock.json` | Dependências, scripts e configuração |

## Deploy e hospedagem com Vercel

**Deploy:** processo de colocar uma aplicação em produção, tornando-a acessível aos usuários finais. Etapas: compilação, configuração do ambiente, testes finais e publicação.

**Vercel:** plataforma para deploy de sites estáticos e aplicações modernas.

- Integração com Git (GitHub/GitLab/Bitbucket) e deploys automáticos a cada push.
- Suporte a Next.js, Nuxt.js, React, Vue e outros.
- Deploys instantâneos e rollback.
- Serverless Functions, CDN global, performance e escalabilidade.

## Atividade

- Desenvolver uma aplicação React no VS Code.
- Versionar com Git e publicar no GitHub.
- Realizar deploy na Vercel com URL pública.
- Em grupo, elaborar relatório técnico em PDF (mínimo 5 páginas) sobre um framework front-end: características, vantagens, aplicações no mercado e exemplo em projeto Web.

## Checklist de revisão

- [ ] Sei diferenciar versionamento e backup.
- [ ] Entendo SemVer (`MAJOR.MINOR.PATCH`).
- [ ] Git, Node.js e npm instalados e configurados.
- [ ] Consigo criar e executar um projeto React.
- [ ] Sei publicar o projeto na Vercel.

## Referências

- SOUZA, Natan. *Bootstrap 4*. Casa do Código, 2018.
- MACHADO, Kheronn Khennedy. *Angular 11 e Firebase*. Casa do Código, 2021.
- EIS, Diego. *Guia Front-end*. Casa do Código, 2015.
- GONÇALVES, Edson. *Desenvolvendo aplicações Web com JSP...* Ciência Moderna, 2007.
- HARTCOPP, Patrícia Ferreira. *Métrica Web*. Contentus, 2020.
- NIEDERAUER, Juliano. *Desenvolvendo Websites com PHP*. Novatec, 2017.
- PREECE, J.; ROGERS, Y.; SHARP, H. *Design de Interação*. Bookman, 2013.
- SOUSA, Roque Fernando Marcos. *Canvas HTML 5*. Brasport, 2014.
