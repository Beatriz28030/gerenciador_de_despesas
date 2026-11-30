# Gerenciador de Despesas

Aplicação full-stack acadêmica para controle de despesas pessoais, CRUD, upload privado de recibos e leitura assistida por IA (Gemini).

## Stack
- Frontend: React, Vite, TypeScript, Tailwind CSS, React Router
- Backend: Node.js, Express, TypeScript
- Dados/Auth/Storage: Supabase + PostgreSQL
- IA: Gemini API (somente no backend)
- Deploy: GitHub + Vercel (dois projetos independentes)

## Estrutura
```text
gerenciador-de-despesas/
├── frontend/                 # React + Vite
├── backend/                  # Express + TypeScript + Vercel Functions
├── supabase/schema.sql       # Tabelas, RLS e bucket privado
└── README.md
```

## Pré-requisitos
- Node.js 20 ou superior
- Contas no GitHub, Supabase e Vercel
- Chave da Gemini API (opcional para desenvolver CRUD; necessária para leitura por IA)

## 1. Banco de dados Supabase
1. Crie um projeto no Supabase.
2. Abra **SQL Editor** e execute `supabase/schema.sql`.
3. Em **Project Settings > API**, copie a Project URL e a chave `anon`/publishable.
4. O script cria a tabela `despesas`, ativa RLS e cria o bucket privado `recibos`.
5. A autenticação utiliza Supabase Auth. Em **Authentication > URL Configuration**, configure a URL local `http://localhost:5173` e, depois, a URL de produção do frontend.

## 2. Configurar o backend
```bash
cd backend
cp .env.example .env
npm install
npm run dev
```
Preencha `.env`:
- `SUPABASE_URL`: Project URL
- `SUPABASE_ANON_KEY`: chave pública anon/publishable
- `GEMINI_API_KEY`: chave da Gemini (opcional até usar o leitor)
- `GEMINI_MODEL`: modelo Gemini multimodal disponível na sua conta
- `FRONTEND_URL`: `http://localhost:5173`
- `PORT`: `3001`

O backend usa a chave pública do Supabase junto ao JWT do usuário. O RLS continua sendo aplicado no banco. Não coloque `service_role` neste projeto.

## 3. Configurar o frontend
```bash
cd frontend
cp .env.example .env
npm install
npm run dev
```
Preencha `frontend/.env`:
- `VITE_API_URL=http://localhost:3001/api`
- `VITE_SUPABASE_URL`: mesma Project URL
- `VITE_SUPABASE_ANON_KEY`: chave pública anon/publishable

Abra `http://localhost:5173`.

## 4. Testes e build
Em cada pasta:
```bash
npm install
npm run build
```
Backend:
```bash
npm run dev
```
Frontend:
```bash
npm run dev
```

## 5. Publicar no GitHub
Crie dois repositórios vazios:
- `gerenciador-de-despesas-frontend`
- `gerenciador-de-despesas-backend`

Em cada pasta, execute:
```bash
git init
git add .
git commit -m "feat: primeira versão do projeto"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git
git push -u origin main
```
Substitua a URL pelo endereço real de cada repositório. Nunca envie `.env` ou chaves secretas.

## 6. Deploy na Vercel
Faça dois projetos separados na Vercel, importando os respectivos repositórios.

### Frontend
- Root Directory: `frontend` (se importar o repositório frontend isolado, deixe `.`).
- Framework: Vite.
- Build: `npm run build`
- Output: `dist`
- Environment Variables:
  - `VITE_API_URL=https://SUA-API.vercel.app/api`
  - `VITE_SUPABASE_URL=https://SEU-PROJETO.supabase.co`
  - `VITE_SUPABASE_ANON_KEY=sua-chave-publica`

### Backend
- Root Directory: `backend` (se importar o repositório backend isolado, deixe `.`).
- Framework: Other.
- Build: `npm run build`
- Environment Variables:
  - `SUPABASE_URL`
  - `SUPABASE_ANON_KEY`
  - `GEMINI_API_KEY`
  - `GEMINI_MODEL`
  - `FRONTEND_URL=https://SEU-FRONTEND.vercel.app`
  - `NODE_ENV=production`

O arquivo `backend/api/index.ts` é a entrada serverless. `backend/vercel.json` encaminha `/api/*` para essa função. Depois de publicar, teste `https://SUA-API.vercel.app/api/health`.

### Atenção a CORS e Auth
- Atualize `FRONTEND_URL` no backend para o domínio definitivo do frontend e faça redeploy.
- Adicione o domínio do frontend em Supabase Authentication > URL Configuration.
- Para preview deployments da Vercel, adicione os domínios de preview permitidos somente se realmente precisar deles. O backend rejeita origens não autorizadas.

## 7. URLs que serão entregues ao professor
1. Frontend: `https://...vercel.app`
2. GitHub Frontend: `https://github.com/...`
3. Backend: `https://...vercel.app`
4. GitHub Backend: `https://github.com/...`
5. Supabase Project URL: `https://....supabase.co`

## Segurança implementada
- JWT do Supabase validado no backend por `supabase.auth.getUser(token)`.
- RLS por `auth.uid() = user_id` para SELECT/INSERT/UPDATE/DELETE.
- Todas as operações de dados recebem o JWT do usuário e usam cliente Supabase associado ao token.
- Supabase Query Builder: não há SQL montado com strings fornecidas pelo usuário.
- Validação de entrada com Zod.
- Helmet, CORS por allowlist, limite de payload, rate limit e tratamento de erros.
- Upload privado com validação de extensão, MIME e tamanho; nomes de objetos gerados pelo servidor.
- Gemini API key somente no backend.
- O leitor retorna sugestões; não grava a despesa sem confirmação.

## Limitações e observações
- O leitor de recibos depende de uma chave Gemini válida e de um modelo multimodal habilitado na sua conta. Se a chave não estiver configurada, o CRUD continua funcionando e o endpoint do leitor retorna erro explicativo.
- O limite de arquivo inicial é 5 MB e os formatos aceitos são JPEG, PNG e PDF.
- Este projeto é uma base acadêmica funcional. Antes de uso real, acrescente testes automatizados, política de privacidade, retenção de arquivos, monitoramento e revisão de segurança.
