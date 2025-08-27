# Provi – Desafio de Código (Minha Solução)

Mini aplicação **full-stack** (React + Node/Express + PostgreSQL) que permite comparar e financiar um curso profissionalizante em um fluxo de 4 etapas: **Dados pessoais → Opções de financiamento → Pagamento da entrada → Confirmação**.
---

## Sumário
- [Arquitetura](#arquitetura)
- [Stack & scripts](#stack--scripts)
- [Como rodar](#como-rodar)
- [API (back-end)](#api-back-end)
- [Modelagem & Acesso a dados](#modelagem--acesso-a-dados)
- [Variáveis de ambiente](#variáveis-de-ambiente)
- [Testes manuais rápidos](#testes-manuais-rápidos)
- [Decisões & trade-offs](#decisões--trade-offs)
- [Melhorias futuras](#melhorias-futuras)

---

## Arquitetura
- **Front-end**: React 17 (CRA), Heroicons, libs de teste, scripts padrão `start/build/test`.
- **Back-end**: Node/Express com `cors`, `express-promise-router` e `throng`. Endpoints REST: `GET /`, `GET /courses`, `GET /courses/:id`.
- **Banco**: PostgreSQL, conexão via Sequelize v7 (alpha), DSN padrão: `postgres://postgres:postgres@localhost:5444/postgres`.

---

## Stack & scripts
### Front (`/front`)
- React 17, @heroicons/react, testing-library.  
- Scripts: `npm start`, `npm run build`, `npm test`.

### Back (`/back`)
- Express, express-promise-router, cors, pg, pg-hstore, throng, nodemon.  
- Script: `npm start` → roda `nodemon src/app.js`.  
- Node 16.14.0 definido em `engines`.

---

## Como rodar
### 1) Banco (Docker Compose)
```bash
docker-compose -f docker-compose-pg-only.yml up
```
Banco padrão: `postgres://postgres:postgres@localhost:5444/postgres`.

### 2) Back-end
```bash
cd back
npm install
npm start
```
Servidor em `http://localhost:5001`.

### 3) Front-end
```bash
cd front
npm install
npm start
```
Para produção: `npm run build`.

---

## API (back-end)
Rotas (`setupRoutes.js`):
- `GET /` → health check
- `GET /courses` → lista todos cursos
- `GET /courses/:id` → curso específico

Middlewares: `cors`, `express.json`, `express.urlencoded`.  
Multi-processo com `throng` (`WEB_CONCURRENCY`).

---

## Modelagem & Acesso a dados
- `Courses.get(id?)` consulta via Sequelize:
  - Sem id → `SELECT * FROM courses`
  - Com id → `SELECT * FROM courses WHERE id = ${id}`
- Conexão: Sequelize DSN fixo em `db.js`.

⚠️ Observação: uso de interpolação em SQL → risco de SQL injection. Ideal: parâmetros.

---

## Variáveis de ambiente
- **Back**: `PORT` (default 5001), `NODE_ENV`, `WEB_CONCURRENCY`, `DATABASE_URL` (não implementado ainda).  
- **Front**: CRA padrão, usar `REACT_APP_*`.

---

## Testes manuais rápidos
Health:
```bash
curl http://localhost:5001/
```

Listar cursos:
```bash
curl http://localhost:5001/courses
```

Detalhe curso:
```bash
curl http://localhost:5001/courses/1
```

---

## Decisões & trade-offs
- Rotas simples, padronização `{ error, status, data }`.
- Throng para múltiplos workers.
- Sequelize v7 alpha mantido do boilerplate.
- React 17/CRA mantido, mas consideraria migrar para Vite + React 18.

---

## Melhorias futuras
1. Queries seguras com parâmetros.
2. Config DB via `.env`.
3. Camada de domínio com validações (CPF, e-mail, percentuais).
4. Testes de integração (supertest) e e2e (Cypress/Playwright).
5. Observabilidade: logs estruturados e métricas.
6. Melhor UX no front: wizard multi-etapas com persistência e feedback de erros.

---

## Referência do desafio
O enunciado completo está em `DESAFIO.md`.
