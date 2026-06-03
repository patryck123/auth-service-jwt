# Auth Service JWT

Serviço de autenticação e autorização com **Spring Security**, **JWT** e controle de acesso por roles (ADMIN / USER).

## Tecnologias

- Java 17
- Spring Boot 3.2
- Spring Security
- JWT (JSON Web Token)
- Spring Data JPA / Hibernate
- PostgreSQL
- Maven
- Docker / Docker Compose
- Swagger / OpenAPI 3

## Funcionalidades

- Registro de novos usuários com senha criptografada (BCrypt)
- Login com geração de token JWT
- Controle de acesso por roles: `ROLE_USER` e `ROLE_ADMIN`
- Endpoint protegido `/api/users/me` retorna dados do usuário autenticado
- Painel de admin exclusivo com `@PreAuthorize`
- Tratamento centralizado de exceções (credenciais inválidas, validação, etc.)
- Documentação com Swagger UI

## Como Executar

### Com Docker

```bash
docker-compose up --build
```

Acesse: http://localhost:8081/swagger-ui.html

## Fluxo de Uso

1. **Registrar:** `POST /api/auth/register`
```json
{ "name": "Patryck", "email": "patryck@email.com", "password": "123456" }
```

2. **Login:** `POST /api/auth/login`
```json
{ "email": "patryck@email.com", "password": "123456" }
```
Retorna: `{ "token": "eyJ...", "type": "Bearer", ... }`

3. **Usar o token:** Header `Authorization: Bearer <token>`

## Estrutura

```
src/main/java/com/patryck/auth/
├── controller/   # AuthController, UserController
├── service/      # AuthService, UserDetailsServiceImpl
├── repository/   # UserRepository
├── entity/       # User, Role
├── dto/          # RegisterRequestDTO, LoginRequestDTO, AuthResponseDTO
├── security/     # JwtUtil, JwtFilter, SecurityConfig
└── exception/    # GlobalExceptionHandler
```

## Autor

**Patryck Martins Langsdorff** — Desenvolvedor Java Back End Junior

[![LinkedIn](https://img.shields.io/badge/LinkedIn-patryck--martins--langsdorff-blue)](https://www.linkedin.com/in/patryck-martins-langsdorff)
