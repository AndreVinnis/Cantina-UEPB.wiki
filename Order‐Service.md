# 📦 Order Service

Esta página descreve o design do **Order Service** — o microsserviço responsável por todo o ciclo de vida dos pedidos no sistema de gestão de cantinas universitárias.

---

## Responsabilidades

- Receber pedidos de clientes anônimos (nome + itens selecionados)
- Perguntar ao cliente a forma de pagamento desejada: **PIX** ou **caixa**
- Gerar e retornar o `sessionToken` para rastreamento pelo aluno
- Manter a fila de produção em ordem cronológica estrita (FIFO)
- Coordenar com o Payment Service quando o pagamento for via PIX
- Publicar o evento `pedido.pronto` no RabbitMQ quando o atendente concluir o pedido

---

## Modelo de Domínio

### Entidade `Pedido`

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | `UUID` | Identificador único do pedido |
| `sessionToken` | `UUID v4` | Token opaco para rastreamento pelo aluno |
| `cantinaId` | `UUID` | Referência à cantina do pedido |
| `nomeCliente` | `String` | Nome informado pelo aluno no momento do pedido |
| `itens` | `List<ItemPedido>` | Itens solicitados com quantidade e preço unitário |
| `total` | `BigDecimal` | Soma calculada dos itens |
| `formaPagamento` | `Enum` | `PIX` ou `CAIXA` |
| `status` | `Enum` | Estado atual do pedido (ver abaixo) |
| `criadoEm` | `Timestamp` | Data/hora de criação |
| `atualizadoEm` | `Timestamp` | Data/hora da última atualização de status |

### Entidade `ItemPedido`

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | `UUID` | Identificador do item no pedido |
| `pedidoId` | `UUID` | FK para o pedido pai |
| `cardapioItemId` | `UUID` | Referência ao item do cardápio |
| `nome` | `String` | Nome do item (snapshot no momento do pedido) |
| `quantidade` | `Integer` | Quantidade solicitada |
| `precoUnitario` | `BigDecimal` | Preço unitário (snapshot no momento do pedido) |

> Os campos `nome` e `precoUnitario` são armazenados como snapshot para preservar o histórico, mesmo que o cardápio seja alterado posteriormente.

---

## Estados do Pedido

```
                    ┌──────────────────────────────────────────┐
                    │                                          │
             [Pedido criado]                            [Pedido criado]
              forma: CAIXA                               forma: PIX
                    │                                          │
                    ▼                                          ▼
                 PENDING                                AWAITING_PAYMENT
            (aguarda retirada                      (aguarda confirmação do PIX)
           e pagamento no caixa)                               │
                    │                                          │
                    │                                 [Webhook AbacatePay]
                    │                                          │
                    │                                          ▼
                    │                                      CONFIRMED
                    │                                 (pagamento confirmado,
                    │                                  pedido entra na fila)
                    │                                          │
                    └──────────────┬───────────────────────────┘
                                   │
                      [Atendente inicia preparo]
                                   │
                                   ▼
                              IN_PROGRESS
                           (pedido em preparo)
                                   │
                      [Atendente marca como pronto]
                                   │
                                   ▼
                                READY
                    (evento pedido.pronto publicado
                     no RabbitMQ → notificação ao aluno)
                                   │
                    [Aluno retira e paga no caixa]
                        (apenas forma CAIXA)
                                   │
                                   ▼
                              COMPLETED
                          (pedido encerrado)


                A qualquer momento (antes de IN_PROGRESS):
                                   │
                    [Timeout PIX / cancelamento]
                                   │
                                   ▼
                              CANCELLED
```

### Descrição dos Estados

| Status | Descrição |
|---|---|
| `PENDING` | Pedido criado com forma de pagamento **CAIXA**. Entra diretamente na fila de produção; o pagamento ocorre na retirada. |
| `AWAITING_PAYMENT` | Pedido criado com forma de pagamento **PIX**. Aguarda a confirmação do pagamento antes de entrar na fila de produção. |
| `CONFIRMED` | Pagamento PIX confirmado via webhook. O pedido agora está visível na fila do atendente. |
| `IN_PROGRESS` | O atendente iniciou o preparo do pedido. |
| `READY` | Pedido pronto para retirada. Evento `pedido.pronto` publicado no RabbitMQ. |
| `COMPLETED` | Pedido retirado e encerrado. |
| `CANCELLED` | Pedido cancelado (ex: timeout do PIX, cancelamento manual). |

---

## Fluxo de Criação de Pedido

### 1. Cliente monta e submete o pedido

O aluno informa seu nome, os itens desejados e a **forma de pagamento** (`PIX` ou `CAIXA`).

```
POST /pedidos
```

