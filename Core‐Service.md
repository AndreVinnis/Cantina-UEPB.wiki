# ⚙️ Core Service

Documentação técnica do Core Service — responsável pelo gerenciamento de cantinas, cardápios e autenticação dos atendentes.

---

## Visão Geral

O Core Service é o serviço central de domínio do sistema. Ele mantém o cadastro das cantinas e de seus respectivos cardápios, e é o único serviço que emite tokens JWT — usados pelos atendentes para acessar rotas protegidas em todos os demais serviços.

Cada cantina possui seu próprio conjunto de itens de cardápio. Não existe catálogo global compartilhado entre cantinas.

**Tecnologias:** Java 21 · Spring Boot · Spring Security · Spring Data JPA · MySQL · JWT (jjwt)

---

## Responsabilidades

- Cadastro e gerenciamento de cantinas
- Cadastro e gerenciamento de itens do cardápio por cantina
- Autenticação do atendente e emissão de JWT
- Exposição pública do cardápio para clientes anônimos (alunos)

O Core Service **não** processa pedidos, pagamentos ou notificações. Essas responsabilidades pertencem ao Order Service e ao Payment Service respectivamente.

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
    │   ├── ItemCardapioController.java
    │   ├── ItemCardapioService.java
    │   ├── ItemCardapioRepository.java
    │   └── dto/
    │       ├── ItemCardapioRequestDTO.java
    │       └── ItemCardapioResponseDTO.java
    ├── atendente/
    │   ├── Atendente.java                # Entidade JPA
    │   ├── AtendenteRepository.java
    │   └── dto/
    │       └── AtendenteResponseDTO.java
    ├── config/
    │   ├── SecurityConfig.java           # Configuração Spring Security
    │   └── JwtConfig.java                # Configuração e validação JWT
    └── exception/
        ├── GlobalExceptionHandler.java
        └── ResourceNotFoundException.java
```

---

## Entidades e Modelo de Dados

### Cantina

Representa uma cantina cadastrada no sistema.

```java
@Entity
public class Cantina {
    @Id @GeneratedValue(strategy = GenerationType.UUID)
    private String id;

    @Column(nullable = false)
    private String nome;

    @Column(nullable = false)
    private String localizacao;

    private boolean ativa;

    @OneToMany(mappedBy = "cantina", cascade = CascadeType.ALL)
    private List<ItemCardapio> itens;

    @OneToMany(mappedBy = "cantina", cascade = CascadeType.ALL)
    private List<Atendente> atendentes;
}
```

### ItemCardapio

Representa um item do cardápio vinculado a uma cantina específica.

```java
@Entity
public class ItemCardapio {
    @Id @GeneratedValue(strategy = GenerationType.UUID)
    private String id;

    @Column(nullable = false)
    private String nome;

    private String descricao;

    @Column(nullable = false)
    private BigDecimal preco;

    @Enumerated(EnumType.STRING)
    private CategoriaItem categoria;      // ex: LANCHE, BEBIDA, SOBREMESA

    private boolean disponivel;

    @ManyToOne
    @JoinColumn(name = "cantina_id", nullable = false)
    private Cantina cantina;
}
```

### Atendente

Representa um usuário autenticável vinculado a uma cantina.

```java
@Entity
public class Atendente {
    @Id @GeneratedValue(strategy = GenerationType.UUID)
    private String id;

    @Column(nullable = false, unique = true)
    private String email;

    @Column(nullable = false)
    private String senhaHash;             // BCrypt

    @Column(nullable = false)
    private String nome;

    @ManyToOne
    @JoinColumn(name = "cantina_id", nullable = false)
    private Cantina cantina;
}
```

### Diagrama de relacionamento

```
Cantina 1 ──────< ItemCardapio
Cantina 1 ──────< Atendente
```

---

## Classes Principais

### AuthService

Responsável por validar credenciais e emitir o JWT.

```java
@Service
public class AuthService {

    public LoginResponseDTO login(LoginRequestDTO dto) {
        // 1. Busca o atendente pelo e-mail
        // 2. Valida a senha com BCrypt
        // 3. Monta o payload: { sub: atendente.id, cantinaId, role: "ATENDENTE" }
        // 4. Assina e retorna o JWT
    }
}
```

O payload do JWT gerado segue o formato:

```json
{
  "sub": "uuid-do-atendente",
  "cantinaId": "uuid-da-cantina",
  "role": "ATENDENTE",
  "iat": 1700000000,
  "exp": 1700086400
}
```

### JwtConfig

Centraliza a geração e validação de tokens. O `JWT_SECRET` é lido de variável de ambiente — nunca hardcoded.

```java
@Component
public class JwtConfig {

    @Value("${jwt.secret}")
    private String secret;

    @Value("${jwt.expiration-ms}")
    private long expirationMs;

    public String gerarToken(Atendente atendente) { ... }

    public Claims validarToken(String token) { ... }

