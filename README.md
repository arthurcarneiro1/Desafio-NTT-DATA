# Desafio Microserviços - Catálogo e Simulador de Pedidos

## Descrição
Projeto com dois microsserviços:
- **Product Service** (catálogo) — Spring Boot + JPA + H2
- **Order Simulator** — Spring Boot que consulta catálogo via HTTP e simula criação de pedido (sem persistência)
Além disso:
- **Eureka** para Service Discovery
- **API Gateway** (Spring Cloud Gateway) com autenticação simples via header Authorization: Bearer token123

## Ports (configuradas)
- Eureka: `8761`
- API Gateway: `8700`
- Product Service: `8100`
- Order Simulator: `8200`

## Como executar (Maven)
1. Inicie o Eureka:
```bash
cd eureka-server
mvn spring-boot:run
