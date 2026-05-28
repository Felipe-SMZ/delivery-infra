# 🐳 delivery-infra

> Infraestrutura do sistema de delivery com microsserviços. Docker Compose com Apache Kafka, Zookeeper e MySQL para ambiente de desenvolvimento local.

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

---

## 📌 Sobre

Este repositório centraliza a infraestrutura necessária para rodar todos os microsserviços do sistema de delivery localmente. Com um único comando você sobe o Kafka, Zookeeper e MySQL prontos para uso.

---

## 🏗️ Arquitetura do sistema

```
Cliente (REST)
      │
      ▼
order-service (porta 8080)
      │
      ▼
   Kafka (porta 9092)
      │
      ├──▶ restaurant-service (porta 8081)
      │         │
      │         ▼
      │    tópico: pedido-aceito
      │         │
      │         └──▶ delivery-service (porta 8082)
      │                    │
      │                    ▼
      │               tópico: pedido-saiu-entrega / pedido-entregue
      │
      └──▶ notification-service (porta 8083)
               (consome todos os tópicos)
```

Cada serviço tem seu próprio banco de dados. Não há compartilhamento de tabelas — a comunicação acontece exclusivamente via eventos Kafka.

---

## 🗂️ Tópicos Kafka

| Tópico | Producer | Consumers |
|--------|----------|-----------|
| `pedido-criado` | order-service | restaurant-service, notification-service |
| `pedido-aceito` | restaurant-service | delivery-service, notification-service |
| `pedido-saiu-entrega` | delivery-service | notification-service |
| `pedido-entregue` | delivery-service | notification-service |

---

## 🗄️ Bancos de dados

| Schema | Serviço | Porta |
|--------|---------|-------|
| `order_db` | order-service | 3307 |
| `restaurant_db` | restaurant-service | 3307 |
| `delivery_db` | delivery-service | 3307 |
| `notification_db` | notification-service | 3307 |

> O MySQL é exposto na porta `3307` para não conflitar com instalações locais do MySQL na porta padrão `3306`.

---

## ⚙️ Pré-requisitos

- [Docker Desktop](https://www.docker.com/products/docker-desktop) instalado e rodando

---

## 🚀 Como subir

```bash
# Clone o repositório
git clone https://github.com/Felipe-SMZ/delivery-infra

# Entre na pasta
cd delivery-infra

# Sobe os containers em background
docker-compose up -d
```

Aguarde cerca de 20 segundos para o Kafka inicializar completamente antes de subir os serviços.

---

## 🗃️ Criando os bancos de dados

O schema `order_db` é criado automaticamente pelo Docker Compose. Os demais precisam ser criados manualmente após subir o container:

```bash
docker exec -it delivery-infra-mysql-1 mysql -uroot -proot
```

```sql
CREATE DATABASE restaurant_db;
CREATE DATABASE delivery_db;
CREATE DATABASE notification_db;
```

---

## 🛠️ Comandos úteis

```bash
# Subir os containers
docker-compose up -d

# Acompanhar logs em tempo real
docker-compose logs -f

# Acompanhar logs apenas do Kafka
docker-compose logs -f kafka

# Parar os containers
docker-compose down

# Parar e remover os volumes (apaga os dados do banco)
docker-compose down -v

# Verificar status dos containers
docker ps
```

---

## 🔧 Variáveis de ambiente dos serviços

Ao rodar os microsserviços localmente (fora do Docker), use as seguintes configurações no `application.properties`:

```properties
# Kafka
spring.kafka.bootstrap-servers=localhost:9092

# MySQL
spring.datasource.url=jdbc:mysql://localhost:3307/nome_do_banco
spring.datasource.username=root
spring.datasource.password=root
```

> Ao rodar os serviços dentro do Docker, substitua `localhost` pelo nome do container: `kafka:9092` e `mysql:3307`.

---

## 📦 Microsserviços

| Serviço | Repositório | Porta |
|---------|-------------|-------|
| order-service | [delivery-order-service](https://github.com/Felipe-SMZ/delivery-order-service) | 8080 |
| restaurant-service | [delivery-restaurant-service](https://github.com/Felipe-SMZ/delivery-restaurant-service) | 8081 |
| delivery-service | [delivery-delivery-service](https://github.com/Felipe-SMZ/delivery-delivery-service) | 8082 |
| notification-service | [delivery-notification-service](https://github.com/Felipe-SMZ/delivery-notification-service) | 8083 |

---

## 👨‍💻 Autor

Desenvolvido por **Felipe Shimizu**

- 🌐 Portfólio: [https://www.devfelipeshimizu.me/](https://www.devfelipeshimizu.me/)
- 💼 LinkedIn: [https://www.linkedin.com/in/felipesshimizu/](https://www.linkedin.com/in/felipesshimizu/)
