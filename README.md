# Notification Service

Notification handles welcome-email notifications for the ecommerce platform. It is one of five independently maintained Java/Spring Boot microservices.

## Platform services

| Service | Responsibility | Repository |
| --- | --- | --- |
| Product Catalog | Product and category management, imports, and search | [ProductCatalogService_Aug26](https://github.com/KunalKurve/ProductCatalogService_Aug26) |
| User Auth | User registration, authentication, and session/token handling | [UserAuthService_Aug26](https://github.com/KunalKurve/UserAuthService_Aug26) |
| **Notification** (this repository) | Kafka-driven welcome email notifications | [NotificationService_Aug26](https://github.com/KunalKurve/NotificationService_Aug26) |
| Payment | Payment initiation and payment-provider integrations | [PaymentService_Aug26](https://github.com/KunalKurve/PaymentService_Aug26) |
| Service Discovery | Eureka registry for service registration and discovery | [ServiceDiscovery_Aug26](https://github.com/KunalKurve/ServiceDiscovery_Aug26) |

These are separate repositories; this repository does not provide a top-level launcher or deployment orchestrator.

## This service

The service consumes Kafka messages for welcome-email notifications and uses JavaMail to send email. The project targets Java 17 and uses Spring Boot. The User Auth service includes the corresponding Kafka producer in the platform's welcome-email flow.

## Requirements and configuration

- Java 17
- Kafka broker
- Mail delivery settings and credentials for the configured email provider

Review [`src/main/resources/application.properties`](src/main/resources/application.properties) and the email utility for configuration details. Supply credentials securely; do not commit secrets.

## Run locally

From the repository root:

```bash
./mvnw spring-boot:run
```

On Windows, use `mvnw.cmd spring-boot:run`. Run tests with `./mvnw test`.

## Related services

- [Product Catalog](https://github.com/KunalKurve/ProductCatalogService_Aug26)
- [User Auth](https://github.com/KunalKurve/UserAuthService_Aug26)
- [Payment](https://github.com/KunalKurve/PaymentService_Aug26)
- [Service Discovery](https://github.com/KunalKurve/ServiceDiscovery_Aug26)
