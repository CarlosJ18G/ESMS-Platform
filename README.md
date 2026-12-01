# Enterprise Support Management System (ESMS)

Plataforma empresarial centralizada para la gestión de soporte técnico, mesas de ayuda, órdenes de servicio y control de inventario de activos tecnológicos.

## Arquitectura del Sistema
- **Frontend:** Angular (TypeScript)
- **Core API:** Java 21 + Spring Boot 3
- **Event & Notification Service:** Node.js (TypeScript)
- **Bases de Datos:** PostgreSQL (Transaccional) & MongoDB (Auditoría y Logs)
- **Mensajería:** RabbitMQ
- **Infraestructura & CI/CD:** Docker, AWS, Azure DevOps

## Estructura del Repositorio
- `/docs`: Diagramas de arquitectura (C4), ERD y Architecture Decision Records (ADR).
- `/infrastructure`: Configuración de contenedores locales (`docker-compose`) y pruebas de carga (JMeter).
- `/backend-core`: API REST principal y lógica de negocio en Spring Boot.
- `/service-notifications`: Microservicio asíncrono en Node.js para eventos y notificaciones.
- `/frontend-web`: Aplicación web SPA en Angular.
EOF