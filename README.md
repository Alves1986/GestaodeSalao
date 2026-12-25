# Atelier Gestão

Plataforma SaaS multi-tenant para salões de beleza (agenda, recepção,
comandas, comissões, estoque, financeiro, CRM e agendamento online
white-label). React 19 + Vite + Express serverless na Vercel + Neon.

## Rodar local

```bash
npm install
# crie .env a partir de .env.example (DATABASE_URL do Neon)
npm run dev
```

## Estado e segurança (25/12/2026)

- Login/cadastro existem (`/api/auth/*`, senha com bcrypt no banco), mas
  **ainda não há sessão/token**: os endpoints de dados (`/api/tenants`,
  `/api/clients`, `/api/appointments` etc.) respondem sem autenticação e
  as queries rodam com bypass de RLS. Antes de colocar salão real,
  fechar sessão + autorização por tenant.
- A connection string do Neon que esteve commitada em `server/db.ts`
  foi removida do código; **rotacionar a credencial no Neon** (histórico
  do Git guarda o valor) e manter só em variável de ambiente.
