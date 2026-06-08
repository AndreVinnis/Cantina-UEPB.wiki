# 💳 Payment Service

Esta página descreve o design do **Payment Service** — o microsserviço responsável por todo o fluxo financeiro do sistema de gestão de cantinas universitárias, incluindo a integração com o gateway de pagamento **AbacatePay** via PIX.

---

## Responsabilidades

- Receber solicitações de cobrança do Order Service (REST síncrono)
- Criar cobranças PIX junto à API do AbacatePay
- Retornar o QR Code gerado ao Order Service
- Expor o endpoint de webhook para receber confirmações de pagamento do AbacatePay
- Notificar o Order Service após pagamento confirmado, liberando o pedido para produção
- Registrar e rastrear o estado de cada cobrança

---

## Modelo de Domínio

### Entidade `Cobranca`

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | `UUID` | Identificador interno da cobrança |
| `pedidoId` | `UUID` | Referência ao pedido no Order Service |
| `cantinaId` | `UUID` | Referência à cantina associada ao pedido |
| `valor` | `BigDecimal` | Valor total da cobrança em reais |
| `status` | `Enum` | Estado atual da cobrança (ver abaixo) |
| `abacatePayId` | `String` | ID da cobrança retornado pelo AbacatePay |
| `qrCode` | `String` | Payload EMV do QR Code PIX |
| `qrCodeImagem` | `String` | QR Code em Base64 (PNG) |
| `expiresAt` | `Timestamp` | Data/hora de expiração do QR Code |
| `criadoEm` | `Timestamp` | Data/hora de criação da cobrança |
| `atualizadoEm` | `Timestamp` | Data/hora da última atualização |

---

## Estados da Cobrança

```
[Order Service solicita cobrança]
              │
              ▼
           PENDING
  (cobrança criada no AbacatePay,
   QR Code gerado, aguardando PIX)
              │
    ┌─────────┴──────────┐
    │                    │
[Pagamento       [Timeout / expiração
 confirmado]      do QR Code]
    │                    │
    ▼                    ▼
 PAID               EXPIRED
(Order Service    (Order Service é
 notificado)       notificado para
                   cancelar o pedido)
```

### Descrição dos Estados

| Status | Descrição |
|---|---|
| `PENDING` | Cobrança criada com sucesso no AbacatePay. QR Code disponível para o aluno escanear. |
| `PAID` | Pagamento PIX confirmado via webhook do AbacatePay. Order Service já foi notificado. |
| `EXPIRED` | QR Code expirou sem pagamento. Order Service notificado para mover o pedido para `CANCELLED`. |

---

## Fluxo de Pagamento PIX

```
Order Service ──POST /cobrancas──► Payment Service ──POST /charges──► AbacatePay
                                          │                                 │
                                  persiste cobrança                  retorna QR Code
                                   status: PENDING                          │
                                          │ ◄────────────────────────────────
                                 retorna QR Code ao
                                   Order Service
                                          │
                              ┌───────────────────────┐
                              │   Aluno escaneia      │
                              │   QR Code e paga      │
                              └───────────────────────┘
                                          │
                              [AbacatePay confirma]
                                          │
                      AbacatePay ──POST /webhook──► Payment Service
                                          │
                                 valida assinatura
                                 atualiza status: PAID
                                          │
        Payment Service ──PATCH /pedidos/{id}/confirmar-pagamento──► Order Service
```

### Passo a passo

1. O Order Service chama `POST /cobrancas` enviando `pedidoId`, `cantinaId` e `valor`.
2. O Payment Service cria a cobrança na API do AbacatePay e persiste o registro localmente com status `PENDING`.
3. O Payment Service retorna o QR Code (payload EMV + imagem Base64) e o `expiresAt` ao Order Service.
4. O Order Service repassa esses dados ao aluno na resposta do pedido.
5. O aluno realiza o pagamento via PIX no seu aplicativo bancário.
6. O AbacatePay envia uma notificação assíncrona via webhook ao Payment Service.
7. O Payment Service valida a assinatura do webhook, atualiza a cobrança para `PAID` e chama `PATCH /pedidos/{pedidoId}/confirmar-pagamento` no Order Service.
8. O Order Service move o pedido para `CONFIRMED` e o torna visível na fila do atendente.

---

## Endpoints

