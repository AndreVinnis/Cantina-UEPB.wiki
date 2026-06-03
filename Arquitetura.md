# 🏗️ Arquitetura do Sistema

Esta página descreve as decisões arquiteturais do sistema de gestão de cantinas universitárias, os serviços que o compõem e como eles se comunicam entre si.

---

## Visão Geral

O sistema é construído sobre uma arquitetura de **microsserviços**, onde cada responsabilidade de negócio é isolada em um serviço autônomo com seu próprio banco de dados. Toda a infraestrutura é containerizada via **Docker**, e os serviços se comunicam principalmente via HTTP REST, com o **RabbitMQ** utilizado pontualmente para notificações assíncronas.

```
Clientes (Aluno / Atendente)
         │
         ▼
   [ API Gateway ]  ◄──────────────►  [ Eureka Server ]
         │                                    ▲
     roteamento                     registro  │  registro
         │                 ┌──────────────────┼──────────────────┐
         ▼                 ▼                                     ▼
  [ Core Service ]  [ Order Service ]     ─────────►     [ Payment Service ]
  MySQL: cantinas    MySQL: pedidos                        MySQL: pagamentos
                           │                                      │
                    RabbitMQ exchange                             │ REST
                      pedido.pronto                               ▼
                           │                                [ AbacatePay ]
                           ▼
                    [ Frontend / WS ]

  Todos os serviços ──► [ Zipkin ]  (traces assíncronos)
```

---

## Serviços

### API Gateway

Ponto de entrada único para todos os clientes. É responsável por rotear as requisições para o microsserviço correto consultando o Eureka Server, e por validar o token JWT nas rotas protegidas antes de encaminhar a requisição.

O cliente anônimo (aluno) acessa rotas públicas diretamente. O atendente precisa enviar o header `Authorization: Bearer <token>` em todas as requisições de gestão.

### Eureka Server

Responsável pelo **service discovery**. Cada microsserviço se registra no Eureka ao iniciar, informando seu nome e endereço. O API Gateway consulta o Eureka para descobrir para qual instância encaminhar cada requisição, sem precisar de endereços fixos configurados em código.

Isso permite que, futuramente, múltiplas instâncias de um mesmo serviço sejam executadas em paralelo sem nenhuma alteração de configuração.

### Core Service

Gerencia as entidades centrais do domínio: cantinas e cardápios. É também o serviço responsável pela **autenticação das cantinas** — emite o JWT após validar as credenciais do atendente.

Responsabilidades:
- CRUD de cantinas e seus dados cadastrais
- CRUD de itens do cardápio (nome, preço, categoria, disponibilidade)
- Autenticação do atendente e emissão de JWT

Banco de dados: `MySQL` — instância dedicada ao Core Service.

### Order Service

Gerencia todo o ciclo de vida dos pedidos. É o serviço com o qual o aluno interage para montar e submeter um pedido, e o atendente consulta para visualizar a fila de produção.

Responsabilidades:
- Receber pedidos de clientes anônimos (nome + itens)
- Gerar e retornar o `sessionToken` para rastreamento pelo aluno
- Manter a fila de produção em ordem cronológica estrita (FIFO)
- Atualizar o status do pedido mediante confirmação do Payment Service
- Publicar o evento `pedido.pronto` no RabbitMQ quando o atendente marcar o pedido como concluído

Banco de dados: `MySQL` — instância dedicada ao Order Service.

### Payment Service

Orquestra todo o fluxo financeiro via integração com o **AbacatePay**. Recebe a solicitação de cobrança do Order Service, gera o QR Code PIX e aguarda a confirmação assíncrona via webhook.

Responsabilidades:
- Receber solicitação de cobrança do Order Service (REST síncrono)
- Comunicar com a API do AbacatePay para gerar a cobrança PIX
- Expor endpoint de webhook para receber a confirmação de pagamento
- Notificar o Order Service após pagamento confirmado, liberando o pedido para produção

Banco de dados: `MySQL` — instância dedicada ao Payment Service.

### RabbitMQ

Utilizado exclusivamente para a notificação de **pedido pronto**. Quando o atendente marca um pedido como concluído no Order Service, este publica uma mensagem no exchange `pedido.pronto`. O frontend consome essa mensagem via WebSocket e exibe a notificação ao aluno sem necessidade de polling.

Essa abordagem mantém o Order Service desacoplado da camada de apresentação — qualquer novo consumidor (ex: SMS, e-mail) pode ser adicionado sem alterar o serviço.

