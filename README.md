Controle Financeiro Pessoal

API REST desenvolvida para realizar o controle financeiro pessoal, permitindo cadastrar usuários, gerenciar contas, organizar categorias, registrar lançamentos financeiros e acompanhar metas.

O projeto utiliza Node.js, Express e MongoDB, seguindo a arquitetura MVC para organizar o código e separar as responsabilidades de cada parte da aplicação.

Tecnologias utilizadas

* Node.js: ambiente de execução JavaScript.
* Express: framework utilizado para criação da API e gerenciamento das rotas.
* MongoDB: banco de dados NoSQL utilizado para armazenar as informações.
* Docker: utilizado para executar o MongoDB em um container.
* dotenv: biblioteca utilizada para carregar variáveis de ambiente.
* Postman: ferramenta utilizada para testar as requisições da API.

Funcionalidades

* Cadastro, consulta, atualização e exclusão de usuários.
* Cadastro e consulta de contas financeiras.
* Consulta do saldo das contas.
* Cadastro e consulta de categorias.
* Cadastro, consulta, atualização e exclusão de lançamentos.
* Cadastro, consulta, atualização e exclusão de metas financeiras.
* Consulta de resumo financeiro mensal, com total de receitas, despesas e saldo do mês.

Estrutura do projeto

controle-financeiro/
│
├── .env
├── package.json
│
└── src/
    ├── app.js
    ├── server.js
    │
    ├── config/
    │   └── database.js
    │
    ├── controllers/
    ├── models/
    ├── routes/
    └── services/

Organização MVC

O projeto utiliza uma organização baseada em MVC:

* Routes: definem os caminhos e métodos das requisições.
* Controllers: recebem as requisições, chamam os serviços e enviam as respostas.
* Services: executam as validações e regras de negócio.
* Models: realizam as operações de consulta e manipulação dos dados no MongoDB.

Configuração do projeto

1. Instalar as dependências

npm install

2. Configurar as variáveis de ambiente

Crie um arquivo .env na raiz da pasta controle-financeiro:

MONGO_URI=mongodb://127.0.0.1:27017
DB_NAME=controle_financeiro
PORT=3000

3. Iniciar o MongoDB

O banco de dados pode ser executado utilizando Docker.

4. Executar a API

npm start

Caso o projeto não possua o script start configurado, utilize o comando correspondente ao arquivo de inicialização, como:

node src/server.js

Rotas principais

Método	Endpoint	Função
GET	/	Verificar funcionamento da API
POST	/usuarios	Cadastrar usuário
GET	/usuarios	Listar usuários
GET	/usuarios/:id	Buscar usuário
PUT	/usuarios/:id	Atualizar usuário
DELETE	/usuarios/:id	Excluir usuário
POST	/contas	Cadastrar conta
GET	/contas	Listar contas
GET	/categorias	Listar categorias
POST	/categorias	Cadastrar categoria
POST	/lancamentos	Cadastrar lançamento
GET	/lancamentos	Listar lançamentos
POST	/metas	Cadastrar meta
GET	/metas	Listar metas
GET	/resumo-mensal	Consultar resumo mensal

As rotas também possuem operações específicas de busca, atualização, exclusão e consulta de saldo, conforme os recursos disponíveis.

Testes

As requisições da API foram realizadas utilizando o Postman, verificando o funcionamento dos métodos HTTP e as respostas retornadas pela aplicação.

Banco de dados

O MongoDB é utilizado para armazenar os dados de usuários, contas, categorias, lançamentos e metas.

A conexão com o banco é realizada pelo arquivo database.js, enquanto os Models são responsáveis pelas operações de acesso aos dados.

Autor

Projeto desenvolvido como atividade acadêmica do curso Técnico em Informática.