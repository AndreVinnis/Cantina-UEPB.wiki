# 📌 Home - Sistema de Gestão de Cantinas Universitárias

Bem-vindo à documentação oficial do projeto na Wiki do GitHub. Este espaço centraliza todas as informações sobre o desenvolvimento do sistema de autoatendimento e gestão de pedidos para as cantinas da faculdade.

---

## 📖 Visão Geral do Projeto
O sistema é uma solução distribuída concebida para otimizar o fluxo de pedidos de lanches no ambiente universitário. Através de uma arquitetura baseada em microsserviços e integração com pagamento instantâneo, a plataforma visa transformar a experiência de compra dos alunos e a eficiência operacional das cantinas, mitigando os severos gargalos enfrentados nos horários de pico (intervalos de aulas).

## 💡 O Problema e a Solução

### O Cenário Atual (O Problema)
Nos intervalos das aulas, as cantinas universitárias enfrentam picos extremos de procura. O processo tradicional exige que o aluno enfrente uma fila física para escolher o lanche, realize o pagamento diretamente no caixa e aguarde a preparação. Este fluxo gera:
* **Perda de tempo significativa** para os estudantes, reduzindo o período de descanso e socialização.
* **Stress operacional** elevado para os funcionários das cantinas devido ao volume concentrado de transações e pedidos simultâneos.
* **Erros de comunicação** e inconsistências na ordem de entrega dos lanches.

### A Abordagem Proposta (A Solução)
A plataforma descentraliza o atendimento e digitaliza todo o fluxo financeiro e operacional da seguinte forma:
1. **Autonomia do Aluno:** O estudante acede ao cardápio digital através do seu dispositivo móvel, monta o carrinho de compras e efetua o pagamento imediato via PIX.
2. **Automação de Fluxo:** O pedido só é encaminhado para a linha de produção da cantina após a validação assíncrona do pagamento via gateway.
3. **Eficiência na Cozinha:** Os atendentes operam focados exclusivamente na preparação dos lanches, seguindo uma ordem estrita de chegada cronológica (FIFO), eliminando completamente a etapa de cobrança física no balcão.

---

## 🎯 Requisitos Funcionais (RF)

### Módulo do Cliente (Aluno)
* **RF-001 (Visualizar Cardápio):** O sistema deve exibir o cardápio digital com itens organizados por categorias, preços atualizados e indicação de disponibilidade em tempo real.
* **RF-002 (Gerir Carrinho):** O utilizador deve poder adicionar, alterar a quantidade e remover itens de um carrinho de compras virtual antes de confirmar o pedido.
* **RF-003 (Gerar Pagamento PIX):** Ao finalizar o carrinho, o sistema deve comunicar com o gateway de pagamentos para gerar e apresentar um QR Code dinâmico e o código correspondente para a função "Pix Copia e Cola".
* **RF-004 (Acompanhar Status):** O sistema deve disponibilizar um ecrã onde o aluno consiga monitorizar o estado atual do seu pedido (ex: *Aguardando Pagamento*, *Em Preparo*, *Pronto para Retirada*).

### Módulo de Gestão (Cantina)
* **RF-005 (Fila de Produção):** O sistema deve listar visualmente os pedidos confirmados por ordem cronológica restrita de pagamento (mecanismo FIFO).
* **RF-006 (Identificação do Aluno):** Cada registo de pedido na fila deve apresentar de forma clara o nome e a matrícula do aluno para evitar trocas no momento da entrega.
* **O sistema deve permitir que o atendente altere o status do pedido para "Pronto", notificando o aluno.**

---

## ⚙️ Requisitos Não Funcionais (RNF)

* **RNF-001 (Arquitetura):** O sistema deve ser desenvolvido seguindo o padrão de **Microsserviços**, segmentando as responsabilidades de negócio em serviços autónomos e desacoplados (ex: Catálogo, Pedidos, Pagamentos).
* **RNF-002 (Tecnologia Base):** O ecossistema de microsserviços deve ser implementado na linguagem **Java**, utilizando a plataforma **Spring Boot**.
* **RNF-003 (Segurança):** O controlo de acessos e a proteção dos endpoints serão assegurados através da implementação de tokens **JWT (JSON Web Token)**.
* **RNF-004 (Persistência):** Cada microsserviço que necessite de armazenamento utilizará uma instância dedicada de base de dados relacional **MySQL**, assegurando o isolamento dos dados.
* **RNF-005 (Virtualização):** Todo o ecossistema (serviços e bases de dados) deve ser containerizado utilizando **Docker**, simplificando o ambiente de desenvolvimento e garantindo a paridade com a infraestrutura de produção.
* **RNF-006 (Integração Financeira):** O processamento de pagamentos deve ser integrado via API REST com a plataforma **AbacatePay**, fazendo uso de *Webhooks* para a notificação assíncrona da confirmação dos pagamentos.

---
*Nota: Esta documentação serve como referência viva para a equipa de desenvolvimento (composta por 4 elementos) durante todo o ciclo de vida do projeto de Engenharia de Software.*