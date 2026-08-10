API Connect - Documentação do Projeto
📋 Escopo do Projeto
A API Connect é um Produto Mínimo Viável (MVP) desenvolvido em Node.js utilizando o microframework Express. O objetivo da aplicação é prover um sistema de gerenciamento de usuários eficiente e modularizado, seguindo os princípios de arquitetura REST, separação de responsabilidades (SoC) e tratamento rigoroso de códigos de status HTTP.

🛠️ Tecnologias Utilizadas
Node.js: Ambiente de execução JavaScript no servidor.

Express: Microframework para gerenciamento de rotas e requisições HTTP.

Nodemon: Ferramenta de desenvolvimento para reinicialização automática do servidor.

📂 Arquitetura de Diretórios
Plaintext
api-connect/
├── src/
│   ├── controllers/  # Lógica de negócio e manipulação de requisições
│   ├── routes/       # Mapeamento dos endpoints HTTP
│   └── server.js     # Ponto de entrada da aplicação
├── package.json      # Dependências e metadados do projeto
└── README.md         # Documentação da API
🔌 Endpoints Disponíveis
1. Cadastrar Usuário
Método: POST

Rota: /usuarios

Corpo da Requisição (JSON):

JSON
{
  "nome": "Seu Nome",
  "email": "seuemail@email.com"
}
Respostas:

201 Created: Retorna o usuário criado com sucesso (envolvido na chave data).

400 Bad Request: Retorna erro caso os campos obrigatórios não sejam preenchidos.

2. Listar Todos os Usuários
Método: GET

Rota: /usuarios

Resposta:

200 OK: Retorna a lista completa de usuários cadastrados.

3. Buscar Usuário por ID
Método: GET

Rota: /usuarios/:id

Resposta:

200 OK: Retorna os dados do usuário correspondente ao ID informado.

404 Not Found: Retorna erro caso o ID não exista.

4. Atualizar Usuário
Método: PUT

Rota: /usuarios/:id

Corpo da Requisição (JSON):

JSON
{
  "nome": "Nome Atualizado",
  "email": "novoemail@email.com"
}
Respostas:

200 OK: Retorna o usuário atualizado.

404 Not Found: Caso o ID não seja encontrado.

5. Deletar Usuário
Método: DELETE

Rota: /usuarios/:id

Respostas:

200 OK: Confirma a remoção do registro.

404 Not Found: Caso o ID não seja encontrado.