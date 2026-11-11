# Sabor Express 🍽️

Aplicação de linha de comando desenvolvida em Python para praticar os fundamentos da Programação Orientada a Objetos (POO), utilizando o contexto de gerenciamento de restaurantes.

## 📌 Sobre o projeto

O Sabor Express permite cadastrar restaurantes por meio de objetos Python, registrar avaliações de clientes, calcular médias de notas e controlar o estado de funcionamento dos estabelecimentos.

O projeto foi desenvolvido como exercício prático de programação orientada a objetos, com foco na organização do código e na interação entre classes.

## ⚙️ Funcionalidades

- Criação de restaurantes com nome e categoria.
- Registro de avaliações associadas aos restaurantes.
- Cálculo da média das avaliações.
- Alternância entre os estados ativo e inativo.
- Listagem dos restaurantes com suas respectivas informações.
- Exibição visual do estado de funcionamento.

## 🧰 Tecnologias

- Python 3
- Programação Orientada a Objetos
- Git e GitHub

## 🏗️ Estrutura do projeto

```text
Sabor_Express/
│
├── app.py
├── .gitignore
│
└── modelos/
    ├── restaurante.py
    └── avaliacao.py
```

### Organização dos arquivos

- `app.py`: ponto de entrada da aplicação e criação dos objetos de restaurante.
- `modelos/restaurante.py`: classe responsável pelos restaurantes, avaliações, cálculo de médias e estado de funcionamento.
- `modelos/avaliacao.py`: classe que representa as avaliações dos clientes.

## 🚀 Como executar

**1. Clone o repositório:**

```bash
git clone https://github.com/ThiagoFeio/Sabor_Express.git
```

**2. Entre na pasta do projeto:**

```bash
cd Sabor_Express
```

**3. Execute a aplicação:**

```bash
python3 app.py
```

Não são necessárias bibliotecas externas para executar a versão atual.

## 🧠 Conceitos de programação aplicados

O projeto exercita os seguintes conceitos:

- Classes e instanciação de objetos.
- Construtores (`__init__`).
- Encapsulamento por convenção de atributos.
- Métodos de instância e métodos de classe.
- Propriedades com `@property`.
- Métodos especiais, como `__str__`.
- Atributos de classe.
- Composição entre objetos.
- Listas e operações matemáticas.
- Modularização e importação de classes.

## 📚 Objetivo de aprendizagem

Consolidar os fundamentos de Python e orientação a objetos por meio da construção de uma aplicação funcional, evoluindo gradualmente para projetos com APIs, persistência de dados, testes automatizados e integração com serviços externos.

---

**Autor:** Thiago Feio

**GitHub:** [ThiagoFeio](https://github.com/ThiagoFeio)
