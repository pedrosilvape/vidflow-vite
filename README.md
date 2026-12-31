# VidFlow

Aplicação web de vídeos inspirada em plataformas de compartilhamento de conteúdo, desenvolvida com JavaScript e Vite. O projeto permite visualizar vídeos, pesquisar conteúdos e filtrar publicações por categoria, utilizando requisições HTTP para obtenção dos dados.

## Preview do projeto

<img
  src="./img/nodejs-vidflow-vite-rouge.vercel.app_.png"
  alt="Preview da interface do VidFlow"
  width="100%"
/>

## Demonstração

**[Acessar aplicação](https://nodejs-vidflow-vite-rouge.vercel.app/)**

**[Repositório no GitHub](https://github.com/pedrosilvape/vidflow-vite)**

## Funcionalidades

- Listagem dinâmica de vídeos.
- Pesquisa de vídeos pelo título.
- Filtragem de vídeos por categoria.
- Carregamento de dados por meio de requisições HTTP com Axios.
- Configuração de diferentes ambientes de execução.
- Disponibilização de dados localmente com JSON Server.

## Tecnologias e ferramentas

### Desenvolvimento

- **JavaScript:** lógica da aplicação, manipulação do DOM e eventos.
- **Node.js:** ambiente de execução e gerenciamento do projeto.
- **Vite:** ferramenta de desenvolvimento e build da aplicação.
- **Axios:** realização de requisições HTTP.

### Ferramentas e dependências

- **npm:** gerenciamento de pacotes e dependências.
- **JSON Server:** disponibilização de dados por meio de uma API local.
- **ESLint:** análise estática e identificação de problemas no código.
- **Prettier:** padronização e formatação do código.

### Publicação

- **Vercel:** hospedagem e publicação da aplicação.

## Executando o projeto localmente

### Pré-requisitos

- Node.js instalado.
- npm instalado.

### Instalação

Clone o repositório:

```bash
git clone https://github.com/pedrosilvape/vidflow-vite.git
```

Acesse a pasta do projeto:

```bash
cd vidflow-vite
```

Instale as dependências:

```bash
npm install
```

### Configuração das variáveis de ambiente

O projeto utiliza arquivos `.env` para configurar a origem dos dados de acordo com o ambiente de execução.

Variável utilizada:

```env
VITE_URL_VIDEOS=sua_url_de_videos
```

Arquivos de configuração:

- `.env.development`: ambiente de desenvolvimento.
- `.env.production`: ambiente de produção.

### Executando a aplicação

Inicie o servidor de desenvolvimento:

```bash
npm run dev
```

Para disponibilizar os dados localmente com JSON Server, execute em outro terminal:

```bash
npm run api-local
```

## Scripts disponíveis

| Script                | Descrição                                     |
| --------------------- | --------------------------------------------- |
| `npm run dev`         | Inicia o servidor de desenvolvimento do Vite. |
| `npm run api-local`   | Inicia o JSON Server com os dados locais.     |
| `npm run build`       | Gera a versão otimizada para produção.        |
| `npm run preview`     | Executa uma prévia da versão compilada.       |
| `npm run build:watch` | Monitora alterações e recompila o projeto.    |
| `npm run lint`        | Executa a análise estática com ESLint.        |

## Deploy

A aplicação foi publicada utilizando a plataforma Vercel, com configuração do ambiente de produção e das variáveis necessárias para o funcionamento da aplicação.

**[Visualizar projeto publicado](https://nodejs-vidflow-vite-rouge.vercel.app/)**

## Aprendizados

O desenvolvimento deste projeto proporcionou experiência prática com ferramentas e recursos do ecossistema Node.js, incluindo:

- Diferenças entre pacotes e dependências locais e globais.
- Gerenciamento de dependências com npm.
- Configuração e utilização de scripts no `package.json`.
- Configuração de ambiente de desenvolvimento com Vite.
- Utilização de variáveis de ambiente com `import.meta.env`.
- Configuração de ferramentas de qualidade e padronização de código com ESLint e Prettier.
- Utilização do JSON Server para disponibilização de dados localmente.
- Realização de requisições HTTP utilizando Axios.
- Geração de builds para produção.
- Configuração e publicação de aplicações utilizando Vercel.

---

Projeto desenvolvido como parte dos estudos na Alura, utilizando a estrutura de front-end e os dados da API local disponibilizados no curso como base para a implementação.

As configurações do ambiente, gerenciamento de dependências, utilização de ferramentas do ecossistema Node.js, integração com Vite e publicação na Vercel fizeram parte da prática e evolução dos conhecimentos durante o desenvolvimento.
