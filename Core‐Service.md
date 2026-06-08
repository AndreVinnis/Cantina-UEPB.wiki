# ⚙️ Core Service

Documentação técnica do Core Service — responsável pelo gerenciamento de cantinas, cardápios e autenticação.

---

## Visão Geral

O Core Service é o serviço central de domínio do sistema. Ele mantém o cadastro das cantinas e de seus respectivos cardápios, e é o único serviço que emite tokens JWT — usados pelos funcionários para acessar rotas protegidas em todos os demais serviços.

Cada cantina possui seu próprio conjunto de itens de cardápio e suas próprias credenciais de acesso (e-mail e senha). Não existe catálogo global compartilhado entre cantinas.

**Tecnologias:** Java 21 · Spring Boot · Spring Security · Spring Data JPA · MySQL · JWT (jjwt)

---

## Responsabilidades

- Cadastro e gerenciamento de cantinas
- Cadastro e gerenciamento de itens do cardápio por cantina
- Autenticação da cantina (por e-mail/senha) e emissão de JWT
- Exposição pública do cardápio para clientes anônimos (alunos)
- Gerenciamento do modo de disponibilidade dos itens (`DISPONIBILIDADE_SIMPLES` ou `CONTROLE_ESTOQUE`)
- Atualização da disponibilidade de itens com `CONTROLE_ESTOQUE` quando notificado pelo Order Service (estoque zerado ou reabastecido)

O Core Service **não** processa pedidos, pagamentos, notificações ou movimentações de estoque. Essas responsabilidades pertencem ao Order Service e ao Payment Service respectivamente.

---

## Estrutura de Pacotes

```
core-service/
└── src/main/java/com/cantinas/core/
    ├── auth/
    │   ├── AuthController.java
    │   ├── AuthService.java
    │   └── dto/
    │       ├── LoginRequestDTO.java
    │       └── LoginResponseDTO.java
    ├── cantina/
    │   ├── Cantina.java                  # Entidade JPA
    │   ├── CantinaController.java
    │   ├── CantinaService.java
    │   ├── CantinaRepository.java
    │   └── dto/
    │       ├── CantinaRequestDTO.java
    │       └── CantinaResponseDTO.java
    ├── cardapio/
    │   ├── ItemCardapio.java             # Entidade JPA
    │   ├── ModoDisponibilidade.java      # Enum: DISPONIBILIDADE_SIMPLES, CONTROLE_ESTOQUE
    │   ├── ItemCardapioController.java
    │   ├── ItemCardapioService.java
    │   ├── ItemCardapioRepository.java
    │   └── dto/
    │       ├── ItemCardapioRequestDTO.java
    │       └── ItemCardapioResponseDTO.java
    ├── config/
    │   ├── SecurityConfig.java
    │   └── JwtConfig.java
    └── exception/
        ├── GlobalExceptionHandler.java
        └── ResourceNotFoundException.java
```

---

## Entidades e Modelo de Dados

### Cantina

Representa uma cantina cadastrada no sistema. Contém as credenciais de acesso (e-mail e senha), permitindo que qualquer funcionário da cantina efetue login com essas informações.

| Atributo      | Tipo                  | Descrição                                        |
|---------------|-----------------------|--------------------------------------------------|
| `id`          | `String (UUID)`       | Identificador único gerado automaticamente       |
| `nome`        | `String`              | Nome da cantina — obrigatório                    |
| `localizacao` | `String`              | Localização física — obrigatório                 |
| `email`       | `String`              | E-mail de acesso, único no sistema — obrigatório |
| `senhaHash`   | `String`              | Senha armazenada com BCrypt — obrigatório        |
| `ativa`       | `boolean`             | Indica se a cantina está ativa                   |
| `itens`       | `List<ItemCardapio>`  | Itens do cardápio vinculados a esta cantina      |

### ItemCardapio

Representa um item do cardápio vinculado a uma cantina específica.

| Atributo            | Tipo                  | Descrição                                                                                     |
|---------------------|-----------------------|-----------------------------------------------------------------------------------------------|
| `id`                | `String (UUID)`       | Identificador único gerado automaticamente                                                    |
| `nome`              | `String`              | Nome do item — obrigatório                                                                    |
| `descricao`         | `String`              | Descrição opcional do item                                                                    |
| `preco`             | `BigDecimal`          | Preço do item — obrigatório                                                                   |
| `categoria`         | `CategoriaItem`       | Enum: `LANCHE`, `BEBIDA`, `SOBREMESA`                                                         |
| `disponivel`        | `boolean`             | Indica se o item está disponível no momento                                                   |
| `modoDisponibilidade` | `ModoDisponibilidade` | Enum: `DISPONIBILIDADE_SIMPLES` ou `CONTROLE_ESTOQUE` — padrão: `DISPONIBILIDADE_SIMPLES`   |
| `estoque`           | `Integer`             | Quantidade disponível no estoque atualmente (caso tenha)                                      |
| `cantina`           | `Cantina`             | Cantina à qual este item pertence — FK cantina_id                                             |

