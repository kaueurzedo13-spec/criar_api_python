# 📚 API de Gerenciamento de Livros

Esta API foi desenvolvida com o objetivo de **gerenciar livros** por meio de operações básicas de um sistema REST, permitindo **criar, consultar, atualizar e remover registros**.

---

## 🎯 Objetivo do Projeto

Criar uma **API RESTful** que disponibilize recursos para:

* 📖 Consulta de livros
* ➕ Cadastro de novos livros
* ✏️ Edição de livros existentes
* ❌ Exclusão de livros

O projeto é ideal para fins **educacionais**, estudos de **backend com Python/Flask** e prática de **boas práticas em APIs REST**.

---

## 🛠️ Tecnologias Utilizadas

* 🐍 **Python**
* 🌐 **Flask**
* 📦 JSON para troca de dados
* 🧪 Testes via Postman / Insomnia

---

## 🌍 URL Base

```text
http://localhost:5000
```

*(ou a porta configurada na aplicação)*

---

## 🔗 Endpoints da API

### 🔍 Listar todos os livros

```http
GET /livros
```

---

### ➕ Criar um novo livro

```http
POST /livros
```

📌 **Body (JSON):**

```json
{
  "id": 1,
  "titulo": "Nome do Livro",
  "autor": "Autor do Livro"
}
```

---

### 📘 Buscar livro por ID

```http
GET /livros/{id}
```

---

### ✏️ Atualizar um livro

```http
PUT /livros/{id}
```

📌 **Body (JSON):**

```json
{
  "titulo": "Novo Título",
  "autor": "Novo Autor"
}
```

---

### ❌ Excluir um livro

```http
DELETE /livros/{id}
```

---

## 📌 Padrões Utilizados

* Arquitetura **REST**
* Uso correto dos métodos HTTP (**GET, POST, PUT, DELETE**)
* Retorno de dados no formato **JSON**
* Separação clara de responsabilidades

---

## ▶️ Como Executar o Projeto

1. Clone o repositório:

```bash
git clone https://github.com/seu-usuario/seu-repositorio.git
```

2. Acesse a pasta do projeto:

```bash
cd seu-repositorio
```

3. Instale as dependências:

```bash
pip install flask
```

4. Execute a aplicação:

```bash
python app.py
```

---

## 👨‍💻 Autor

Desenvolvido por **Kaue Urzedo**
📌 Estudante e entusiasta de **Backend, APIs e Análise de Dados**

---

