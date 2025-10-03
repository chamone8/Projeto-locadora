# 🚗 Projeto Locadora Lucas

## 📌 Descrição
Sistema de **locação de veículos**, onde inicialmente será possível **cadastrar** e **listar** veículos.  
O projeto será composto por um **backend (API REST em Node.js + SQL Server)** e um **frontend (React.js)**.

---

## 📌 Funcionalidades

### API (Backend)
- `POST /automoveis/create` → Cadastrar um veículo.  
- `GET /automoveis/getAll` → Listar todos os veículos cadastrados.  

### Front-End
- **Tela de Cadastro de Veículo** (formulário com os campos obrigatórios).  
- **Tela de Listagem de Veículos** (mostra todos os veículos cadastrados).  

---

## 📌 Estrutura do Veículo
Cada veículo terá os seguintes atributos:

- `id` (chave primária – gerada automaticamente)  
- `nome`  
- `marca`  
- `descricao`  
- `ano`  
- `placa`  
- `dataCriacao`  
- `dataAlteracao`  

⚠️ **Padrão de nomenclatura:** sempre em minúsculo, sem acentuação ou caracteres especiais.

---

## 📌 Banco de Dados

- **Banco:** `ProjetoLocadoraLucas`  
- **Tabela inicial:** `automoveis`  

### Estrutura da tabela
```sql
CREATE TABLE automoveis (
    id INT PRIMARY KEY IDENTITY(1,1),
    nome VARCHAR(100) NOT NULL,
    marca VARCHAR(100) NOT NULL,
    descricao VARCHAR(255),
    ano INT NOT NULL,
    placa VARCHAR(20) NOT NULL,
    dataCriacao DATETIME DEFAULT GETDATE(),
    dataAlteracao DATETIME NULL
);
```
📌 Tecnologias Utilizadas
Backend

Node.js

Express.js

Sequelize (ou TypeORM)

SQL Server

Frontend

React.js

Axios (requisições HTTP)

React Router (navegação entre páginas)

📌 Passo a Passo de Instalação
1. Banco de Dados

Instalar SQL Server.

Instalar SQL Server Management Studio (SSMS).

Criar banco ProjetoLocadoraLucas.

Criar a tabela automoveis com o script acima.

2. Backend
# Clonar repositório
git clone https://github.com/seu-usuario/ProjetoLocadoraLucas.git

# Entrar na pasta backend
cd backend

# Instalar dependências
npm install

# Rodar o servidor
npm run dev


O backend ficará disponível em:

http://localhost:3000

3. Frontend
# Entrar na pasta frontend
cd frontend

# Instalar dependências
npm install

# Rodar aplicação
npm start


O frontend ficará disponível em:

http://localhost:5173

📌 Roadmap

 Configurar SQL Server + SSMS https://www.youtube.com/watch?v=QOXiRS1yWhE

 Criar banco ProjetoLocadoraLucas

 Criar tabela automoveis

 Criar API Node.js com rotas /automoveis/create e /automoveis/getAll

 Criar tela de cadastro de veículo no React

 Criar tela de listagem de veículos no React

📌 Próximos Passos

Finalizar implementação do backend.

Conectar frontend ao backend via Axios.

Adicionar melhorias (edição e exclusão de veículos, validações, paginação etc.).
