<html>
<body>
<h2>🔄 GitHub Actions</h2><h3>📄 Archivo de configuración</h3>
<p>El despliegue automatizado se configura mediante el archivo <code>.github/workflows/deploy.yml</code>:</p>
<pre><code class="language-yaml">name: Deploy to AWS EC2
on:
  push:
    branches: [ main ]
jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v3
      
    - name: Set up JDK 17
      uses: actions/setup-java@v3
      with:
        java-version: '17'
        distribution: 'temurin'
        cache: maven
        
    - name: Build with Maven
      run: mvn -B package --file pom.xml
      
    - name: Deploy to EC2
      uses: appleboy/scp-action@master
      with:
        host: ${{ secrets.EC2_HOST }}
        username: ec2-user
        key: ${{ secrets.SSH_PRIVATE_KEY }}
        source: "target/*.jar,Dockerfile"
        target: "~/app"
        
    - name: Execute remote commands
      uses: appleboy/ssh-action@master
      with:
        host: ${{ secrets.EC2_HOST }}
        username: ec2-user
        key: ${{ secrets.SSH_PRIVATE_KEY }}
        script: |
          cd ~/app
          docker stop spring-app || true
          docker rm spring-app || true
          docker build -t spring-api .
          docker run -d --name spring-app -p 8080:8080 \
            -e DB_HOST=${{ secrets.DB_HOST }} \
            -e DB_PORT=${{ secrets.DB_PORT }} \
            -e DB_NAME=${{ secrets.DB_NAME }} \
            -e DB_USERNAME=${{ secrets.DB_USERNAME }} \
            -e DB_PASSWORD=${{ secrets.DB_PASSWORD }} \
            spring-api
</code></pre>
<h2>🔑 Configuración de secretos</h2>
<h3>🔷 Secretos necesarios en GitHub</h3>
<p>Para que el pipeline funcione correctamente, se configuraron los siguientes secretos en el repositorio:</p>

Secreto | Descripción | Ejemplo
-- | -- | --
EC2_HOST | Dirección IP pública de la instancia EC2 | 12.34.56.78
SSH_PRIVATE_KEY | Contenido completo del archivo .pem | -----BEGIN RSA PRIVATE KEY----- ...
DB_HOST | Endpoint de la instancia RDS | anabelendb.c38cka20apfl.us-west-1.rds.amazonaws.com
DB_PORT | Puerto de MySQL | 3306
DB_NAME | Nombre de la base de datos | anabelen_springbootdb
DB_USERNAME | Usuario de base de datos | admin
DB_PASSWORD | Contraseña de base de datos | [contraseña segura]


<h3>🔷 Configuración de los secretos</h3>
<ol>
<li>En GitHub, ve a tu repositorio</li>
<li>Navega a Settings → Secrets and variables → Actions</li>
<li>Haz clic en New repository secret</li>
<li>Añade cada secreto con su nombre y valor correspondiente</li>
</ol>
<h2>📊 Flujo del pipeline</h2>
<h3>🔷 Descripción detallada del proceso</h3>
<p><strong>Trigger</strong>: Se activa automáticamente cuando hay un push a la rama main</p>
<p><strong>Preparación del entorno</strong>:</p>
<ul>
<li>Checkout del código fuente</li>
<li>Configuración de JDK 17</li>
<li>Configuración de caché de Maven</li>
</ul>
<p><strong>Compilación</strong>:</p>
<ul>
<li>Ejecución de Maven para compilar y empaquetar la aplicación</li>
<li>Generación del archivo JAR en el directorio target/</li>
</ul>
<p><strong>Transferencia de archivos</strong>:</p>
<ul>
<li>Transferencia del JAR y el Dockerfile a la instancia EC2</li>
<li>Destino: directorio ~/app/ del usuario ec2-user</li>
</ul>
<p><strong>Despliegue en EC2</strong>:</p>
<ul>
<li>Detener y eliminar el contenedor anterior si existe</li>
<li>Construir una nueva imagen Docker (spring-api)</li>
<li>Ejecutar un nuevo contenedor con:
<ul>
<li>Mapeo de puertos (8080:8080)</li>
<li>Variables de entorno para la conexión a RDS</li>
<li>Nombre spring-app para fácil referencia</li>
</ul>
</li>
</ul>
<p><strong>Verificación</strong>:</p>
<ul>
<li>El pipeline completado muestra un check verde en GitHub</li>
<li>La aplicación está accesible en http://[EC2_HOST]:8080</li>
</ul>
<h2>📝 Monitorización y logs</h2>
<h3>🔷 Seguimiento de ejecuciones</h3>
<p><strong>Ver ejecuciones del workflow</strong>:</p>
<ul>
<li>Ve a la pestaña Actions en GitHub</li>
<li>Selecciona el workflow Deploy to AWS EC2</li>
<li>Puedes ver todas las ejecuciones históricas</li>
</ul>
<p><strong>Detalles de una ejecución</strong>:</p>
<ul>
<li>Haz clic en una ejecución específica</li>
<li>Verás cada paso con su estado y logs</li>
<li>Puedes identificar fallos y sus causas</li>
</ul>
<h3>🔷 Verificación del despliegue</h3>
<p>Para verificar que el despliegue fue exitoso:</p>
<pre><code class="language-bash"># Conectar a EC2
ssh -i anabelen-key.pem ec2-user@[EC2_HOST]

# Verificar que el contenedor está en ejecución
docker ps

# Ver logs de la aplicación
docker logs spring-app

# Verificar que la aplicación responde
curl http://localhost:8080/api/products
</code></pre>
<h2>🔄 Mejores prácticas CI/CD</h2>
<h3>🔷 Principios aplicados</h3>
<ul>
<li><strong>Automatización</strong>: Despliegue completamente automatizado sin intervención manual</li>
<li><strong>Seguridad</strong>: Gestión de secretos para credenciales sensibles</li>
<li><strong>Fiabilidad</strong>: Manejo de errores en caso de fallos (ejemplo: docker stop || true)</li>
<li><strong>Reproducibilidad</strong>: Mismo proceso para cada despliegue</li>
<li><strong>Idempotencia</strong>: Se puede ejecutar múltiples veces con el mismo resultado</li>
<li><strong>Trazabilidad</strong>: Cada despliegue queda registrado en GitHub Actions</li>
</ul>
<h2>🚧 Posibles mejoras futuras</h2>
<h3>🔷 Áreas de expansión</h3>
<ul>
<li><strong>Entornos múltiples</strong>: Configurar pipelines para desarrollo, QA y producción</li>
<li><strong>Tests automáticos</strong>: Añadir tests unitarios e integración</li>
<li><strong>Análisis de código</strong>: Integrar herramientas como SonarQube</li>
<li><strong>Versionado</strong>: Implementar versionado semántico automático</li>
<li><strong>Rollback</strong>: Mecanismo para volver a versiones anteriores</li>
<li><strong>Notificaciones</strong>: Alertas en caso de éxito o fallo</li>
</ul></body></html><!--EndFragment-->
</body>
</html>