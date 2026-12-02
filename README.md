# 📝 Diário do Dev — Blog com Express

[![Testes](https://github.com/LeonardoCarrilho/blog-express/actions/workflows/ci.yml/badge.svg)](https://github.com/LeonardoCarrilho/blog-express/actions/workflows/ci.yml)

Blog pessoal renderizado no servidor com **Node.js, Express, EJS e MongoDB**.

🔗 **Ao vivo:** https://blog-express-virid.vercel.app

## Funcionalidades
- Páginas Início, Sobre, Contato e Publicar com layout compartilhado (partials do EJS)
- Publicação de artigos com validação no servidor
- URL amigável para cada artigo com **parâmetros de rota** (`/posts/:slug`), sem acentos e sem repetição
- Resumo dos artigos na página inicial com link "Leia mais"
- Artigos salvos no MongoDB (`MONGODB_URI`) ou, sem configuração, em `data/posts.json`
- Página 404 e HTML escapado contra XSS
- Testes de integração com `node:test` (`npm test`)

## Como rodar
```bash
npm install
npm start
```
Acesse http://localhost:3000

## Como testar
```bash
npm install && npm test
```
Os testes sobem um MongoDB em memória (`mongodb-memory-server`), sem banco instalado. Rodam a cada push no GitHub Actions.

## Variáveis de ambiente
Veja `.env.example`: `MONGODB_URI`. Sem ela, os artigos ficam em `data/posts.json`.

## Limitações conhecidas
- Não há login: qualquer visitante da demo pode publicar.
- Não é possível editar nem excluir artigos pela interface.
- Sem paginação nem busca.

Projeto do módulo 34 do curso Full Stack Turbo (TipsCode).

## Deploy na Vercel
O arquivo `vercel.json` e a pasta `api/` fazem o projeto rodar como função serverless na Vercel. Na Vercel, configure `MONGODB_URI` (MongoDB Atlas) nas variáveis de ambiente do projeto.
