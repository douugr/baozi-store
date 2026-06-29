# Baozi Store API

API REST desenvolvida com Java e Spring Boot para gerenciamento de clientes, produtos e pedidos de uma pequena loja de pão chinês.

## Tecnologias

- Java 21
- Spring Boot 3.3.5
- Spring Data JPA
- H2 (banco em memória)

## Como executar

```bash
mvn spring-boot:run
```

A API estará disponível em `http://localhost:8080`.

## Endpoints

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| POST | /clientes | Criar cliente |
| GET | /clientes | Listar clientes |
| GET | /clientes/{id} | Buscar por ID |
| PUT | /clientes/{id} | Atualizar |
| DELETE | /clientes/{id} | Deletar |

> Mesmo padrão para `/produtos` e `/pedidos`.
