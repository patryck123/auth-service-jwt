# 🔐 Auth Service JWT

Serviço completo de autenticação e autorização com Spring Security e JWT (JSON Web Token).

## 📋 Sobre o Projeto

Microsserviço dedicado ao controle de acesso. Implementa login seguro com senha criptografada (BCrypt), geração de token JWT, refresh token e controle de rotas por perfil de usuário (ADMIN e USER).

## ✨ Funcionalidades

- ✅ Registro de novos usuários
- ✅ Login com geração de JWT + Refresh Token
- ✅ Renovação de token sem novo login (refresh token)
- ✅ Controle de acesso por roles: `ROLE_ADMIN` e `ROLE_USER`
- ✅ Endpoints protegidos por perfil
- ✅ Senhas criptografadas com BCrypt
- ✅ Listagem de usuários (apenas ADMIN)
- ✅ Testes unitários com JUnit 5 e Mockito

## 🔗 Endpoints

| Método | Rota | Acesso | Descrição |
|--------|------|--------|-----------|
| POST | `/api/auth/register` | Público | Cadastrar novo usuário |
| POST | `/api/auth/login` | Público | Login e obter JWT |
| POST | `/api/auth/refresh` | Público | Renovar token |
| GET | `/api/users` | ADMIN | Listar todos os usuários |
| GET | `/api/users/me` | USER/ADMIN | Dados do usuário logado |
| DELETE | `/api/users/{id}` | ADMIN | Remover usuário |

## 🛠️ Tecnologias

- Java 17
- Spring Boot 3.2
- Spring Security 6
- JWT (JJWT library)
- PostgreSQL
- JUnit 5 + Mockito (testes)
- Docker & Docker Compose
- Lombok

## ▶️ Como Executar

```bash
docker-compose up -d
./mvnw spring-boot:run
```

## 🔑 Exemplo de uso

```json
POST /api/auth/login
{
  "email": "admin@email.com",
  "password": "senha123"
}

Resposta:
{
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "refreshToken": "eyJhbGciOiJIUzI1NiJ9...",
  "type": "Bearer"
}
```
