# Notification Service

Notification consumes signup events and sends welcome emails for the ecommerce platform. It is a Java 17 and Spring Boot service in a five-repository microservice system.

## Platform services

| Service | Responsibility | Repository |
| --- | --- | --- |
| Product Catalog | Product/category management, imports, and search | [ProductCatalogService_Aug26](https://github.com/KunalKurve/ProductCatalogService_Aug26) |
| User Auth | Registration, login, roles, and user/token operations | [UserAuthService_Aug26](https://github.com/KunalKurve/UserAuthService_Aug26) |
| **Notification** (this repository) | Kafka-driven welcome email notifications | [NotificationService_Aug26](https://github.com/KunalKurve/NotificationService_Aug26) |
| Payment | Payment initiation and provider integrations | [PaymentService_Aug26](https://github.com/KunalKurve/PaymentService_Aug26) |
| Service Discovery | Eureka registry | [ServiceDiscovery_Aug26](https://github.com/KunalKurve/ServiceDiscovery_Aug26) |

## Application overview

This application is an event consumer rather than a user-facing REST API. `KafkaConsumerWelcomeEmailClient` listens to Kafka topic `signup` as consumer group `emailService`, deserializes each message into an email DTO, and sends the email through JavaMail. The User Auth service produces the signup event. The expected message contains recipient, sender, subject, and body fields.

The current consumer configures Gmail SMTP with STARTTLS in code. The SMTP password is a placeholder, so mail delivery requires valid credentials to be supplied securely and the configuration to be externalized before deployment. `EmailUtil` currently catches and prints email-delivery exceptions.

## Processing flow

1. A user signs up in [User Auth](https://github.com/KunalKurve/UserAuthService_Aug26).
2. User Auth publishes a serialized email message to Kafka topic `signup`.
3. This service consumes the message in the `emailService` group.
4. The consumer builds an SMTP session and passes the email to the mail utility.

The service currently has no application REST endpoints; its main work is performed by the Kafka listener.

## Technology and requirements

- Java 17 and Spring Boot
- Spring Kafka and a reachable Kafka broker
- JavaMail and an SMTP account configured for mail delivery

The application name is in [`src/main/resources/application.properties`](src/main/resources/application.properties). Configure Kafka broker settings and mail credentials for your environment without committing secrets.

## Run and test

Start the Kafka broker and configure mail delivery, then run from the repository root:

```bash
./mvnw spring-boot:run
./mvnw test
```

On Windows, use `mvnw.cmd` in place of `./mvnw`.

## Related services

- [Product Catalog](https://github.com/KunalKurve/ProductCatalogService_Aug26)
- [User Auth](https://github.com/KunalKurve/UserAuthService_Aug26)
- [Payment](https://github.com/KunalKurve/PaymentService_Aug26)
- [Service Discovery](https://github.com/KunalKurve/ServiceDiscovery_Aug26)
