O GIRA utiliza uma arquitetura baseada em Server-Side Rendering (SSR) empacotada em um monólito através do Next.js.

## Stack
- Next.js
- TypeScript
- Tailwind CSS e shadcn/ui
- Prisma
- MongoDB
- NextAuth.js

## Padrões Arquiteturais
### Gerenciamento de Fuso Horário
- O banco de dados armazena qualquer marcação temporal exclusivamente em UTC.
- As APIs e Server Actions trafegam dados em UTC.
- A conversão para o fuso local ocorre apenas na interface do usuário, no momento da exibição.