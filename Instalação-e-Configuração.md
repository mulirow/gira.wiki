Essa página descreve o processo de configuração do ambiente de desenvolvimento local para o projeto.

### Pré-requisitos
- Node.js
- npm
- Git
- Acesso a um cluster MongoDB (local ou via MongoDB Atlas)

## Passo a passo
1. Clonagem do repositório
```bash
git clone https://github.com/mulirow/gira.git
cd gira
```

2. Instalação das dependências
```bash
npm install
```

3. Configuração das variáveis de ambiente
Crie um arquivo `.env` na raiz do projeto. O sistema requer configuração de banco de dados e credenciais OAuth do Google.

```env
# Banco de Dados (MongoDB via Prisma)
DATABASE_URL="sua_string_de_conexao_mongodb"

# Autenticação (NextAuth.js com Google Provider)
# Para gerar um AUTH_SECRET, execute no terminal: openssl rand -base64 32
GOOGLE_CLIENT_ID="seu_google_client_id"
GOOGLE_CLIENT_SECRET="seu_google_client_secret"

# Em produção, altere NEXTAUTH_URL para a URL da aplicação
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET="seu_nextauth_secret"
```

4. Sincronização do ORM (Prisma)
```bash
npx prisma generate
npx prisma db push
```

5. Inicialização
```bash
npm run dev
```