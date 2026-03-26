#  Fintech Microservices Architecture

> Uma Prova de Conceito (PoC) de um aplicativo financeiro escalável, utilizando o padrão Backend For Frontend (BFF) e microsserviços.

![Status](https://img.shields.io/badge/Status-Em%20Desenvolvimento%20(Arquitetura)-blue)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-43853D?style=flat&logo=node.js&logoColor=white)
![Java](https://img.shields.io/badge/Java_Spring-ED8B00?style=flat&logo=spring&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat&logo=postgresql&logoColor=white)

##  Sobre o Projeto
Este projeto tem como objetivo simular a arquitetura central de uma carteira digital (Digital Wallet). O foco não é apenas a interface de usuário, mas a resiliência, segurança e comunicação eficiente entre as camadas do sistema, aplicando práticas de mercado para ambientes de alta disponibilidade.

O sistema resolve problemas comuns no desenvolvimento mobile corporativo, como *over-fetching* de dados móveis e acoplamento de regras de negócio na camada de apresentação.

## Arquitetura

O projeto adota uma arquitetura distribuída baseada no padrão **Backend For Frontend (BFF)**.

1. **Mobile Client (React Native):** Camada de apresentação focada na experiência do usuário e em estratégias *Offline-First*.
2. **API Gateway / BFF (Node.js):** Camada de orquestração. Intercepta requisições do mobile, lida com autenticação inicial, cache e formatação de payloads.
3. **Core Financial Services (Java / Spring Boot):** Camada de domínio profundo. Responsável pelo processamento transacional (ACID), cálculos de saldo e aplicação rigorosa das regras de negócio usando *Clean Architecture*.
4. **Database (PostgreSQL):** Persistência relacional garantindo a integridade dos dados financeiros.

### Fluxo de Comunicação (Diagrama C4 - Container)

```mermaid
graph TD
    Client[ App React Native] -->|JSON / HTTPS| BFF[ Node.js BFF]
    BFF -->|REST API Interna| Core[ Java Spring Boot Core]
    Core -->|JPA / Hibernate| DB[( PostgreSQL)]
    
    classDef mobile fill:#61DAFB,stroke:#333,stroke-width:2px,color:#000;
    classDef node fill:#43853D,stroke:#333,stroke-width:2px,color:#fff;
    classDef java fill:#ED8B00,stroke:#333,stroke-width:2px,color:#fff;
    classDef db fill:#316192,stroke:#333,stroke-width:2px,color:#fff;
    
    class Client mobile;
    class BFF node;
    class Core java;
    class DB db;