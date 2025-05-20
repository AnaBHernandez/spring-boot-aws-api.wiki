# Descripción general

Este proyecto implementa una API REST completa con Spring Boot para gestionar productos, junto con una interfaz web sencilla para interactuar con la API. La aplicación está desplegada en AWS EC2 y utiliza una base de datos MySQL en RDS para la persistencia de datos.

## Características principales

- API REST con operaciones CRUD para productos
- Interfaz web para visualizar y gestionar productos
- Despliegue en AWS EC2
- Base de datos MySQL en RDS
- Contenedorización con Docker
- CI/CD automatizado mediante GitHub Actions

## Diagrama de arquitectura

+------------------+          +---------------+
|                  |          |               |
|  Usuario         +--------->+  Internet     |
|                  |          |               |
+------------------+          +-------+-------+
                                     |
                                     v
+------------------+          +---------------+
|                  |          |               |
|  GitHub Actions  +--------->+  EC2 Instance |
|  CI/CD Pipeline  |          |  (Docker)     |
|                  |          |               |
+------------------+          +-------+-------+
                                     |
                                     v
                              +---------------+
                              |               |
                              |  RDS MySQL    |
                              |  Database     |
                              |               |
                              +---------------+
## Flujo de trabajo

1. El usuario interactúa con la interfaz web alojada en EC2
2. Las solicitudes se procesan en el backend Spring Boot
3. Los datos se almacenan/recuperan de la base de datos RDS MySQL
4. Los cambios en el código se despliegan automáticamente mediante GitHub Actions