### `ModoDisponibilidade` (Enum)

| Valor                  | Descrição                                                                                                              |
|------------------------|------------------------------------------------------------------------------------------------------------------------|
| `DISPONIBILIDADE_SIMPLES` | A disponibilidade é gerenciada manualmente pelo atendente via endpoint. Sem controle de quantidade.                 |
| `CONTROLE_ESTOQUE`     | A disponibilidade é controlada automaticamente pelo Order Service com base na quantidade em estoque. O atendente define a quantidade no início do dia e o sistema zera a disponibilidade quando o estoque acaba. |

> O campo `disponivel` continua existindo para ambos os modos. Para itens com `CONTROLE_ESTOQUE`, ele é atualizado automaticamente pelo Order Service — não deve ser alterado manualmente pelo atendente enquanto o controle de estoque estiver ativo.

### Diagrama de Relacionamento

```
Cantina 1 ──────< ItemCardapio
```

---

## Classes Principais

### AuthService

Responsável por validar as credenciais da cantina e emitir o JWT.

| Atributo              | Tipo                 | Descrição                                               |
|-----------------------|----------------------|---------------------------------------------------------|
| `cantinaRepository`   | `CantinaRepository`  | Dependência injetada para buscar a cantina pelo e-mail  |
| `jwtConfig`           | `JwtConfig`          | Dependência injetada para assinar o token               |
| `passwordEncoder`     | `PasswordEncoder`    | Dependência injetada para validação BCrypt da senha     |

**Fluxo do método `login`:**

1. Busca a cantina pelo e-mail informado
2. Valida a senha com BCrypt
3. Monta o payload: `{ sub: cantina.id, cantinaId: cantina.id, role: "CANTINA" }`
4. Assina e retorna o JWT

**Payload JWT gerado:**

```json
{
  "sub":       "uuid-da-cantina",
  "cantinaId": "uuid-da-cantina",
  "role":      "CANTINA",
  "iat":       1700000000,
  "exp":       1700086400
}
```

### JwtConfig

Centraliza a geração e validação de tokens. O `JWT_SECRET` é lido de variável de ambiente — nunca hardcoded.

| Atributo       | Tipo     | Descrição                                                        |
|----------------|----------|------------------------------------------------------------------|
| `secret`       | `String` | Secret para assinar o token — injetado via `${jwt.secret}`       |
| `expirationMs` | `long`   | Tempo de expiração em ms — injetado via `${jwt.expiration-ms}`   |

### SecurityConfig

Define quais rotas são públicas e quais exigem JWT válido.

**Rotas públicas (sem JWT):**
- `GET  /cantinas`
- `GET  /cantinas/{id}`
- `GET  /cantinas/{id}/cardapio`
- `POST /auth/login`

**Rotas protegidas (JWT obrigatório):**
- `POST / PUT / DELETE /cantinas/**`
- `POST / PUT / DELETE /cantinas/{id}/cardapio/**`
- `PATCH /cantinas/{id}/cardapio/{itemId}/disponibilidade`
- `PATCH /cantinas/{id}/cardapio/{itemId}/disponibilidade-estoque` *(chamada interna do Order Service)*

---

## Endpoints da API

### Resumo

| Método   | Path                                                               | Acesso     | Descrição                                                   |
|----------|--------------------------------------------------------------------|------------|-------------------------------------------------------------|
| `POST`   | `/auth/login`                                                      | Público    | Autentica e retorna JWT                                     |
| `GET`    | `/cantinas`                                                        | Público    | Lista cantinas ativas                                       |
| `GET`    | `/cantinas/{id}`                                                   | Público    | Detalha uma cantina                                         |
| `POST`   | `/cantinas`                                                        | Protegido  | Cadastra cantina                                            |
| `PUT`    | `/cantinas/{id}`                                                   | Protegido  | Atualiza cantina                                            |
| `DELETE` | `/cantinas/{id}`                                                   | Protegido  | Desativa cantina (soft delete)                              |
| `GET`    | `/cantinas/{id}/cardapio`                                          | Público    | Lista itens disponíveis                                     |
| `POST`   | `/cantinas/{id}/cardapio`                                          | Protegido  | Adiciona item                                               |
| `PUT`    | `/cantinas/{id}/cardapio/{itemId}`                                 | Protegido  | Atualiza item                                               |
| `PATCH`  | `/cantinas/{id}/cardapio/{itemId}/disponibilidade`                 | Protegido  | Alterna disponibilidade (apenas `DISPONIBILIDADE_SIMPLES`)  |
| `PATCH`  | `/cantinas/{id}/cardapio/{itemId}/disponibilidade-estoque`         | Interno    | Atualiza disponibilidade por estoque (Order Service)        |
| `DELETE` | `/cantinas/{id}/cardapio/{itemId}`                                 | Protegido  | Remove item                                                 |

