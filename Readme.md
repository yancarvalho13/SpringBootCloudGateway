
---

# Gateway de Autenticação — Documentação

Este projeto implementa um API Gateway responsável por centralizar as requisições dos clientes e encaminhá-las para os microserviços internos.
O gateway também gerencia o fluxo de autenticação, encaminhando credenciais ao microserviço de autenticação e retornando o JWT para o cliente.

---

## Endpoint de Login (Gateway)

URL:

```
POST http://localhost:8080/auth/login
```

Descrição:
Recebe email e password, repassa para o microserviço de autenticação e devolve o JWT gerado.

---

## Payload da Requisição

Envie os dados no body da requisição:

```json
{
  "email": "usuario@exemplo.com",
  "password": "123456"
}
```

---

## Exemplo de Resposta

```json
{
  "token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

---

## Uso do Token nas Requisições

Após o login, inclua o token no header Authorization em todas as requisições para microserviços protegidos.

Exemplo:

```
Authorization: Bearer SEU_TOKEN_AQUI
```

---

## Fluxo de Autenticação

1. O cliente chama `POST /auth/login` no Gateway.
2. O gateway encaminha email e senha para o microserviço auth-ms.
3. O auth-ms valida as credenciais e gera o JWT.
4. O gateway devolve o token ao cliente.
5. O cliente envia o token no header em todas as próximas requisições.
6. O gateway valida o token usando a chave pública antes de encaminhar para qualquer microserviço.

---

## Exemplo de Requisição Protegida

```
GET http://localhost:8080/auth/login/test-admin
GET http://localhost:8080/auth/login/test-professor
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
```

---
