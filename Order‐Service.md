# 🍔 Order Service

Esta página descreve o design do **Order Service** — o microsserviço responsável por todo o ciclo de vida dos pedidos no sistema de gestão de cantinas universitárias.

---

## Responsabilidades

- Receber pedidos de clientes anônimos (nome + itens selecionados)
- Perguntar ao cliente a forma de pagamento desejada: **PIX** ou **caixa**
- Gerar e retornar o `sessionToken` para rastreamento pelo aluno
- Manter a fila de produção em ordem cronológica estrita (FIFO)
- Coordenar com o Payment Service quando o pagamento for via PIX
- Publicar o evento `pedido.pronto` no RabbitMQ quando o atendente concluir o pedido
- Decrementar o estoque de itens com controle quantitativo a cada pedido confirmado
- Incrementar o estoque em caso de cancelamento de pedidos

---

## Modelo de Domínio

### Entidade `Pedido`

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | `UUID` | Identificador único do pedido |
| `sessionToken` | `UUID v4` | Token opaco para rastreamento pelo aluno |
| `cantinaId` | `UUID` | Referência à cantina do pedido |
| `nomeCantina` | `String` | Referência o nome da cantina |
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

## Controle de Estoque

O sistema suporta dois modos de disponibilidade para itens do cardápio, configurados no Core Service:

### Modos de Disponibilidade

| Modo | Descrição |
|---|---|
| `DISPONIBILIDADE_SIMPLES` | O item é marcado manualmente como **disponível** ou **indisponível** pelo atendente, sem controle de quantidade. Comportamento idêntico ao sistema anterior. |
| `CONTROLE_ESTOQUE` | O item possui uma quantidade em estoque. O sistema decrementa automaticamente a cada pedido e incrementa em cancelamentos. Ao chegar a `0`, o item é marcado como **indisponível** automaticamente. |

### Regras de Negócio do Estoque

- A quantidade em estoque é **definida no início do dia** por um funcionário via endpoint autenticado.
- O decremento ocorre no momento da **criação do pedido** (para `CAIXA`) ou da **confirmação do pagamento** (para `PIX`), garantindo que o estoque reflita apenas pedidos efetivamente confirmados.
- Em caso de cancelamento, a quantidade é **restaurada** para itens com `CONTROLE_ESTOQUE`.
- Quando o estoque de um item chega a `0`, ele passa automaticamente para `disponivel = false`. Ao ser reabastecido (quantidade > 0), ele volta para `disponivel = true` automaticamente.
- Não é possível realizar um pedido com um item cujo estoque seja `0` ou que esteja `disponivel = false`.
- O estoque é **por cantina** — cada cantina gerencia seu próprio estoque independentemente.

### Fluxo de Decremento / Incremento

```
                       [Pedido criado - forma CAIXA]
                                     │
                                     ▼
                       Decrementa estoque imediatamente
                         (itens com CONTROLE_ESTOQUE)
                                     │
                               [Cancelamento]
                                     │
                                     ▼
                              Restaura estoque



                         [Pedido criado - forma PIX]
                                      │
                                      ▼
                   Estoque reservado (sem decremento ainda)
                                      │              
                   ┌──────────────────┴──────────────────┐
          [Pagamento confirmado]               [Timeout / Cancelamento]
                   │                                     │
                   ▼                                     ▼
          Decrementa estoque            Nenhuma ação no estoque (não foi decrementado)
```

> **Nota sobre PIX:** para simplificar a consistência, o estoque de itens com `CONTROLE_ESTOQUE` só é decrementado após a confirmação do pagamento PIX. Pedidos em `AWAITING_PAYMENT` não bloqueiam estoque.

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
                   (estoque restaurado se CAIXA confirmado)
