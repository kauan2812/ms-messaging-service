# 📨 Messaging Infrastructure

Infraestrutura de mensageria para o marketplace usando RabbitMQ.

> 🧩 **Parte do projeto Marketplace (microsserviços)**
>
> Este repositório trabalha junto com **[ms-api-gateway](https://github.com/kauan2812/ms-api-gateway)** e **[ms-checkout-service](https://github.com/kauan2812/ms-checkout-service)**:
>
> | Repositório | Papel |
> | --- | --- |
> | [ms-api-gateway](https://github.com/kauan2812/ms-api-gateway) | Porta de entrada HTTP (NestJS): autenticação, proxy, health check, timeout e retry |
> | [ms-checkout-service](https://github.com/kauan2812/ms-checkout-service) | Carrinho e pedidos (NestJS + PostgreSQL), publica eventos de pagamento no RabbitMQ |
> | [ms-messaging-service](https://github.com/kauan2812/ms-messaging-service) | Broker de mensagens (RabbitMQ) para comunicação assíncrona entre os serviços |

## 🚀 Como usar

### Subir RabbitMQ

```bash
docker-compose up -d
```

### Acessar

| Serviço | Endereço |
| --- | --- |
| AMQP (conexão dos serviços) | `amqp://admin:admin@localhost:5672` |
| Painel de administração | http://localhost:15672 (usuário `admin` / senha `admin`) |

> ⚠️ As credenciais padrão são apenas para desenvolvimento. Troque-as em produção.

### Parar

```bash
docker-compose down
```
