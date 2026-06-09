# API Rest Simples em PHP

Esta é uma API Rest simples desenvolvida em PHP nativo que gerencia uma lista de produtos utilizando os métodos HTTP essenciais: GET, POST, PUT e DELETE.

## Rotas

A rota principal da API é `/public/index.php/produtos`.

### 1. Listar todos os produtos (GET)
* **URL:** `http://localhost/public/index.php/produtos`
* **Descrição:** Retorna a lista de todos os produtos cadastrados.

### 2. Cadastrar um produto (POST)
* **URL:** `http://localhost/public/index.php/produtos`
* **Corpo da Requisição (JSON):**
```json
{
  "nome": "Teclado Mecânico",
  "preco": 250.00
}
