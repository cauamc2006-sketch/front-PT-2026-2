# STOCK.IO — Frontend

Interface web da STOCK.IO, projeto do Grupo 1 da CJR. O frontend usa Next.js e React e consome a API da STOCK.IO para exibir lojas, produtos, categorias, comentários e avaliações, além de oferecer cadastro e login.

## Colaboradores

- Caua Mendes Coelho (`cauamc2006-sketch`)
- Igor Dantas Araújo (`IgorDARAUJO`)
- Lucas Nunes (`lucastnunes06`)
- Matheus Moretti Soares (`Boynic3`)

## Como rodar localmente

### 1. Preparar o backend

Siga o [README do backend](https://github.com/cauamc2006-sketch/back-PT-2026-2#readme) para configurar o PostgreSQL, aplicar as migrações e iniciar a API. O mesmo guia explica como carregar dados de exemplo para explorar o catálogo.

Deixe o backend rodando em `http://localhost:3001` enquanto usa o frontend.

### 2. Instalar as dependências do frontend

Com Node.js e npm instalados, rode o comando abaixo na raiz deste repositório.

```bash
npm ci
```

### 3. Configurar a URL da API

O frontend usa `http://localhost:3001` por padrão. Se o backend estiver em outro endereço, crie um arquivo `.env.local` na raiz do frontend e defina a URL da API. Por exemplo, para usar a porta 3002:

```dotenv
NEXT_PUBLIC_API_URL=http://localhost:3002
```

Se o frontend já estiver rodando quando você alterar o arquivo, reinicie o servidor de desenvolvimento.

### 4. Iniciar o frontend

```bash
npm run dev
```

Abra [http://localhost:3000](http://localhost:3001). Com a API em execução, abra a página de lojas ou produtos para verificar a conexão. Se você carregou os dados de exemplo, o catálogo já deve exibir itens. Para testar cadastro e login, crie uma conta pela interface.

## Recursos do Next.js

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