```

### Descrição dos Estados

| Status | Descrição |
|---|---|
| `PENDING` | Pedido criado com forma de pagamento **CAIXA**. Entra diretamente na fila de produção; o pagamento ocorre na retirada. Estoque decrementado neste momento. |
| `AWAITING_PAYMENT` | Pedido criado com forma de pagamento **PIX**. Aguarda a confirmação do pagamento antes de entrar na fila de produção. Estoque ainda não decrementado. |
| `CONFIRMED` | Pagamento PIX confirmado via webhook. O pedido agora está visível na fila do atendente. Estoque decrementado neste momento. |
| `IN_PROGRESS` | O atendente iniciou o preparo do pedido. |
| `READY` | Pedido pronto para retirada. Evento `pedido.pronto` publicado no RabbitMQ. |
| `COMPLETED` | Pedido retirado e encerrado. |
| `CANCELLED` | Pedido cancelado (ex: timeout do PIX, cancelamento manual). Estoque restaurado se havia sido decrementado. |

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
2. **Para itens com `CONTROLE_ESTOQUE`:** verifica se a quantidade solicitada está disponível em estoque. Retorna `409 Conflict` se o estoque for insuficiente.
3. Calcula o total do pedido.
4. Persiste o pedido com o status inicial adequado à forma de pagamento:
   - `CAIXA` → status `PENDING` + **decrementa estoque imediatamente**
   - `PIX` → status `AWAITING_PAYMENT` (estoque decrementado apenas após confirmação)
5. Gera o `sessionToken` (UUID v4).
6. Se `PIX`: chama o Payment Service via REST para criar a cobrança e retorna o QR Code ao cliente.
7. Retorna os dados do pedido ao cliente.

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

**Response (estoque insuficiente):**
```json
{
  "status": 409,
  "erro": "Estoque insuficiente",
  "detalhes": [
    { "cardapioItemId": "uuid-item-1", "estoqueDisponivel": 1, "quantidadeSolicitada": 2 }
  ]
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

### Endpoints de Estoque (requer JWT — funcionário da cantina)

| Método | Rota | Descrição |
|---|---|---|
| `PUT` | `/estoque/{cantinaId}` | Definir ou atualizar as quantidades em estoque no início do dia |
| `GET` | `/estoque/{cantinaId}` | Consultar o estoque atual da cantina |

#### `PUT /estoque/{cantinaId}` — Abastecimento do dia

Permite que um funcionário defina as quantidades iniciais (ou reabastecimento) dos itens com `CONTROLE_ESTOQUE`.

**Request body:**
```json
{
  "itens": [
    { "cardapioItemId": "uuid-item-1", "quantidade": 20 },
    { "cardapioItemId": "uuid-item-2", "quantidade": 15 }
  ]
}
```

**Response:**
```json
{
  "cantinaId": "uuid-da-cantina",
  "atualizadoEm": "2025-10-01T08:00:00Z",
  "itens": [
    { "cardapioItemId": "uuid-item-1", "nome": "Pastel de Carne", "estoqueAtual": 20, "disponivel": true },
    { "cardapioItemId": "uuid-item-2", "nome": "Suco de Laranja", "estoqueAtual": 15, "disponivel": true }
  ]
}
```

> Itens com modo `DISPONIBILIDADE_SIMPLES` são ignorados neste endpoint — sua disponibilidade é gerenciada diretamente no Core Service.

#### `GET /estoque/{cantinaId}` — Consulta de estoque

**Response:**
```json
{
  "cantinaId": "uuid-da-cantina",
  "itens": [
    { "cardapioItemId": "uuid-item-1", "nome": "Pastel de Carne", "estoqueAtual": 17, "disponivel": true },
    { "cardapioItemId": "uuid-item-2", "nome": "Suco de Laranja", "estoqueAtual": 0, "disponivel": false }
  ]
}
```

### Endpoint Interno (chamado pelo Payment Service)

| Método | Rota | Descrição |
|---|---|---|
| `PATCH` | `/pedidos/{pedidoId}/confirmar-pagamento` | Atualizar status para `CONFIRMED` após pagamento PIX confirmado e decrementar estoque |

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
6. O Order Service atualiza o status para `CONFIRMED`, **decrementa o estoque** dos itens com `CONTROLE_ESTOQUE` e o pedido passa a aparecer na fila do atendente.

### Timeout do PIX

Pedidos em status `AWAITING_PAYMENT` que não forem confirmados dentro do prazo de expiração do QR Code são movidos para `CANCELLED` automaticamente por um job agendado (scheduler). O prazo padrão é de **5 minutos**, alinhado com a validade configurada na cobrança do AbacatePay. Como o estoque não foi decrementado para pedidos PIX não confirmados, **nenhuma restauração de estoque é necessária** neste caso.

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

┌──────────────────────────────────────────┐
│              estoque_itens               │
├──────────────────────────────────────────┤
│ id               UUID (PK)               │
│ cantina_id       UUID                    │
│ cardapio_item_id UUID                    │
│ quantidade       INT                     │  ← quantidade atual em estoque
│ atualizado_em    DATETIME                │
│                                          │
│ UNIQUE (cantina_id, cardapio_item_id)    │
└──────────────────────────────────────────┘
```

> A tabela `estoque_itens` armazena apenas os itens com modo `CONTROLE_ESTOQUE`. Itens com `DISPONIBILIDADE_SIMPLES` não possuem registro nessa tabela. A coluna `disponivel` não é armazenada aqui — ela é derivada do Core Service e atualizada automaticamente pelo Order Service quando `quantidade` chega a `0`.

---

## Regras de Negócio

- Pedidos com forma `CAIXA` entram na fila de produção imediatamente, sem depender de confirmação de pagamento.
- Pedidos com forma `PIX` **não aparecem na fila do atendente** até o pagamento ser confirmado.
- A fila do atendente é sempre ordenada por `criadoEm` (FIFO), garantindo ordem justa independentemente da forma de pagamento.
- O `sessionToken` é válido apenas para o pedido ao qual está associado. Ele não expira por tempo, mas perde relevância após o pedido ser `COMPLETED` ou `CANCELLED`.
- Itens são armazenados como snapshot no momento do pedido — alterações posteriores no cardápio não afetam pedidos já registrados.
- O campo `cantinaId` embutido no JWT do atendente é utilizado para filtrar a fila, garantindo que um atendente só visualize pedidos de sua própria cantina.
- **Itens com `CONTROLE_ESTOQUE`:** o estoque é decrementado na criação do pedido (CAIXA) ou na confirmação do pagamento (PIX). Pedidos não podem ser criados se o estoque for insuficiente.
- **Itens com `DISPONIBILIDADE_SIMPLES`:** seguem o comportamento anterior — disponibilidade gerenciada manualmente, sem controle de quantidade.
- O estoque zerado (`quantidade = 0`) aciona automaticamente a marcação do item como indisponível no Core Service.
- O reabastecimento via `PUT /estoque/{cantinaId}` com quantidade > 0 reativa automaticamente a disponibilidade do item.
- O decremento e incremento de estoque devem ser realizados de forma **atômica** (dentro da mesma transação do banco) junto à criação/cancelamento do pedido, para evitar inconsistências em cenários de concorrência.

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