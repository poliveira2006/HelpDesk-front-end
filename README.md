# HelpDesk Web (React + Vite)

Interface web do HelpDesk: login, abertura e acompanhamento de chamados, filtros,
exportação em CSV, dashboard de indicadores e tema claro/escuro.

Stack: React 18, Vite 5, React Query, React Router 7 (HashRouter) e CSS próprio.
Consome a API do HelpDesk (Fastify) em `/api/v1`.

## Requisitos

- [Node.js](https://nodejs.org/) **18 ou superior** (recomendado 20+)
- [Git](https://git-scm.com/)
- **API do HelpDesk rodando** — veja o repositório
  [HelpDesk-back-end](https://github.com/poliveira2006/HelpDesk-back-end)

Confira a versão do Node:

```powershell
node -v
```

## Início rápido

### 1. Clone o repositório

O ideal é deixá-lo como pasta irmã do backend:

```powershell
cd ..
git clone https://github.com/poliveira2006/HelpDesk-front-end.git helpDesk-frontend
cd helpDesk-frontend
```

### 2. Instale as dependências

```powershell
npm install
```

### 3. Crie o arquivo de configuração

```powershell
Copy-Item .env.example .env
```

No Linux/macOS: `cp .env.example .env`.

O padrão aponta para a API local:

```env
VITE_API_URL=http://localhost:3000
```

### 4. Suba a API

Em outro terminal, siga o README do backend (`npm run db:local` e `npm run dev`).
Sem a API no ar, a tela de login não autentica.

### 5. Suba o frontend

```powershell
npm run dev
```

Abra **http://localhost:5173**.

Entre com um usuário criado no backend:

```powershell
# no repositório do backend
npm run create-user -- "Seu Nome" voce@exemplo.com SuaSenha123 admin "Administrador"
```

Ou use os dados de demonstração do backend (`npm run seed:demo`), cuja senha é
**`Demo1234`** para os e-mails `ana@exemplo.com`, `bruno@exemplo.com`,
`carla@exemplo.com` e `diego@exemplo.com`.

## Configuração (.env)

| Variável | Obrigatória | Para que serve |
| --- | --- | --- |
| `VITE_API_URL` | não | URL base da API, **sem** `/api/v1` (padrão `http://localhost:3000`) |

- O código acrescenta `/api/v1` automaticamente (`src/api.js`).
- Se alterar o `.env` e o valor não for aplicado, reinicie o `npm run dev`.
- Em produção, defina `VITE_API_URL` **antes do build** (Vite grava o valor no bundle).
- O backend precisa liberar a origem do frontend em `CORS_ORIGIN`
  (por exemplo, `http://localhost:5173`).
- O token JWT fica em `sessionStorage`; ao receber `401`, a sessão é limpa e o
  usuário volta para o login.

## Frontend + backend em um comando

No repositório do **backend** existe um orquestrador que sobe banco, API e frontend:

```powershell
node scripts/dev-all.js . ../helpDesk-frontend
```

O primeiro argumento é o backend; o segundo, o frontend. Sem argumentos, o script
procura a pasta irmã `helpDesk-frontend`, então informe o caminho caso tenha clonado
com outro nome.

## Scripts disponíveis

| Comando | O que faz |
| --- | --- |
| `npm run dev` | Servidor de desenvolvimento em `http://localhost:5173` |
| `npm run build` | Gera a versão de produção em `dist/` |
| `npm run preview` | Serve o `dist/` localmente (porta padrão 4173) |
| `npm test` | Executa os testes unitários |

## Telas e rotas

As rotas usam **HashRouter** (ex.: `http://localhost:5173/#/dashboard`), então não
é necessário configurar fallback no servidor. A rota desconhecida cai em `/dashboard`.

| Rota | Tela | Acesso |
| --- | --- | --- |
| `/login` | Login | público |
| `/esqueci-senha` | Solicitar recuperação de senha | público |
| `/redefinir-senha` | Definir nova senha pelo link do e-mail | público |
| `/meus` | Meus tickets | autenticado |
| `/ativos` | Tickets ativos | autenticado |
| `/todos` | Todos os tickets | autenticado |
| `/dashboard` | Indicadores e gráfico de resoluções | autenticado |
| `/novo` | Abertura de ticket | autenticado |
| `/manual` | Manual de uso | autenticado |

Perfis `admin` e `analista` enxergam todos os chamados e podem editar campos
administrativos. Perfis `usuario` só veem os próprios chamados — regra aplicada
também pelo backend.

## Funcionalidades

- Login com JWT, troca de senha e recuperação por e-mail.
- Listagem paginada com filtros, agrupamento e exportação em CSV.
- Criação, edição, comentários, assumir chamado e exclusão conforme o perfil.
- Dashboard com totais, atrasos, recentes e resoluções por mês.
- Tema claro/escuro persistido no navegador.

## Testes

```powershell
npm test
```

Cobrem a montagem da URL da API, codificação de filtros, formatação de datas e as
regras de perfil. Usam `node:test` e não precisam da API rodando.

## Build e publicação

```powershell
npm run build
npm run preview
```

O resultado fica em `dist/`, que pode ser publicado em qualquer hospedagem estática
(Vercel, Netlify, GitHub Pages). Como as rotas usam HashRouter, não é preciso
configurar rewrites. Lembre-se de definir `VITE_API_URL` com a URL pública da API
no painel da hospedagem **antes** do build e de liberar essa origem no
`CORS_ORIGIN` do backend.

## Problemas comuns

| Sintoma | Causa provável | Solução |
| --- | --- | --- |
| Login não autentica / erro de conexão | API parada ou URL errada | Suba o backend e confira `VITE_API_URL` |
| Erro de CORS no console | Origem não liberada no backend | Inclua `http://localhost:5173` em `CORS_ORIGIN` |
| Mudou o `.env` e nada aconteceu | Variável não recarregada | Pare e rode `npm run dev` de novo |
| Volta para o login sozinho | Token expirado ou inválido | Faça login novamente |
| Porta 5173 ocupada | Outra instância do Vite | Encerre a anterior; se a porta mudar, ajuste `CORS_ORIGIN` |
| Build em produção aponta para localhost | `VITE_API_URL` não definida no build | Configure a variável na hospedagem e refaça o build |
