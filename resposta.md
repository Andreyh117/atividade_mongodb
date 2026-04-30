# Atividade MongoDB - CRUD

## Exercicio 1 - Criacao

```javascript
use("loja_virtual")

db.produtos.insertOne({
  nome: "Smartphone Galaxy A15",
  categoria: "Eletronicos",
  preco: 1299.90,
  marca: "Samsung",
  armazenamento: "128GB",
  cor: "Azul"
})

db.produtos.insertMany([
  {
    nome: "MongoDB na Pratica",
    categoria: "Livros",
    preco: 79.90,
    autor: "Joao Silva",
    editora: "Tech Books",
    paginas: 320
  },
  {
    nome: "Camiseta Basica",
    categoria: "Roupas",
    preco: 49.90,
    tamanho: "M",
    cor: "Preta",
    material: "Algodao"
  }
])
```

---

## Exercicio 2 - Consultas

```javascript
// Listar todos
db.produtos.find()

// Preco maior que 100
db.produtos.find({ preco: { $gt: 100 } })

// Categoria Eletronicos
db.produtos.find({ categoria: "Eletronicos" })

// Apenas nome e preco
db.produtos.find({}, { nome: 1, preco: 1, _id: 0 })
```

---

## Exercicio 3 - Atualizacao

```javascript
// Atualizar preco de um produto
db.produtos.updateOne(
  { nome: "Camiseta Basica" },
  { $set: { preco: 59.90 } }
)

// Adicionar campo estoque em todos
db.produtos.updateMany(
  {},
  { $set: { estoque: 100 } }
)

// Marcar roupas em promocao
db.produtos.updateMany(
  { categoria: "Roupas" },
  { $set: { promocao: true } }
)
```

---

## Exercicio 4 - Exclusao

```javascript
// Deletar um produto
db.produtos.deleteOne({ nome: "MongoDB na Pratica" })

// Deletar categoria inteira
db.produtos.deleteMany({ categoria: "Roupas" })
```
