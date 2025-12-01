# API de Usuários -- Requisitos Funcionais e Não Funcionais

Este documento descreve todos os requisitos necessários para construir
uma **API completa de usuários**, incluindo **autenticação JWT**,
**CRUD**, **validações** e **testes automatizados**, seguindo boas
práticas de desenvolvimento backend com Django REST Framework.

------------------------------------------------------------------------

## ✅ REQUISITOS FUNCIONAIS (o que o sistema deve fazer)

### **1. Cadastro de Usuário**

O sistema deve permitir criar um usuário com os seguintes campos
obrigatórios:

-   `nome`
-   `email` (único)
-   `senha` (armazenada de forma criptografada)

Validações necessárias:

-   Email válido
-   Email único
-   Senha mínima (ex: 6 caracteres)
-   Todos os campos obrigatórios devem ser preenchidos

------------------------------------------------------------------------

### **2. Login com JWT**

O usuário fornece email e senha.

Se correto, deve retornar:

``` json
{ 
  "access": "<jwt_access_token>", 
  "refresh": "<jwt_refresh_token>" 
}
```

Se incorreto → retornar **401 Unauthorized**.

------------------------------------------------------------------------

### **3. Refresh Token**

O sistema deve permitir gerar um novo token de acesso usando o token de
refresh.

------------------------------------------------------------------------

### **4. Recuperar Perfil (GET /me)**

Apenas com autenticação JWT (Bearer Token).

Deve retornar:

-   `id`
-   `nome`
-   `email`
-   `created_at`

------------------------------------------------------------------------

### **5. CRUD de Usuários**

Pode funcionar de duas formas:

-   ✔ **Modo simples**: o usuário só pode editar/deletar seu próprio
    perfil.
-   ✔ **Modo avançado**: administradores podem gerenciar todos os
    usuários.

Endpoints necessários:

#### **5.1 Listar usuários -- GET /users/**

-   Requer autenticação
-   Pode incluir paginação

#### **5.2 Detalhar um usuário -- GET /users/:id**

-   Requer autenticação

#### **5.3 Atualizar usuário -- PUT/PATCH /users/:id**

Validações:

-   Email único ao atualizar
-   Senha criptografada se enviada

#### **5.4 Deletar usuário -- DELETE /users/:id**

-   Apenas autenticado
-   Restrição conforme o modo escolhido (simples ou admin)

------------------------------------------------------------------------

### **6. Validações**

O sistema deve garantir:

-   Email único
-   Formato correto de email
-   Senha forte (opcional)
-   Bloqueio de updates indevidos (ex: alterar `id`)

------------------------------------------------------------------------

### **7. Testes básicos**

Deve incluir testes cobrindo:

-   Cadastro
-   Login e retorno dos tokens JWT
-   Refresh Token
-   Acesso a rotas protegidas
-   CRUD completo
-   Validações (email duplicado, senha fraca etc)

------------------------------------------------------------------------

## ✅ REQUISITOS NÃO FUNCIONAIS (qualidade e estrutura do sistema)

### **1. Segurança**

-   Senhas criptografadas com **PBKDF2** (Django padrão) ou bcrypt
-   JWT usando **djangorestframework-simplejwt**
-   CORS configurado
-   Rate limit (opcional, recomendado)

------------------------------------------------------------------------

### **2. Organização do Código**

O app deve estar separado, por exemplo:\
`user_auth_manager`

Arquivos essenciais:

-   `models.py`
-   `serializers.py`
-   `views.py`
-   `urls.py`
-   `tests.py`
-   `permissions.py` (opcional para admin)
-   `services.py` (opcional para regras de negócio)

------------------------------------------------------------------------

### **3. Performance**

-   Paginação na listagem
-   Queries otimizadas (`select_related`, `only`, `values`)
-   Cache (opcional)

------------------------------------------------------------------------

### **4. Logs e Monitoramento**

-   Logs de erros configurados
-   Registro de falhas de login (opcional)

------------------------------------------------------------------------

### **5. Padronização**

Respostas da API devem seguir o padrão:

``` json
{ "detail": "mensagem" }
```

Seguir convenção REST: - GET - POST - PUT/PATCH - DELETE

------------------------------------------------------------------------

### **6. Testes Automatizados**

Utilizar:

-   `pytest` ou `unittest`
-   `rest_framework.test.APIClient`

Testes devem rodar via:

``` bash
pytest
```

ou

``` bash
python manage.py test
```

------------------------------------------------------------------------

### **7. Documentação**

Gerar documentação automática usando:

-   **drf-spectacular**\
    ou\
-   **drf-yasg**

Documentação deve incluir:

-   Todos os endpoints
-   Exemplos de request e response
-   Schemas da API

------------------------------------------------------------------------

### **8. Deploy**

(opcional, porém recomendado)

-   Criar `Dockerfile`
-   Criar `docker-compose.yml`
-   Arquivo `.env`
-   Configurar banco PostgreSQL para produção

------------------------------------------------------------------------
