# Fintech Microservices Architecture

Estrutura inicial de um projeto financeiro com arquitetura em camadas usando:

- `mobile-app` em React Native com Expo
- `bff-node` em Node.js com Express
- `core-java` em Spring Boot
- `postgres` via Docker Compose

O `docker-compose` sobe a infraestrutura backend. O `mobile-app` roda separado, via Expo.

## Estrutura

```text
meu-projeto-financeiro/
├── docker-compose.yml
├── README.md
├── mobile-app/
├── bff-node/
└── core-java/
```

## Arquitetura

```mermaid
graph TD
    Mobile[React Native App] -->|HTTP JSON| BFF[Node.js BFF]
    BFF -->|REST interno| Core[Spring Boot Core]
    Core -->|JDBC| DB[(PostgreSQL)]
```

## O que foi criado

### `mobile-app`

App Expo simples com uma tela inicial que tenta consumir `GET /api/dashboard` do BFF.

### `bff-node`

API Node.js com dois endpoints:

- `GET /health`
- `GET /api/dashboard`

O endpoint `/api/dashboard` consulta o core Java e devolve um payload já adaptado para o app.

### `core-java`

API Spring Boot com:

- actuator habilitado
- endpoint `GET /api/accounts/summary`
- configuração inicial de datasource PostgreSQL

## Como rodar com Docker

Na raiz do projeto:

```bash
docker compose up --build
```

Serviços disponíveis:

- BFF Node: `http://localhost:3000/health`
- Core Java: `http://localhost:8080/api/accounts/summary`
- PostgreSQL: `localhost:5432`

## Como rodar localmente por pasta

### 1. Core Java

```bash
cd core-java
mvn spring-boot:run
```

### 2. BFF Node

```bash
cd bff-node
npm install
npm run dev
```

### 3. Mobile App

```bash
cd mobile-app
npm install
npm start
```

## Observações importantes

- No `mobile-app/App.js`, a URL padrão está como `http://localhost:3000/api/dashboard`.
- Em Android Emulator normalmente você vai trocar `localhost` por `10.0.2.2`.
- Em dispositivo físico, use o IP da sua máquina na rede local.

## Próximos passos sugeridos

- adicionar autenticação com JWT no BFF
- persistir contas e transações no core Java
- versionar APIs internas
- incluir testes automatizados e observabilidade
