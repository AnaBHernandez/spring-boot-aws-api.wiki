# 🏛️ Diagrama de Arquitectura

## 📊 Arquitectura General

La arquitectura de nuestra aplicación Spring Boot AWS API sigue un diseño moderno de microservicios con despliegue en AWS. A continuación se describe detalladamente cada componente y su interacción:

---

## 🧩 Componentes Principales

<div align="center">
<table>
<tr><td bgcolor="#f8f9fa" style="padding: 15px; border-radius: 5px;">

### 🌐 Cliente (Navegador Web)
- Accede a la aplicación a través de la IP pública de EC2
- Puerto de conexión: 8080
- Protocolo: HTTP

### ☁️ AWS Cloud
- **VPC (10.0.0.0/16)**
  - Entorno aislado para todos los recursos
  - Configurado con DNS habilitado
  - Tenancy: Default

- **Subred Pública (10.0.1.0/24)**
  - Zona de disponibilidad: us-west-1a
  - **Instancia EC2**
    - Tipo: t2.micro
    - AMI: Amazon Linux 2023
    - **Docker**
      - **Contenedor Spring Boot**
        - Puerto expuesto: 8080
        - **Frontend (HTML/CSS/JS)**
          - Alojado como recursos estáticos
        - **API REST**
          - Endpoints CRUD para productos
    - **Grupo de Seguridad**
      - Entrada: SSH (22), HTTP (80), HTTPS (443), TCP (8080)
      - Salida: Todo el tráfico permitido

- **Subred Privada (10.0.2.0/24)**
  - Zona de disponibilidad: us-west-1b
  - Sin acceso directo desde internet
  - **Instancia RDS MySQL**
    - Tipo: db.t2.micro
    - MySQL 8.0
    - Almacenamiento: 20GB gp2
    - **Grupo de Seguridad**
      - Entrada: MySQL (3306) solo desde SG de EC2
      - Salida: Todo el tráfico permitido

- **Internet Gateway**
  - Conecta la VPC con Internet
  - Permite tráfico bidireccional

- **Tablas de Rutas**
  - **Pública**: Dirige tráfico a Internet Gateway
  - **Privada**: Solo rutas internas

### 🔄 GitHub
- **Repositorio**
  - Código fuente completo
  - **GitHub Actions**
    - Pipeline de CI/CD automatizado
    - Se activa con cada push a main
    - Gestiona secretos para credenciales

</td></tr>
</table>
</div>

---

## 📈 Flujo de Datos

<div align="center">
<table>
<tr><td bgcolor="#f0f7ff" style="padding: 15px; border-radius: 5px;">

1. ▶️ El usuario accede a la aplicación a través de Internet
2. ▶️ Las peticiones llegan al Internet Gateway de la VPC
3. ▶️ Se dirigen a la instancia EC2 en la subred pública
4. ▶️ El contenedor Docker ejecuta la aplicación Spring Boot
5. ▶️ La aplicación procesa las peticiones:
   - Sirve archivos estáticos (HTML/CSS/JS) para la interfaz
   - Ejecuta la lógica de negocio para las operaciones CRUD
   - Se comunica con la base de datos RDS en la subred privada
6. ▶️ RDS MySQL almacena/recupera datos según las operaciones solicitadas
7. ▶️ La respuesta sigue el camino inverso hasta el usuario

</td></tr>
</table>
</div>

---

## 🚀 Flujo de CI/CD

<div align="center">
<table>
<tr><td bgcolor="#f0fff0" style="padding: 15px; border-radius: 5px;">

1. ▶️ El desarrollador realiza cambios y los sube a GitHub
2. ▶️ GitHub Actions detecta el push a la rama principal
3. ▶️ Se ejecuta el workflow de CI/CD:
   - Compila el código con Maven
   - Ejecuta pruebas (si existen)
   - Genera el archivo JAR
   - Transfiere el JAR y Dockerfile a EC2
   - Construye y ejecuta el contenedor Docker
4. ▶️ La nueva versión queda desplegada automáticamente

</td></tr>
</table>
</div>

---

## 🔒 Consideraciones de Seguridad

<div align="center">
<table>
<tr><td bgcolor="#fff0f0" style="padding: 15px; border-radius: 5px;">

- La base de datos está aislada en una subred privada sin acceso directo desde Internet
- Los grupos de seguridad limitan el acceso a los servicios siguiendo el principio de mínimo privilegio
- Las credenciales se gestionan mediante variables de entorno y secretos de GitHub
- No se almacenan credenciales en el código fuente
- La comunicación entre EC2 y RDS se limita a los puertos necesarios

</td></tr>
</table>
</div>

---

## 💡 Ventajas de esta Arquitectura

<div align="center">
<table>
<tr><td bgcolor="#fffff0" style="padding: 15px; border-radius: 5px;">

- **Seguridad**: Aislamiento de componentes sensibles en subredes privadas
- **Escalabilidad**: Posibilidad de escalar horizontalmente añadiendo más instancias EC2
- **Mantenibilidad**: Despliegue automatizado y contenerizado
- **Disponibilidad**: Servicios AWS con alta disponibilidad
- **Costo-eficiencia**: Uso de instancias de la capa gratuita para desarrollo/pruebas

</td></tr>
</table>
</div>