# NLW Connect 2025

> **Nota:** Este é um projeto de estudo desenvolvido durante o evento **NLW Connect - React** da Rocketseat.

## 📋 Sobre o Projeto

O **NLW Connect 2025** é uma aplicação backend que implementa um sistema de referência e ranking em tempo real. O projeto demonstra como construir uma API robusta utilizando tecnologias modernas, integrando banco de dados PostgreSQL com cache Redis para otimizar consultas de dados de ranking e contagem de convites.

A proposta principal é criar um sistema onde usuários podem se inscrever em um evento, compartilhar links de convite e visualizar um ranking em tempo real baseado no número de pessoas que aceitaram seus convites.

## 🛠 Tecnologias Utilizadas

### 1. IDE
- **Visual Studio Code** - Editor de código

### 2. Bibliotecas
- **Fastify** (v5.2.1) - Framework web rápido e eficiente
- **Drizzle ORM** (v0.39.1) - ORM type-safe para TypeScript
- **PostgreSQL** - Banco de dados relacional
- **Redis** (ioredis v5.4.2) - Cache em memória para dados de ranking
- **Zod** (v3.24.1) - Validação de schemas TypeScript
- **Fastify Swagger** (v9.4.2) - Documentação automática da API
- **Fastify CORS** (v10.0.2) - Controle de requisições cross-origin

### 3. Métodos
- **RESTful API** - Padrão arquitetural para APIs
- **Type Safety** - Uso de TypeScript para segurança de tipos
- **Schema Validation** - Validação com Zod
- **ORM Queries** - Consultas otimizadas com Drizzle

### 4. Metodologias
- **Sorted Sets (Redis)** - Estrutura de dados para ranking eficiente
- **Hash Maps (Redis)** - Armazenamento de contadores de cliques
- **Migrations** - Versionamento de schema do banco de dados
- **ESM Modules** - Módulos ECMAScript

## 📌 Requisitos do Projeto

- ✅ Usuários podem se inscrever com nome e email
- ✅ Sistema de referência com compartilhamento de links
- ✅ Ranking em tempo real baseado em convites aceitos
- ✅ Contagem de cliques em links de convite
- ✅ Visualização de posição do usuário no ranking
- ✅ API documentada com Swagger/OpenAPI
- ✅ Tratamento de dados duplicados (mesmo email)
- ✅ Suporte a CORS

## 🚀 Funcionalidades Principais

### Endpoints da API

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| POST | `/subscriptions` | Inscrever novo usuário no evento |
| GET | `/ranking` | Obter top 3 usuários do ranking |
| GET | `/subscribers/:subscriberId/ranking/count` | Contar convites aceitos |
| GET | `/subscribers/:subscriberId/ranking/clicks` | Contar cliques no link de convite |
| GET | `/subscribers/:subscriberId/ranking/position` | Obter posição no ranking |
| GET | `/invites/:subscriberId` | Acessar link de convite |

## 📦 Estrutura do Projeto
src/
├── drizzle/ # Configuração ORM e migrations
├── functions/ # Lógica de negócio
├── redis/ # Cliente Redis
├── routes/ # Definição de rotas
├── env.ts # Variáveis de ambiente
└── server.ts # Configuração do servidor

## 🔧 Como Executar

### Pré-requisitos
- Node.js 20+
- Docker e Docker Compose

### Instalação

1. Clone o repositório
2. Instale as dependências:
```bash
npm install

📚 Scripts Disponíveis
npm run dev - Inicia servidor em modo desenvolvimento
npm run db:generate - Gera migrations do schema
npm run db:migrate - Executa migrations
npm run build - Compila o projeto para produção
npm start - Inicia o servidor de produção
🎯 Diferenciais Técnicos
Validação de Schema: Uso de Zod para garantir dados válidos
Cache com Redis: Otimização de queries frequentes
Type-Safe ORM: Drizzle fornece type checking em tempo de desenvolvimento
API Documentada: Swagger/OpenAPI gerado automaticamente
Migrations Versionadas: Controle de versão do banco de dados
👥 Pessoas Desenvolvedoras
Gabrielly Mossa
📖 Referências e Observações
Este projeto foi desenvolvido como material educacional durante o NLW Connect da Rocketseat
A arquitetura utiliza padrões modernos de desenvolvimento backend
Redis é utilizado para armazenar dados transitórios de ranking
PostgreSQL mantém dados persistentes de usuários
O projeto está pronto para ser estendido com autenticação e mais funcionalidades
📝 Licença
ISC