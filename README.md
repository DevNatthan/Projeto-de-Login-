# JWT Auth API (Node.js + Express + SQLite)

API de autenticação com **registro, login e rota protegida** usando **JWT**. Pensada para portfólio: simples de rodar, código limpo e README completo.

## ✨ Features
- Registro de usuário (nome, e-mail, senha)
- Login com **JWT**
- Rota protegida `/api/auth/me`
- Validações com **Zod**
- Banco de dados **SQLite** (arquivo local)
- Segurança básica com **Helmet** e **CORS**
- Logging com **Morgan**

## 🧱 Stack
- Node.js, Express
- JWT (jsonwebtoken), bcryptjs
- SQLite (**better-sqlite3**)
- Zod, Helmet, CORS, Morgan
- Dotenv

## 🚀 Como rodar
```bash
# 1) Instale as dependências
npm install

# 2) Configure as variáveis de ambiente
cp .env.example .env
# edite o arquivo .env e troque o JWT_SECRET por algo forte

# 3) Inicie o servidor (dev com nodemon ou prod)
npm run dev
# ou
npm start
```

Servidor inicia em: `http://localhost:3000`

> O SQLite é criado automaticamente em `data/app.db`.

## 🔐 Endpoints

### Healthcheck
`GET /api/health` → `200 OK`
```json
{ "status": "ok", "timestamp": "..." }
```

### Registro
`POST /api/auth/register`
```json
{
  "name": "Seu Nome",
  "email": "seu@email.com",
  "password": "minimo8chars"
}
```
**Resposta 201:**
```json
{
  "token": "jwt...",
  "user": { "id": 1, "name": "Seu Nome", "email": "seu@email.com" }
}
```

### Login
`POST /api/auth/login`
```json
{ "email": "seu@email.com", "password": "minimo8chars" }
```
**Resposta 200:**
```json
{
  "token": "jwt...",
  "user": { "id": 1, "name": "Seu Nome", "email": "seu@email.com" }
}
```

### Me (protegido)
`GET /api/auth/me` com header `Authorization: Bearer <token>`  
**Resposta 200:**
```json
{ "user": { "id": 1, "email": "email...", "name": "..." } }
```

## 🧪 Teste rápido (curl)
```bash
# Registrar
curl -s -X POST http://localhost:3000/api/auth/register   -H "Content-Type: application/json"   -d '{"name":"Nathan","email":"nathan@example.com","password":"supersecreta"}' | jq

# Login
curl -s -X POST http://localhost:3000/api/auth/login   -H "Content-Type: application/json"   -d '{"email":"nathan@example.com","password":"supersecreta"}' | jq

# Me (substitua TOKEN pelo valor do login/registro)
curl -s http://localhost:3000/api/auth/me   -H "Authorization: Bearer TOKEN" | jq
```

## 📦 Estrutura de pastas
```
jwt-auth-api/
├─ data/                # banco SQLite (criado em runtime)
├─ src/
│  ├─ routes/
│  │  └─ auth.routes.js
│  ├─ auth.js           # middleware de autenticação
│  ├─ db.js             # conexão + criação do schema
│  └─ server.js         # bootstrap do app
├─ .env.example
├─ .gitignore
├─ LICENSE
├─ package.json
└─ README.md
```

## 🛡️ Notas de Segurança
- Em produção, **não** versionar `.env`.
- Use **HTTPS** e um `JWT_SECRET` forte (>= 32 chars).
- Ajuste `JWT_EXPIRES_IN` conforme o caso (ex.: `15m`, `2h`, `7d`).
- Considere **rate limiting**, auditoria de falhas de login e **refresh tokens** se for evoluir.

## 🧰 Próximos Passos (ideias de evolução)
- Refresh token + logout
- Recuperação de senha por e-mail
- Perfis/roles (admin, user)
- Testes automatizados
- Front-end em React/Next.js
- Dockerfile e GitHub Actions

## 🛠️ Como subir pro GitHub
```bash
git init
git add .
git commit -m "feat: jwt auth api (express + sqlite)"
git branch -M main
git remote add origin https://github.com/<seu-usuario>/jwt-auth-api.git
git push -u origin main
```