### Endpoint Interno (chamado pelo Order Service)

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/cobrancas` | Criar nova cobrança PIX para um pedido |
| `GET` | `/cobrancas/{cobrancaId}` | Consultar estado de uma cobrança |

### Endpoint Público (chamado pelo AbacatePay)

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/webhook/abacatepay` | Receber notificação de pagamento confirmado |

---

## Detalhamento dos Endpoints

### `POST /cobrancas`

Chamado internamente pelo Order Service ao criar um pedido com forma de pagamento PIX.

**Request body:**
```json
{
  "pedidoId": "uuid-do-pedido",
  "cantinaId": "uuid-da-cantina",
  "valor": 22.50
}
```

**Response `201 Created`:**
```json
{
  "cobrancaId": "uuid-da-cobranca",
  "status": "PENDING",
  "qrCode": "00020126580014br.gov.bcb.pix...",
  "qrCodeImagem": "data:image/png;base64,...",
  "expiresAt": "2025-10-01T14:35:00Z"
}
```

**Possíveis erros:**

| Código | Descrição |
|---|---|
| `400 Bad Request` | Dados inválidos ou ausentes |
| `502 Bad Gateway` | Falha na comunicação com o AbacatePay |

---

### `GET /cobrancas/{cobrancaId}`

Retorna o estado atual de uma cobrança. Pode ser utilizado para diagnóstico e auditoria.

**Response `200 OK`:**
```json
{
  "cobrancaId": "uuid-da-cobranca",
  "pedidoId": "uuid-do-pedido",
  "valor": 22.50,
  "status": "PAID",
  "abacatePayId": "charge_abc123",
  "expiresAt": "2025-10-01T14:35:00Z",
  "criadoEm": "2025-10-01T14:30:00Z",
  "atualizadoEm": "2025-10-01T14:33:00Z"
}
```

---

### `POST /webhook/abacatepay`

Endpoint público que recebe notificações assíncronas do AbacatePay após a confirmação de pagamento. Deve ser registrado no painel do AbacatePay como URL de callback.

**Headers esperados:**

| Header | Descrição |
|---|---|
| `X-AbacatePay-Signature` | Assinatura HMAC do payload para validação de autenticidade |

**Request body (enviado pelo AbacatePay):**
```json
{
  "event": "charge.paid",
  "data": {
    "id": "charge_abc123",
    "status": "PAID",
    "amount": 2250,
    "paidAt": "2025-10-01T14:33:00Z"
  }
}
```

**Processamento:**

1. Validar a assinatura `X-AbacatePay-Signature` usando o secret configurado via variável de ambiente.
2. Localizar a cobrança pelo `abacatePayId`.
3. Atualizar o status da cobrança para `PAID`.
4. Chamar `PATCH /pedidos/{pedidoId}/confirmar-pagamento` no Order Service via REST.
5. Retornar `200 OK` ao AbacatePay para confirmar o recebimento.

> **Importante:** o AbacatePay pode reenviar o webhook caso não receba resposta `2xx` em tempo hábil. O Payment Service deve ser **idempotente** nesse endpoint — reprocessar um webhook para uma cobrança já `PAID` não deve causar efeitos colaterais.

**Response `200 OK`:**
```json
{
  "received": true
}
```

---

## Integração com o AbacatePay

### Criação de Cobrança

O Payment Service realiza uma chamada `POST` à API do AbacatePay para gerar a cobrança PIX.

**Endpoint AbacatePay:** `POST https://api.abacatepay.com/v1/charges`

**Payload enviado:**
```json
{
  "amount": 2250,
  "description": "Pedido #uuid-do-pedido",
  "expiresIn": 300,
  "customer": {
    "name": "João Silva"
  },
  "metadata": {
    "pedidoId": "uuid-do-pedido",
    "cantinaId": "uuid-da-cantina"
  }
}
```

> O campo `amount` é enviado em **centavos** conforme exigência da API do AbacatePay. O campo `expiresIn` define o tempo de validade do QR Code em segundos (padrão: **300s / 5 minutos**).

**Response do AbacatePay:**
```json
{
  "id": "charge_abc123",
  "status": "PENDING",
  "pixQrCode": "00020126580014br.gov.bcb.pix...",
  "pixQrCodeImage": "data:image/png;base64,...",
  "expiresAt": "2025-10-01T14:35:00Z"
}
```

