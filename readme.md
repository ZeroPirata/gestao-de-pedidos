# Gestão de pedidos

Aplicação para criar pedidos e acompanhar o status de cada um em tempo real. O pedido é gravado e entra em uma fila, um worker faz o processamento e a tela se atualiza sozinha a cada mudança.

**Tecnologias:** C# e .NET 9, Entity Framework Core, PostgreSQL 17, RabbitMQ, SignalR, React 19, TypeScript, Tailwind CSS e Docker Compose.

O código fica em dois repositórios, incluídos aqui como submódulos:

- [`backend`](https://github.com/ZeroPirata/tmb_dotnet_backend): API e worker
- [`frontend`](https://github.com/ZeroPirata/tmb_react_frontend): interface web

## Como funciona

```mermaid
flowchart LR
    Tela[React] -->|cria o pedido| API[API .NET]
    API -->|pedido e mensagem pendente| DB[(PostgreSQL)]
    DB -->|a cada 10 s| Worker
    Worker <-->|fila orders| Fila[RabbitMQ]
    Worker -->|novo status| DB
    Worker -->|fila order-status-updates| API
    API -->|SignalR| Tela
```

1. A API grava o pedido como `Pendente` e registra uma mensagem na tabela de outbox.
2. O worker lê a outbox a cada 10 segundos e publica as mensagens pendentes no RabbitMQ.
3. O worker consome a fila e muda o pedido para `Processando` e depois para `Finalizado`, guardando cada troca no histórico.
4. A API recebe as mudanças por outra fila e avisa as telas abertas pelo SignalR.

Se a mesma mensagem chegar de novo depois que o pedido saiu de `Pendente`, o worker a ignora. O processamento em si é simulado com uma espera de 5 segundos.

## Como executar

Você precisa de Git, Docker com Docker Compose e Make.

**1. Baixe o projeto com os submódulos**

```bash
git clone --recurse-submodules https://github.com/ZeroPirata/tmb_desafio_tecnico.git gestao-de-pedidos
cd gestao-de-pedidos
```

**2. Crie o arquivo `.env`** na raiz. Estes valores servem para rodar localmente:

```env
POSTGRES_HOST=postgres
POSTGRES_PORT=5432
POSTGRES_USER=pedidos
POSTGRES_PASSWORD=pedidos
POSTGRES_DB=pedidos

API_PORT=8080
REACT_PORT=3000
HEALTHCHECKS_UI_PORT=8081

RABBITMQ_HOST=rabbitmq
RABBITMQ_USER=guest
RABBITMQ_PASS=guest
```

**3. Gere a migração do banco.** Ela não fica no repositório, e a API a aplica ao iniciar.

```bash
make migration/add NAME=InitialCreate
```

**4. Suba os serviços**

```bash
docker compose up --build
```

| Serviço | Endereço |
|---|---|
| Interface web | http://localhost:3000 |
| API | http://localhost:8080 |
| Painel de saúde | http://localhost:8081/healthchecks-ui |
| RabbitMQ | http://localhost:15672 |
| pgAdmin | http://localhost:5050 |

## API

| Método | Rota | O que faz |
|---|---|---|
| `POST` | `/api/orders` | Cria um pedido com `cliente`, `produto` e `valor` |
| `GET` | `/api/orders?pageNumber=1&pageSize=10` | Lista os pedidos por página, com filtro opcional por `status` |
| `GET` | `/api/orders/{uuid}` | Mostra um pedido e o histórico de status |
| `GET` | `/health` | Informa a saúde da API |

As atualizações em tempo real saem do hub `/hubs/orders`, no evento `OrderStatusUpdated`.