---

### Autenticação

#### `POST /auth/login`

Autentica a cantina e retorna o JWT. Qualquer funcionário que possua o e-mail e senha da cantina pode realizar o login.

**Request body:**
```json
{
  "email": "cantina@escola.com",
  "senha": "senha123"
}
```

**Response `200 OK`:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "cantina": {
    "id":          "uuid",
    "nome":        "Cantina Central",
    "localizacao": "Bloco A — Térreo"
  }
}
```

**Response `401 Unauthorized`:** credenciais inválidas.

---

### Cantinas

#### `GET /cantinas`
Lista todas as cantinas ativas. **Público.**

#### `GET /cantinas/{id}`
Retorna os dados de uma cantina específica. **Público.**

#### `POST /cantinas`
Cadastra uma nova cantina. **Protegido.** *(uso administrativo)*

**Request body:**
```json
{
  "nome":        "Cantina Central",
  "localizacao": "Bloco A — Térreo",
  "email":       "cantina@escola.com",
  "senha":       "senha123"
}
```

#### `PUT /cantinas/{id}`
Atualiza os dados de uma cantina. **Protegido.**

#### `DELETE /cantinas/{id}`
Desativa uma cantina (soft delete — altera o campo `ativa` para `false`). **Protegido.**

---

### Cardápio

#### `GET /cantinas/{cantinaId}/cardapio`
Retorna todos os itens disponíveis do cardápio de uma cantina. **Público.**

A resposta inclui o campo `modoDisponibilidade`, permitindo que o frontend saiba quais itens possuem controle de estoque e quais são gerenciados manualmente.

**Response `200 OK`:**
```json
[
  {
    "id":                  "uuid-1",
    "nome":                "Pastel de Carne",
    "descricao":           "Pastel frito com recheio de carne moída",
    "preco":               8.00,
    "categoria":           "LANCHE",
    "disponivel":          true,
    "modoDisponibilidade": "CONTROLE_ESTOQUE"
  },
  {
    "id":                  "uuid-2",
    "nome":                "Coxinha",
    "descricao":           "Coxinha de frango com catupiry",
    "preco":               6.50,
    "categoria":           "LANCHE",
    "disponivel":          true,
    "modoDisponibilidade": "DISPONIBILIDADE_SIMPLES"
  }
]
```

#### `POST /cantinas/{cantinaId}/cardapio`
Adiciona um novo item ao cardápio da cantina. **Protegido.**

O `cantinaId` do token JWT deve corresponder ao `cantinaId` da rota — uma cantina só pode gerenciar o próprio cardápio.

O campo `modoDisponibilidade` é opcional e assume `DISPONIBILIDADE_SIMPLES` por padrão.

**Request body:**
```json
{
  "nome":                "Pastel de Carne",
  "descricao":           "Pastel frito com recheio de carne moída",
  "preco":               8.00,
  "categoria":           "LANCHE",
  "disponivel":          true,
  "modoDisponibilidade": "CONTROLE_ESTOQUE"
}
```

#### `PUT /cantinas/{cantinaId}/cardapio/{itemId}`
Atualiza um item do cardápio, incluindo a possibilidade de alterar o `modoDisponibilidade`. Mesmo controle de autorização por `cantinaId`. **Protegido.**

> Ao alterar o `modoDisponibilidade` de `CONTROLE_ESTOQUE` para `DISPONIBILIDADE_SIMPLES`, o registro de estoque correspondente no Order Service deixa de ser utilizado, mas não é removido automaticamente. Recomenda-se comunicar a equipe para limpeza manual se necessário.

#### `PATCH /cantinas/{cantinaId}/cardapio/{itemId}/disponibilidade`
Alterna a disponibilidade de um item sem editar os demais campos. **Protegido.**

**Restrição:** este endpoint só pode ser utilizado em itens com `modoDisponibilidade = DISPONIBILIDADE_SIMPLES`. Tentativas de alterar manualmente a disponibilidade de itens com `CONTROLE_ESTOQUE` retornam `422 Unprocessable Entity`, pois a disponibilidade desses itens é controlada automaticamente pelo Order Service.

**Request body:**
```json
{
  "disponivel": false
}
```

**Response `422 Unprocessable Entity` (item com CONTROLE_ESTOQUE):**
```json
{
  "status": 422,
  "erro": "Operação não permitida",
  "mensagem": "A disponibilidade deste item é gerenciada automaticamente pelo controle de estoque. Use o endpoint de abastecimento no Order Service."
}
```

#### `PATCH /cantinas/{cantinaId}/cardapio/{itemId}/disponibilidade-estoque`
Endpoint **interno**, chamado exclusivamente pelo Order Service para atualizar a disponibilidade de itens com `CONTROLE_ESTOQUE` quando o estoque zera ou é reabastecido.

Não deve ser exposto publicamente pelo API Gateway.

**Request body:**
```json
{
  "disponivel": false
}
```

**Response `200 OK`:**
```json
{
  "id":         "uuid-do-item",
  "disponivel": false
}
```

**Response `422 Unprocessable Entity`:** retornado se o item possuir `modoDisponibilidade = DISPONIBILIDADE_SIMPLES`, pois itens simples não devem ter sua disponibilidade alterada por este endpoint.

#### `DELETE /cantinas/{cantinaId}/cardapio/{itemId}`
Remove um item do cardápio. **Protegido.**

---

## Integrações com Outros Serviços

### API Gateway

O Core Service se registra no Eureka sob o nome `core-service`. O API Gateway roteia para ele as requisições cujos paths começam com `/cantinas` e `/auth`.

O endpoint `PATCH /cantinas/{id}/cardapio/{itemId}/disponibilidade-estoque` **não deve ser roteado pelo API Gateway para o público externo** — apenas chamadas internas de outros serviços (via rede interna do Docker/Kubernetes) devem alcançá-lo.

O Core Service é o **emissor** do JWT. O API Gateway e os demais serviços apenas validam o token usando o mesmo secret — nunca chamam o Core Service para verificar autenticação.

### Order Service

O Order Service consome o endpoint público `GET /cantinas/{cantinaId}/cardapio` para exibir ao aluno os itens disponíveis no momento do pedido e validar se os itens solicitados existem, estão disponíveis e qual é o seu `modoDisponibilidade`.

Adicionalmente, o Order Service chama o endpoint interno `PATCH /cantinas/{cantinaId}/cardapio/{itemId}/disponibilidade-estoque` nos seguintes momentos:

- Quando o estoque de um item com `CONTROLE_ESTOQUE` chega a `0` → seta `disponivel = false`.
- Quando o estoque é reabastecido via `PUT /estoque/{cantinaId}` e a quantidade passa a ser > 0 → seta `disponivel = true`.

### Zipkin

O Core Service envia spans ao Zipkin via Micrometer Tracing. Cada requisição recebe um `traceId` propagado nos headers HTTP, permitindo rastrear o caminho completo de uma operação entre serviços.

**Dependências (`pom.xml`):**
```xml
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-tracing-bridge-brave</artifactId>
</dependency>
<dependency>
    <groupId>io.zipkin.reporter2</groupId>
    <artifactId>zipkin-reporter-brave</artifactId>
</dependency>
```

**`application.properties`:**
```properties
management.tracing.sampling.probability=1.0
management.zipkin.tracing.endpoint=http://zipkin:9411/api/v2/spans
```

---

## Variáveis de Ambiente

| Variável             | Descrição                                  | Exemplo                                    |
|----------------------|--------------------------------------------|--------------------------------------------|
| `DB_URL`             | URL de conexão com o MySQL                 | `jdbc:mysql://mysql-core:3306/core_db`     |
| `DB_USERNAME`        | Usuário do banco                           | `root`                                     |
| `DB_PASSWORD`        | Senha do banco                             | `senha`                                    |
| `JWT_SECRET`         | Secret para assinar e validar tokens       | string longa e aleatória                   |
| `JWT_EXPIRATION_MS`  | Tempo de expiração do token em ms          | `86400000` (24h)                           |
| `EUREKA_URL`         | Endereço do Eureka Server                  | `http://eureka-server:8761/eureka`         |

---

*Próximo: [Order Service](Order-Service)*