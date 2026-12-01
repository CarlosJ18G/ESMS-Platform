# ADR 001: Arquitectura Políglota y Persistencia Híbrida

## Estado
Aceptado - Noviembre 2026

## Contexto
El sistema ESMS requiere gestionar operaciones transaccionales estrictas (clientes, activos, tickets, órdenes de servicio) con integridad referencial, y al mismo tiempo procesar notificaciones asíncronas y almacenar registros de auditoría detallados con esquemas variables sin degradar el rendimiento del núcleo operativo.

## Decisión
1. **Separación de servicios:** Implementar el núcleo transaccional en **Java + Spring Boot** y desacoplar el procesamiento de eventos/notificaciones en un servicio independiente en **Node.js**, comunicados de forma asíncrona mediante **RabbitMQ**.
2. **Persistencia híbrida:** Utilizar **PostgreSQL** como base de datos relacional principal y **MongoDB** para el almacenamiento de logs de auditoría y eventos del sistema.

## Consecuencias
- **Positivas:** Escalabilidad independiente, tolerancia a fallos en notificaciones (si el servicio de correos cae, los tickets se siguen creando), y consultas rápidas en PostgreSQL al no sobrecargarlo con escrituras masivas de logs.
- **Negativas:** Mayor complejidad operativa en despliegue y monitoreo, mitigada mediante contenedorización con Docker y pipelines automatizados en Azure DevOps.
EOF