**Request body:**
```json
{
  "cantinaId": "uuid-da-cantina",
  "nomeCliente": "João Silva",
  "formaPagamento": "PIX",
  "itens": [
    { "cardapioItemId": "uuid-item-1", "quantidade": 2 },
    { "cardapioItemId": "uuid-item-2", "quantidade": 1 }
  ]
}
```

### 2. Order Service processa o pedido

O serviço:

1. Valida os itens do cardápio (disponibilidade e preço) consultando o Core Service.
2. Calcula o total do pedido.
3. Persiste o pedido com o status inicial adequado à forma de pagamento:
   - `CAIXA` → status `PENDING`
   - `PIX` → status `AWAITING_PAYMENT`
4. Gera o `sessionToken` (UUID v4).
5. Se `PIX`: chama o Payment Service via REST para criar a cobrança e retorna o QR Code ao cliente.
6. Retorna os dados do pedido ao cliente.

**Response (forma PIX):**
```json
{
  "pedidoId": "uuid-do-pedido",
  "sessionToken": "uuid-session-token",
  "status": "AWAITING_PAYMENT",
  "total": 22.50,
  "pagamento": {
    "qrCode": "00020126...",
    "qrCodeImagem": "data:image/png;base64,...",
    "expiresAt": "2025-10-01T14:35:00Z"
  }
}
```

**Response (forma CAIXA):**
```json
{
  "pedidoId": "uuid-do-pedido",
  "sessionToken": "uuid-session-token",
  "status": "PENDING",
  "total": 22.50
}
```

---

## Endpoints

### Endpoints Públicos (sem autenticação)

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/pedidos` | Criar novo pedido |
| `GET` | `/pedidos/{pedidoId}/status` | Consultar status do pedido (requer `X-Session-Token`) |

### Endpoints do Atendente (requer JWT)

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/pedidos` | Listar fila de produção da cantina (status `PENDING`, `CONFIRMED`, `IN_PROGRESS`) |
| `PATCH` | `/pedidos/{pedidoId}/iniciar` | Marcar pedido como `IN_PROGRESS` |
| `PATCH` | `/pedidos/{pedidoId}/concluir` | Marcar pedido como `READY` |
| `PATCH` | `/pedidos/{pedidoId}/entregar` | Marcar pedido como `COMPLETED` (apenas CAIXA) |
| `PATCH` | `/pedidos/{pedidoId}/cancelar` | Cancelar pedido |

### Endpoint Interno (chamado pelo Payment Service)

| Método | Rota | Descrição |
|---|---|---|
| `PATCH` | `/pedidos/{pedidoId}/confirmar-pagamento` | Atualizar status para `CONFIRMED` após pagamento PIX confirmado |

---

## Consulta de Status pelo Aluno

O aluno utiliza o `sessionToken` recebido na criação do pedido para acompanhar o andamento:

```
GET /pedidos/{pedidoId}/status
Header: X-Session-Token: <sessionToken>
```

**Response:**
```json
{
  "pedidoId": "uuid-do-pedido",
  "status": "IN_PROGRESS",
  "nomeCliente": "João Silva",
  "total": 22.50,
  "formaPagamento": "PIX",
  "criadoEm": "2025-10-01T14:30:00Z",
  "atualizadoEm": "2025-10-01T14:38:00Z"
}
```

O `sessionToken` é validado contra o registro do pedido no banco — não é um JWT. Se o token não corresponder ao `pedidoId`, a requisição retorna `403 Forbidden`.

---

## Fila de Produção (Atendente)

A fila segue ordem **FIFO estrita** por `criadoEm`. O endpoint retorna apenas pedidos nos estados visíveis ao atendente:

- `PENDING` (pagamento no caixa — já pode ser preparado)
- `CONFIRMED` (PIX confirmado — pode ser preparado)
- `IN_PROGRESS` (em preparo)

```
GET /pedidos?cantinaId={cantinaId}
Header: Authorization: Bearer <jwt>
```

**Response:**
```json
[
  {
    "pedidoId": "uuid-1",
    "nomeCliente": "Maria Souza",
    "status": "CONFIRMED",
    "formaPagamento": "PIX",
    "total": 15.00,
    "itens": [
      { "nome": "Misto Quente", "quantidade": 1, "precoUnitario": 8.00 },
      { "nome": "Suco de Laranja", "quantidade": 1, "precoUnitario": 7.00 }
    ],
    "criadoEm": "2025-10-01T14:29:00Z"
  },
  {
    "pedidoId": "uuid-2",
    "nomeCliente": "João Silva",
    "status": "PENDING",
    "formaPagamento": "CAIXA",
    "total": 22.50,
    "itens": [...],
    "criadoEm": "2025-10-01T14:30:00Z"
  }
]
```

