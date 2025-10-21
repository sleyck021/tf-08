# 🚀 TF React - Frontend com CRUD de Produtos

## 📋 Sobre o Projeto

Este projeto foi desenvolvido como uma aplicação full-stack com React no frontend e Node.js no backend, implementando um sistema completo de CRUD (Create, Read, Update, Delete) para produtos.

## ✨ Funcionalidades Implementadas

### 🛍️ **Sistema de Produtos**
- ✅ **Listagem de Produtos** - Interface visual com cards responsivos
- ✅ **Criação de Produtos** - Formulário React com validação em tempo real
- ✅ **Exclusão de Produtos** - Botões de ação com feedback visual
- ✅ **Formatação de Preços** - Valores em formato brasileiro (R$ X,XX)
- ✅ **Datas Formatadas** - Exibição no padrão DD/MM/AAAA

### 👥 **Sistema de Usuários**
- ✅ **Autenticação JWT** - Login seguro com tokens
- ✅ **Listagem de Usuários** - Interface administrativa
- ✅ **6 Usuários Pré-cadastrados** - Para testes

### 🎨 **Interface & UX**
- ✅ **React + TypeScript** - Tipagem completa e componentes reutilizáveis
- ✅ **Bootstrap 5** - Design responsivo e moderno
- ✅ **SPA (Single Page Application)** - Sem reloads de página
- ✅ **Loading States** - Indicadores visuais durante operações
- ✅ **Tratamento de Erros** - Mensagens informativas para o usuário

## 🏗️ Arquitetura Técnica

### **Frontend (React + TypeScript)**
```
resources/js/
├── Components/
│   ├── Products/
│   │   ├── Products.tsx              # Componente principal de produtos
│   │   ├── ProductCreateForm.tsx     # Formulário de criação
│   │   └── Products.types.ts         # Tipagens TypeScript
│   └── Users/
│       └── Users.tsx                 # Componente de usuários
├── api/
│   ├── productListApi.ts             # API para listagem
│   ├── productCreateApi.ts           # API para criação
│   └── productDeleteApi.ts           # API para exclusão
└── app.types.ts                      # Tipos globais
```

### **Backend (Node.js + Express)**
```
app/Http/Controllers/Product/Api/
├── ListProductController.js          # GET /api/products
├── CreateProductController.js        # POST /api/products
└── DeleteProductController.js        # DELETE /api/products/:id
```

### **Banco de Dados (PostgreSQL)**
- **users** - Tabela de usuários com autenticação
- **products** - Tabela de produtos com campos nome e preço

## 🚀 Como Executar

### **Pré-requisitos**
- Docker & Docker Compose
- Git

### **Instalação e Execução**

1. **Clone o repositório:**
```bash
git clone https://github.com/Kaitachi92/tf-react.git
cd tf-react
```

2. **Configure as variáveis de ambiente:**
```bash
# Windows
copy .env.example .env

# Linux/Mac
cp .env.example .env
```

3. **Edite o arquivo `.env`:**
```env
POSTGRES_USER=usuario_dev
POSTGRES_PASSWORD=senha123
POSTGRES_DB=minha_base
JWT_SECRET=meu_jwt_secret_super_seguro_123
```

4. **Suba a aplicação:**
```bash
docker compose up -d
```

5. **Execute as migrations:**
```bash
docker compose run --rm nodecli-container migrate
```

6. **Execute as seeds:**
```bash
docker compose run --rm nodecli-container seed
```

### **Acessos**
- **🌐 Aplicação:** http://localhost:8080
- **📚 API Docs:** http://localhost:8080/docs
- **🛍️ Produtos:** http://localhost:8080/products
- **👥 Usuários:** http://localhost:8080/users

### **Login de Teste**
- **Email:** user1@example.com
- **Senha:** 123456

## 🧪 Como Testar as Funcionalidades

### **Teste de Criação de Produtos:**
1. Acesse `/products`
2. Preencha o formulário à esquerda:
   - Nome: "Notebook Gamer"
   - Preço: "2599,90"
3. Clique em "Cadastrar"
4. ✅ Produto aparece imediatamente na lista

### **Teste de Exclusão de Produtos:**
1. Clique no botão "Excluir" (vermelho) de qualquer produto
2. ✅ Produto desaparece imediatamente da lista
3. ✅ Botão mostra "Excluindo..." durante a operação

### **APIs REST Disponíveis:**
```bash
# Listar produtos
GET http://localhost:8080/api/products

# Criar produto
POST http://localhost:8080/api/products
{
  "name": "Produto Teste",
  "price": 99.90
}

# Excluir produto
DELETE http://localhost:8080/api/products/1
```

## 🔧 Tecnologias Utilizadas

### **Frontend**
- React 18
- TypeScript
- Bootstrap 5
- Axios (HTTP client)
- Vite (Build tool)

### **Backend**
- Node.js
- Express.js
- JWT (Autenticação)
- bcrypt (Hash de senhas)
- Sequelize (ORM)

### **Banco de Dados**
- PostgreSQL 17

### **DevOps**
- Docker & Docker Compose
- Nginx (Proxy reverso)

## 📂 Estrutura do Projeto

```
tf-react/
├── app/                    # Backend (Controllers, Models, Commands)
├── resources/              # Frontend (React, CSS, Views)
├── database/               # Migrations e Seeds
├── docker/                 # Configurações Docker
├── routes/                 # Rotas da aplicação
├── config/                 # Configurações (DB, etc)
├── public/                 # Arquivos estáticos
└── docker-compose.yml      # Orquestração dos containers
```

## 🎯 Principais Características

### **Performance**
- ✅ SPA com React - Sem reloads desnecessários
- ✅ Build otimizado com Vite
- ✅ Cache de assets via Nginx

### **Segurança**
- ✅ Autenticação JWT
- ✅ Hash de senhas com bcrypt
- ✅ Validação de dados no frontend e backend

### **Experiência do Usuário**
- ✅ Interface responsiva
- ✅ Loading states visuais
- ✅ Tratamento de erros
- ✅ Feedback imediato nas operações

### **Desenvolvimento**
- ✅ TypeScript para tipagem forte
- ✅ Componentes React reutilizáveis
- ✅ Hot reload para desenvolvimento rápido
- ✅ Documentação Swagger das APIs

## 🤝 Contribuição

Este projeto foi desenvolvido como parte de um trabalho acadêmico, demonstrando:
- Integração frontend/backend
- Padrões de desenvolvimento React
- Arquitetura de APIs REST
- Containerização com Docker
- Boas práticas de UX/UI

---

**🎉 Projeto desenvolvido com foco em aprendizado e demonstração de competências técnicas em desenvolvimento full-stack moderno!**