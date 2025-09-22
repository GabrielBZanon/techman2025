# Techman

Sistema completo com back-end em Node.js/Express e front-end em React.

## 📋 Tecnologias Utilizadas

### Back-end
- **Node.js** - Ambiente de execução JavaScript
- **Express** - Framework web para Node.js
- **Prisma** - ORM para banco de dados
- **MySQL** - Banco de dados relacional
- **JWT** - Autenticação por tokens

### Front-end
- **React** - Biblioteca para interface do usuário
- **TypeScript** - Superset JavaScript tipado
- **Axios** - Cliente HTTP para APIs

### Ferramentas de Desenvolvimento
- **VS Code** - Editor de código
- **XAMPP** - Servidor local com MySQL
- **Git** - Controle de versão

## 🚀 Instalação e Configuração

### Pré-requisitos
- Node.js (versão 16 ou superior)
- XAMPP com MySQL
- Git
- VS Code

### Back-end (/api)

1. **Navegue para a pasta do back-end**
   ```bash
   cd api
   ```

2. **Instale as dependências**
   ```bash
   npm install
   ```

3. **Configure as variáveis de ambiente**
   - Crie um arquivo `.env` na pasta `/api`
   - Configure a conexão com o MySQL:
     ```env
     DATABASE_URL="mysql://usuario:senha@localhost:3306/techman"
     JWT_SECRET="sua-chave-secreta-aqui"
     ```

4. **Execute as migrações do Prisma**
   ```bash
   npx prisma migrate dev
   ```

5. **Execute os seeds (dados iniciais)**
   ```bash
   npx prisma db seed
   ```

6. **Inicie o servidor de desenvolvimento**
   ```bash
   npm run dev
   ```

   O back-end estará disponível em `http://localhost:3001`

### Front-end (/web)

1. **Navegue para a pasta do front-end**
   ```bash
   cd web
   ```

2. **Instale as dependências**
   ```bash
   npm install
   ```

3. **Configure as variáveis de ambiente**
   - Crie um arquivo `.env` na pasta `/web`:
     ```env
     REACT_APP_API_URL=http://localhost:3001
     ```

4. **Inicie o servidor de desenvolvimento**
   ```bash
   npm start
   ```

   O front-end estará disponível em `http://localhost:3000`

## 📊 Estrutura do Banco de Dados

Certifique-se de que o MySQL está rodando através do XAMPP antes de executar as migrações. O Prisma irá criar automaticamente as tabelas necessárias.

## 🛠 Comandos Úteis

### Back-end
- `npm run dev` - Inicia servidor em modo desenvolvimento
- `npx prisma studio` - Abre interface visual do banco
- `npx prisma generate` - Gera cliente Prisma

### Front-end
- `npm start` - Inicia servidor de desenvolvimento
- `npm run build` - Gera build de produção
- `npm test` - Executa testes

## 🔧 Configuração do VS Code

Recomendadas as seguintes extensões:
- Prisma
- ES7+ React/Redux/React-Native snippets
- Auto Rename Tag
- Bracket Pair Colorizer

## ❗ Solução de Problemas

### Erro de conexão com MySQL
- Verifique se o XAMPP está rodando
- Confirme as credenciais no arquivo `.env`
- Certifique-se de que a porta 3306 está livre

### Erro de porta já em uso
- Altere a porta no arquivo de configuração
- Ou execute `killall node` para encerrar processos Node.js

## 📞 Suporte

Em caso de problemas:
1. Verifique se todas as dependências foram instaladas
2. Confirme as versões do Node.js e MySQL
3. Revise as configurações no arquivo `.env`

O sistema estará pronto para uso após seguir todos os passos acima!