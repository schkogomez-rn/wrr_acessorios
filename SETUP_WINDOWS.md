# 🚀 Guia de Setup - WRR Acessórios ERP no Windows

## Pré-requisitos

Antes de começar, certifique-se de ter instalado:

- **Node.js 18+** - [Download aqui](https://nodejs.org/)
- **Git** - [Download aqui](https://git-scm.com/)
- **VS Code** - [Download aqui](https://code.visualstudio.com/)
- **pnpm** (gerenciador de pacotes) - Instale com: `npm install -g pnpm`

## Passo 1: Clonar o Repositório

Abra o PowerShell ou Command Prompt e execute:

```bash
git clone https://github.com/SEU_USUARIO/wrr-acessorios-saas.git
cd wrr-acessorios-saas
```

## Passo 2: Instalar Dependências

```bash
pnpm install
```

Isso vai instalar todas as dependências do projeto (pode levar 2-3 minutos).

## Passo 3: Configurar Variáveis de Ambiente

1. Crie um arquivo `.env.local` na raiz do projeto
2. Adicione as seguintes variáveis:

```env
# Database
DATABASE_URL=mysql://usuario:senha@localhost:3306/wrr_acessorios

# OAuth Manus (obtenha em https://manus.im)
VITE_APP_ID=seu_app_id_aqui
OAUTH_SERVER_URL=https://api.manus.im
VITE_OAUTH_PORTAL_URL=https://oauth.manus.im
JWT_SECRET=sua_chave_secreta_aqui

# Manus APIs
BUILT_IN_FORGE_API_URL=https://api.manus.im
BUILT_IN_FORGE_API_KEY=sua_chave_api_aqui
VITE_FRONTEND_FORGE_API_URL=https://api.manus.im
VITE_FRONTEND_FORGE_API_KEY=sua_chave_frontend_aqui

# Owner Info
OWNER_NAME=Seu Nome
OWNER_OPEN_ID=seu_open_id
```

## Passo 4: Configurar Banco de Dados

### Opção A: Usar MySQL Local

1. Instale [MySQL Community Server](https://dev.mysql.com/downloads/mysql/)
2. Crie um banco de dados:

```sql
CREATE DATABASE wrr_acessorios;
```

3. Execute as migrations:

```bash
pnpm drizzle-kit generate
pnpm drizzle-kit migrate
```

### Opção B: Usar Docker (Recomendado)

1. Instale [Docker Desktop](https://www.docker.com/products/docker-desktop)
2. Execute:

```bash
docker run --name mysql-wrr -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=wrr_acessorios -p 3306:3306 -d mysql:8.0
```

3. Atualize a `DATABASE_URL` no `.env.local`:

```env
DATABASE_URL=mysql://root:root@localhost:3306/wrr_acessorios
```

4. Execute as migrations:

```bash
pnpm drizzle-kit generate
pnpm drizzle-kit migrate
```

## Passo 5: Rodar o Projeto

Abra o VS Code e execute no terminal integrado:

```bash
pnpm dev
```

Você verá algo como:

```
> wrr-acessorios-saas@1.0.0 dev
> NODE_ENV=development tsx watch server/_core/index.ts

[OAuth] Initialized with baseURL: https://api.manus.im
Server running on http://localhost:3000/
```

## Passo 6: Acessar a Aplicação

Abra seu navegador e acesse:

```
http://localhost:3000
```

Você verá a tela de login com a splash screen animada do WRR.

## 🔧 Comandos Úteis

### Desenvolvimento

```bash
# Rodar em modo desenvolvimento
pnpm dev

# Rodar testes
pnpm test

# Verificar tipos TypeScript
pnpm check

# Formatar código
pnpm format
```

### Build para Produção

```bash
# Build
pnpm build

# Rodar produção localmente
pnpm start
```

### Banco de Dados

```bash
# Gerar migrations
pnpm drizzle-kit generate

# Aplicar migrations
pnpm drizzle-kit migrate

# Abrir Drizzle Studio (UI para gerenciar BD)
pnpm drizzle-kit studio
```

## 📁 Estrutura do Projeto

```
wrr-acessorios-saas/
├── client/                 # Frontend React
│   ├── src/
│   │   ├── pages/         # Páginas principais
│   │   ├── components/    # Componentes reutilizáveis
│   │   ├── lib/           # Utilitários e configurações
│   │   └── index.css      # Estilos globais WRR
│   └── public/            # Assets estáticos
├── server/                # Backend Express + tRPC
│   ├── routers.ts         # Procedimentos tRPC
│   ├── db.ts              # Queries do banco
│   └── _core/             # Configurações internas
├── drizzle/               # Schema e migrations
├── shared/                # Código compartilhado
└── package.json           # Dependências
```

## 🐛 Troubleshooting

### Erro: "Cannot find module"

```bash
# Limpe node_modules e reinstale
pnpm install
```

### Erro: "Database connection failed"

1. Verifique se MySQL está rodando
2. Confirme a `DATABASE_URL` no `.env.local`
3. Teste a conexão:

```bash
pnpm drizzle-kit studio
```

### Erro: "Port 3000 already in use"

Mude a porta no arquivo `server/_core/index.ts` ou mate o processo:

```bash
# Windows
netstat -ano | findstr :3000
taskkill /PID <PID> /F

# PowerShell
Get-Process -Id (Get-NetTCPConnection -LocalPort 3000).OwningProcess | Stop-Process -Force
```

### Erro: "OAuth callback failed"

1. Verifique se `VITE_APP_ID` está correto
2. Configure a URL de callback no painel Manus: `http://localhost:3000/api/oauth/callback`

## 📚 Documentação Adicional

- [React 19 Docs](https://react.dev)
- [TypeScript Docs](https://www.typescriptlang.org/docs/)
- [Tailwind CSS 4](https://tailwindcss.com/docs)
- [tRPC Documentation](https://trpc.io/docs)
- [Drizzle ORM](https://orm.drizzle.team/docs/overview)

## 🆘 Precisa de Ajuda?

Se encontrar problemas:

1. Verifique os logs no console do VS Code
2. Abra o DevTools (F12) para ver erros do frontend
3. Consulte a documentação dos links acima
4. Abra uma issue no GitHub do projeto

## ✅ Próximos Passos

Após o setup bem-sucedido:

1. **Explore o Dashboard** - Veja as métricas e alertas
2. **Crie Produtos** - Adicione itens ao catálogo
3. **Configure Lojas** - Defina Matriz e Filiais
4. **Teste o PDV** - Faça uma venda de teste
5. **Analise Relatórios** - Veja os dados consolidados

---

**Versão:** 1.0.0  
**Última atualização:** Fevereiro 2026  
**Desenvolvido com ❤️ para WRR Acessórios**