    public boolean isTokenValido(String token) { ... }
}
```

### SecurityConfig

Define quais rotas são públicas e quais exigem JWT válido.

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    // Rotas públicas (sem JWT):
    //   GET  /cantinas
    //   GET  /cantinas/{id}/cardapio
    //   POST /auth/login
    //
    // Rotas protegidas (JWT obrigatório):
    //   POST/PUT/DELETE /cantinas/**
    //   POST/PUT/DELETE /cantinas/{id}/cardapio/**
}
```

---

## Endpoints da API

### Autenticação

#### `POST /auth/login`
Autentica um atendente e retorna o JWT.

**Público** — não requer token.

**Request body:**
```json
{
  "email": "atendente@cantina.com",
  "senha": "senha123"
}
```

**Response `200 OK`:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "atendente": {
    "id": "uuid",
    "nome": "João Silva",
    "cantinaId": "uuid-da-cantina",
    "cantinaNome": "Cantina Central"
  }
}
```

**Response `401 Unauthorized`:** credenciais inválidas.

---

### Cantinas

#### `GET /cantinas`
Lista todas as cantinas ativas.

**Público.**

**Response `200 OK`:**
```json
[
  {
    "id": "uuid",
    "nome": "Cantina Central",
    "localizacao": "Bloco A — Térreo"
  }
]
```

#### `GET /cantinas/{id}`
Retorna os dados de uma cantina específica.

**Público.**

#### `POST /cantinas`
Cadastra uma nova cantina.

**Protegido.** *(uso administrativo)*

**Request body:**
```json
{
  "nome": "Cantina Central",
  "localizacao": "Bloco A — Térreo"
}
```

#### `PUT /cantinas/{id}`
Atualiza os dados de uma cantina.

**Protegido.**

#### `DELETE /cantinas/{id}`
Desativa uma cantina (soft delete — altera o campo `ativa` para `false`).

**Protegido.**

---

### Cardápio

#### `GET /cantinas/{cantinaId}/cardapio`
Retorna todos os itens disponíveis do cardápio de uma cantina.

**Público.**

**Response `200 OK`:**
```json
[
  {
    "id": "uuid",
    "nome": "Coxinha",
    "descricao": "Coxinha de frango com catupiry",
    "preco": 6.50,
    "categoria": "LANCHE",
    "disponivel": true
  }
]
```

#### `POST /cantinas/{cantinaId}/cardapio`
Adiciona um novo item ao cardápio da cantina.

**Protegido.** O `cantinaId` do token JWT deve corresponder ao `cantinaId` da rota — um atendente só pode gerenciar o cardápio da própria cantina.

**Request body:**
```json
{
  "nome": "Coxinha",
  "descricao": "Coxinha de frango com catupiry",
  "preco": 6.50,
  "categoria": "LANCHE",
  "disponivel": true
}
```

#### `PUT /cantinas/{cantinaId}/cardapio/{itemId}`
Atualiza um item do cardápio. Mesmo controle de autorização por `cantinaId`.

**Protegido.**

#### `PATCH /cantinas/{cantinaId}/cardapio/{itemId}/disponibilidade`
Alterna a disponibilidade de um item (disponível / indisponível) sem editar os demais campos.

**Protegido.**

**Request body:**
```json
{
  "disponivel": false
}
```

#### `DELETE /cantinas/{cantinaId}/cardapio/{itemId}`
Remove um item do cardápio.

**Protegido.**

---

## Integrações com Outros Serviços

### API Gateway

O Core Service se registra no Eureka sob o nome `core-service`. O API Gateway roteia para ele as requisições cujos paths começam com `/cantinas` e `/auth`.

O Core Service é o **emissor** do JWT. O API Gateway e os demais serviços apenas validam o token usando o mesmo secret — nunca chamam o Core Service para verificar autenticação.

### Order Service

O Order Service consome o endpoint público `GET /cantinas/{cantinaId}/cardapio` para exibir ao aluno os itens disponíveis no momento do pedido e validar se os itens solicitados existem e estão disponíveis.

### Zipkin

O Core Service envia spans ao Zipkin via Micrometer Tracing. Cada requisição recebe um `traceId` propagado nos headers HTTP, permitindo rastrear o caminho completo de uma operação entre serviços.

Dependências necessárias no `pom.xml`:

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

Configuração no `application.properties`:

```properties
management.tracing.sampling.probability=1.0
management.zipkin.tracing.endpoint=http://zipkin:9411/api/v2/spans
```

---

## Variáveis de Ambiente

| Variável | Descrição | Exemplo |
|---|---|---|
| `DB_URL` | URL de conexão com o MySQL | `jdbc:mysql://mysql-core:3306/core_db` |
| `DB_USERNAME` | Usuário do banco | `root` |
| `DB_PASSWORD` | Senha do banco | `senha` |
| `JWT_SECRET` | Secret para assinar e validar tokens | string longa e aleatória |
| `JWT_EXPIRATION_MS` | Tempo de expiração do token em ms | `86400000` (24h) |
| `EUREKA_URL` | Endereço do Eureka Server | `http://eureka-server:8761/eureka` |

---

*Próximo: [Order Service](Order-Service)*
