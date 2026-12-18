# Lounge - API (MySQL + TypeScript)

Backend em **Node.js e TypeScript** do projeto **Lounge**, um sistema de controle para microempreendimentos. A API gerencia administradores, clientes e produtos, usa MySQL como banco de dados e autentica clientes com JWT.

Para quem ainda não conhece: o Lounge separa dois tipos de usuário, o administrador (\`ADMIN\`) e o cliente (\`CUSTOMER\`). Administradores se cadastram pela API, e clientes podem se cadastrar, fazer login, consultar, atualizar e excluir seus dados. O cadastro de produtos já tem uma rota inicial, que por enquanto apenas devolve os dados recebidos.

## Funcionalidades

- **Administradores:** cadastro de administrador.
- **Clientes:**
  - cadastro, com validação dos campos obrigatórios (nome, sobrenome, senha, CPF e endereço);
  - login (\`/cliente/auth\`), com geração de token JWT contendo o usuário e o papel;
  - listagem de todos os clientes ou consulta de um cliente por ID;
  - atualização e exclusão de cliente por ID.
- **Produtos:** rota de cadastro inicial, que retorna os dados enviados.
- **Senhas** tratadas com bcrypt.
- **CORS** habilitado.

## Tecnologias

| Área | Tecnologias |
| :--- | :--- |
| Linguagem e runtime | Node.js, TypeScript |
| API | Express 4, CORS, dotenv |
| Banco de dados | MySQL, Prisma ORM 5, mysql2 |
| Autenticação | JSON Web Token (JWT), bcrypt |
| Testes | Jest e ts-jest (arquivos de teste criados, ainda sem casos implementados) |
| Desenvolvimento | Nodemon, ts-node |

## Estrutura do projeto

\`\`\`text
.
├── prisma/
│   └── schema.prisma          # Modelos admin, customer e product
├── src/
│   ├── admin/                 # Controller, service, entidade e teste de administrador
│   ├── customer/              # Controller, service, entidade, tipos e teste de cliente
│   ├── database/              # Conexão com o banco
│   ├── order/                 # Estrutura de pedidos
│   ├── product/               # Controller, service, entidade, enum e teste de produto
│   ├── user/                  # Entidade de usuário e papéis (ADMIN e CUSTOMER)
│   ├── utils/bcrypt.ts        # Utilitário de senhas
│   └── index.ts               # Configuração do servidor e registro das rotas
├── jest.config.js
├── package.json
└── tsconfig.json
\`\`\`

## Modelo de dados

| Modelo | Campos principais |
| :--- | :--- |
| \`admin\` | Tipo de usuário, e-mail, nome de usuário, nome, sobrenome, senha, CPF e código de administrador |
| \`customer\` | Tipo de usuário, e-mail, nome, sobrenome, senha, CPF, endereço e celular |
| \`product\` | Tipo de produto, nome, preço e descrição |

## Endpoints

Todas as rotas ficam sob o prefixo \`/api\`.

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| \`POST\` | \`/api/admin\` | Cadastra um administrador |
| \`POST\` | \`/api/cliente\` | Cadastra um cliente |
| \`POST\` | \`/api/cliente/auth\` | Autentica um cliente e retorna o token JWT |
| \`GET\` | \`/api/cliente\` | Lista todos os clientes |
| \`GET\` | \`/api/cliente/:id\` | Busca um cliente por ID |
| \`PUT\` | \`/api/cliente/:id\` | Atualiza um cliente |
| \`DELETE\` | \`/api/cliente/:id\` | Exclui um cliente |
| \`POST\` | \`/api/produtos\` | Recebe os dados de um produto |

## Como executar

### Pré-requisitos

- Node.js 18 ou superior e npm
- MySQL em execução

### Variáveis de ambiente

Crie um arquivo \`.env\` na raiz com:

| Variável | Uso |
| :--- | :--- |
| \`DATABASE_URL\` | URL de conexão do MySQL usada pelo Prisma |
| \`DB_HOST\`, \`DB_DATABASE\`, \`DB_USER\`, \`DB_PASSWORD\` | Dados de conexão usados pelo módulo de banco |
| \`SECRETED_KEY\` | Chave usada para assinar os tokens JWT |
| \`EXPIRED_TOKEN\` | Tempo de expiração do token |
| \`APP_PORT\` | Porta em que a API será iniciada |

### Passos

\`\`\`bash
git clone https://github.com/MyNameIsGustavo/Lounge-API-MySQL-TypeScript.git
cd Lounge-API-MySQL-TypeScript
npm install
npx prisma generate
npx prisma migrate dev
npm run dev
\`\`\`

### Scripts disponíveis

| Script | Descrição |
| :--- | :--- |
| \`npm run dev\` | Inicia a API com Nodemon |
| \`npm run build\` | Compila o TypeScript para \`dist\` |
| \`npm start\` | Executa a versão compilada |
| \`npm test\` | Executa o Jest |

## Projeto relacionado

- [Lounge-FrontEnd-React-TypeScript](https://github.com/MyNameIsGustavo/Lounge-FrontEnd-React-TypeScript): frontend do Lounge.

## Autor

Gustavo Rocha.