---

## Integração com o Payment Service

A integração com o Payment Service ocorre **apenas quando a forma de pagamento é PIX**.

```
Order Service  ──POST /cobrancas──►  Payment Service  ──►  AbacatePay
                                             │
                                   (webhook confirmação)
                                             │
                                             ▼
Order Service  ◄──PATCH /confirmar-pagamento──  Payment Service
```

1. O Order Service chama `POST /cobrancas` no Payment Service enviando `pedidoId` e `total`.
2. O Payment Service gera a cobrança no AbacatePay e retorna o QR Code.
3. O Order Service repassa o QR Code ao cliente e aguarda.
4. Quando o pagamento é confirmado, o AbacatePay dispara o webhook para o Payment Service.
5. O Payment Service chama `PATCH /pedidos/{pedidoId}/confirmar-pagamento` no Order Service.
6. O Order Service atualiza o status para `CONFIRMED` e o pedido passa a aparecer na fila do atendente.

### Timeout do PIX

Pedidos em status `AWAITING_PAYMENT` que não forem confirmados dentro do prazo de expiração do QR Code são movidos para `CANCELLED` automaticamente por um job agendado (scheduler). O prazo padrão é de **5 minutos**, alinhado com a validade configurada na cobrança do AbacatePay.

---

## Publicação do Evento `pedido.pronto`

Quando o atendente marca um pedido como `READY`, o Order Service publica uma mensagem no RabbitMQ:

- **Exchange:** `pedido.pronto`
- **Routing key:** `cantina.{cantinaId}`

**Payload da mensagem:**
```json
{
  "pedidoId": "uuid-do-pedido",
  "sessionToken": "uuid-session-token",
  "nomeCliente": "João Silva",
  "cantinaId": "uuid-da-cantina",
  "timestamp": "2025-10-01T14:45:00Z"
}
```

O frontend consome essa mensagem via WebSocket e exibe a notificação ao aluno correspondente ao `sessionToken`.

---

## Banco de Dados

O Order Service possui uma instância **MySQL dedicada** (`mysql-orders`, porta `3308`). Nenhum outro serviço acessa esse banco diretamente.

### Diagrama de Tabelas

```
┌──────────────────────────────────────┐
│              pedidos                 │
├──────────────────────────────────────┤
│ id             UUID (PK)             │
│ session_token  UUID (UNIQUE)         │
│ cantina_id     UUID                  │
│ nome_cliente   VARCHAR(100)          │
│ total          DECIMAL(10,2)         │
│ forma_pagamento ENUM(PIX, CAIXA)     │
│ status         ENUM(...)             │
│ criado_em      DATETIME              │
│ atualizado_em  DATETIME              │
└──────────────────────────────────────┘
              │ 1:N
              ▼
┌──────────────────────────────────────┐
│           itens_pedido               │
├──────────────────────────────────────┤
│ id               UUID (PK)           │
│ pedido_id        UUID (FK)           │
│ cardapio_item_id UUID                │
│ nome             VARCHAR(100)        │
│ quantidade       INT                 │
│ preco_unitario   DECIMAL(10,2)       │
└──────────────────────────────────────┘
```

---

## Regras de Negócio

- Pedidos com forma `CAIXA` entram na fila de produção imediatamente, sem depender de confirmação de pagamento.
- Pedidos com forma `PIX` **não aparecem na fila do atendente** até o pagamento ser confirmado.
- A fila do atendente é sempre ordenada por `criadoEm` (FIFO), garantindo ordem justa independentemente da forma de pagamento.
- O `sessionToken` é válido apenas para o pedido ao qual está associado. Ele não expira por tempo, mas perde relevância após o pedido ser `COMPLETED` ou `CANCELLED`.
- Itens são armazenados como snapshot no momento do pedido — alterações posteriores no cardápio não afetam pedidos já registrados.
- O campo `cantinaId` embutido no JWT do atendente é utilizado para filtrar a fila, garantindo que um atendente só visualize pedidos de sua própria cantina.

---

## Infraestrutura

| Componente | Detalhe |
|---|---|
| Linguagem / Framework | Java 21 / Spring Boot |
| Banco de dados | MySQL 8 (`mysql-orders`, porta `3308`) |
| Comunicação síncrona | REST HTTP (via Eureka + API Gateway) |
| Comunicação assíncrona | RabbitMQ (publicação de `pedido.pronto`) |
| Rastreamento | Zipkin (spans enviados assincronamente) |
| Porta exposta | `8100`, `8101`... |

---

*Esta página é mantida pela equipe de desenvolvimento e deve ser atualizada a cada alteração relevante no Order Service.*