### Variáveis de Ambiente da Integração

| Variável | Descrição |
|---|---|
| `ABACATEPAY_API_KEY` | Chave de autenticação para a API do AbacatePay |
| `ABACATEPAY_WEBHOOK_SECRET` | Secret para validação da assinatura HMAC dos webhooks |
| `ABACATEPAY_BASE_URL` | URL base da API do AbacatePay (facilita troca por ambiente de sandbox) |
| `PIX_EXPIRATION_SECONDS` | Tempo de validade do QR Code em segundos (padrão: `300`) |

---

## Comunicação com o Order Service

Após a confirmação do pagamento pelo AbacatePay, o Payment Service notifica o Order Service via REST:

```
PATCH /pedidos/{pedidoId}/confirmar-pagamento
```

Esse endpoint é interno — acessado diretamente via Eureka, sem passar pelo API Gateway.

**Possíveis erros e comportamento:**

| Cenário | Comportamento |
|---|---|
| Order Service indisponível | Retentar com backoff exponencial (máx. 3 tentativas) |
| Pedido já `CONFIRMED` | Ignorar — idempotência garantida pelo Order Service |
| Pedido em estado inválido (ex: `CANCELLED`) | Registrar log de alerta; não lançar exceção |

---

## Tratamento de Expiração

Cobranças em status `PENDING` cuja `expiresAt` tenha passado são movidas para `EXPIRED` por um **job agendado** executado a cada minuto.

Para cada cobrança expirada, o Payment Service chama o Order Service para que o pedido seja movido para `CANCELLED`:

```
PATCH /pedidos/{pedidoId}/cancelar
```

Isso garante que pedidos com PIX não pago sejam removidos da fila do atendente de forma automática, sem intervenção manual.

---

## Banco de Dados

O Payment Service possui uma instância **MySQL dedicada** (`mysql-payments`, porta `3309`). Nenhum outro serviço acessa esse banco diretamente.

### Diagrama de Tabelas

```
┌──────────────────────────────────────────────┐
│                  cobrancas                   │
├──────────────────────────────────────────────┤
│ id               UUID (PK)                   │
│ pedido_id        UUID (UNIQUE)               │
│ cantina_id       UUID                        │
│ valor            DECIMAL(10,2)               │
│ status           ENUM(PENDING, PAID, EXPIRED)│
│ abacatepay_id    VARCHAR(100)                │
│ qr_code          TEXT                        │
│ qr_code_imagem   TEXT                        │
│ expires_at       DATETIME                    │
│ criado_em        DATETIME                    │
│ atualizado_em    DATETIME                    │
└──────────────────────────────────────────────┘
```

> O campo `pedido_id` possui constraint `UNIQUE` — cada pedido pode ter no máximo uma cobrança ativa. Em caso de novo QR Code (após expiração), a cobrança anterior deve estar `EXPIRED` antes de criar uma nova.

---

## Regras de Negócio

- O Payment Service **nunca armazena dados bancários** do aluno — a responsabilidade do processamento financeiro é inteiramente do AbacatePay.
- Toda cobrança criada deve ter um `pedidoId` válido. O Payment Service não valida a existência do pedido no Order Service — essa responsabilidade é do Order Service ao chamar o endpoint.
- O webhook deve ser **idempotente**: processar o mesmo evento de pagamento duas vezes não deve gerar chamadas duplicadas ao Order Service.
- A assinatura HMAC do webhook **deve ser validada** antes de qualquer processamento. Requisições com assinatura inválida retornam `401 Unauthorized` imediatamente.
- O `amount` é sempre convertido de `BigDecimal` (reais) para inteiro (centavos) antes de enviar ao AbacatePay, e convertido de volta ao receber.

---

## Infraestrutura

| Componente | Detalhe |
|---|---|
| Linguagem / Framework | Java 21 / Spring Boot |
| Banco de dados | MySQL 8 (`mysql-payments`, porta `3309`) |
| Comunicação síncrona | REST HTTP (via Eureka + API Gateway) |
| Gateway de pagamento | AbacatePay (PIX) |
| Rastreamento | Zipkin (spans enviados assincronamente) |
| Porta exposta | `8200`, `8201`... |

---

*Esta página é mantida pela equipe de desenvolvimento e deve ser atualizada a cada alteração relevante no Payment Service ou na integração com o AbacatePay.*