### Zipkin

Responsável pelo **rastreamento distribuído**. Cada serviço envia spans assincronamente ao Zipkin, que os correlaciona pelo `traceId` único gerado no API Gateway no início de cada requisição.

Permite visualizar, em uma interface web, o caminho completo de qualquer requisição entre os serviços, identificar gargalos e diagnosticar falhas.

---

## Comunicação entre Serviços

| De | Para | Protocolo | Observação |
|---|---|---|---|
| Cliente | API Gateway | HTTP REST | JWT obrigatório em rotas do atendente |
| API Gateway | Core / Order / Payment | HTTP REST | Gateway descobre endereços via Eureka |
| Order Service | Payment Service | HTTP REST síncrono | Solicitação de cobrança PIX |
| Payment Service | AbacatePay | HTTP REST | Geração da cobrança |
| AbacatePay | Payment Service | Webhook HTTP | Confirmação assíncrona do pagamento |
| Payment Service | Order Service | HTTP REST | Liberar pedido para produção |
| Order Service | RabbitMQ | AMQP | Evento `pedido.pronto` |
| RabbitMQ | Frontend | WebSocket | Notificação ao aluno |
| Todos os serviços | Zipkin | HTTP assíncrono | Envio de traces |
| Todos os serviços | Eureka | HTTP | Registro e heartbeat |

---

## Autenticação e Sessão

O sistema possui dois perfis de usuário com estratégias de identidade distintas.

**Atendente (cantina):** possui cadastro persistido no banco de dados do Core Service. Realiza login via `POST /auth/login` e recebe um JWT com payload `{ sub, role: "cantina", cantinaId }`. O token é validado localmente por cada serviço que o receber, utilizando um secret compartilhado via variável de ambiente — sem necessidade de chamada ao Core Service a cada requisição.

**Aluno (cliente anônimo):** não possui cadastro. Informa apenas o nome no momento do pedido. O Order Service gera um `sessionToken` (UUID v4) e o retorna junto com o `pedidoId`. O aluno usa esse token para consultar o status do seu pedido via header `X-Session-Token`. O token não é um JWT — é uma chave opaca armazenada junto ao registro do pedido, válida apenas para aquele pedido.

---

## Decisões Arquiteturais

### Por que REST síncrono entre Order e Payment?

O fluxo de criação de pedido é simples e linear. O AbacatePay já provê resiliência assíncrona via webhook — pedidos com pagamento não confirmado em tempo hábil expiram automaticamente. Adicionar uma fila nesse trecho aumentaria a complexidade sem ganho proporcional no escopo atual.

### Por que RabbitMQ apenas para pedido pronto?

A notificação de pedido pronto é o único caso onde o produtor (Order Service) e o consumidor (frontend do aluno) estão em contextos completamente desacoplados, e onde o modelo push é claramente superior ao polling. Nos demais fluxos, as chamadas síncronas são suficientes e mais simples de depurar.

### Por que cada serviço valida seu próprio JWT?

Evita a criação de um quarto microsserviço dedicado à autenticação. O secret JWT é distribuído como variável de ambiente no Docker Compose. A desvantagem (impossibilidade de revogar tokens antes da expiração) é aceitável dado o escopo do projeto — tokens de curta duração mitigam o risco.

---

## Infraestrutura (Docker Compose)

Todos os componentes são orquestrados via `docker-compose.yml` na raiz do repositório. Os serviços que compõem o ecossistema são:

| Serviço | Imagem base | Porta exposta |
|---|---|---|
| `api-gateway` | `openjdk:21` | `8080, 8081...` |
| `eureka-server` | `openjdk:21` | `8761` |
| `core-service` | `openjdk:21` | `8000, 8001...` |
| `order-service` | `openjdk:21` | `8100, 8101...` |
| `payment-service` | `openjdk:21` | `8200, 8201...` |
| `rabbitmq` | `rabbitmq:3-management` | `5672` / `15672` |
| `zipkin` | `openzipkin/zipkin` | `9411` |
| `mysql-core` | `mysql:8` | `3307` |
| `mysql-orders` | `mysql:8` | `3308` |
| `mysql-payments` | `mysql:8` | `3309` |

> A interface de administração do RabbitMQ fica disponível em `http://localhost:15672` e a UI do Zipkin em `http://localhost:9411`.

---

*Esta página é mantida pela equipe de desenvolvimento e deve ser atualizada a cada decisão arquitetural relevante.*
