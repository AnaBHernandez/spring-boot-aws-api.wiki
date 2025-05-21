## 🌐 Acceso a la Aplicación

### 🔷 URL de acceso
La aplicación está disponible en:
```
http://[IP-EC2]:8080
```

### 🔷 Navegadores compatibles
- ✅ Google Chrome (recomendado)
- ✅ Mozilla Firefox
- ✅ Microsoft Edge
- ✅ Safari

## 📋 Interfaz Principal

### 🔷 Elementos de la interfaz
La interfaz de usuario se divide en dos secciones principales:

1. **Formulario de productos**:
   - Ubicado en la parte superior
   - Permite crear nuevos productos o editar existentes

2. **Lista de productos**:
   - Ubicada en la parte inferior
   - Muestra todos los productos en una tabla
   - Incluye opciones para editar y eliminar cada producto

## 🛠️ Funcionalidades

### 🔷 Crear un nuevo producto

1. Rellena los campos del formulario:
   - **Nombre**: Nombre del producto (obligatorio)
   - **Descripción**: Descripción detallada (obligatorio)
   - **Precio**: Valor numérico con decimales (obligatorio)
   - **Stock**: Cantidad disponible, número entero (obligatorio)
2. Haz clic en el botón **"Guardar"**
3. El producto se añadirá a la lista y el formulario se limpiará

### 🔷 Ver productos existentes

Los productos se muestran automáticamente en la tabla al cargar la página.
Cada entrada muestra:
- ID único
- Nombre
- Descripción
- Precio (en €)
- Stock disponible
- Botones de acción (Editar, Eliminar)

### 🔷 Editar un producto existente

1. Haz clic en el botón **"Editar"** junto al producto que deseas modificar
2. El formulario se rellenará con los datos actuales del producto
3. Modifica los campos que desees actualizar
4. Haz clic en el botón **"Actualizar"** (el botón "Guardar" cambia a "Actualizar" en modo edición)
5. Los cambios se reflejarán en la tabla
6. Para cancelar la edición, haz clic en **"Cancelar"**

### 🔷 Eliminar un producto

1. Haz clic en el botón **"Eliminar"** junto al producto que deseas eliminar
2. Se mostrará una ventana de confirmación
3. Confirma la eliminación haciendo clic en **"Aceptar"**
4. El producto se eliminará de la tabla

## 🔍 Validación de Datos

### 🔷 Restricciones de entrada

- **Nombre**: No puede estar vacío
- **Descripción**: No puede estar vacía
- **Precio**: 
  - Debe ser un número
  - Debe ser mayor o igual a 0
  - Puede tener hasta 2 decimales
- **Stock**:
  - Debe ser un número entero
  - Debe ser mayor o igual a 0

### 🔷 Mensajes de error

Si se produce algún error durante la operación:
- Se mostrará una alerta indicando el problema
- Los datos del formulario se mantendrán para permitir correcciones

## 🔄 Comportamiento Responsivo

### 🔷 Compatibilidad con dispositivos

La aplicación está diseñada para ser usada en:
- 💻 Ordenadores de escritorio y portátiles
- 📱 Tablets
- 📱 Teléfonos móviles (orientación vertical u horizontal)

### 🔷 Adaptación de la interfaz

- En pantallas pequeñas, la tabla se hace desplazable horizontalmente
- El formulario se ajusta al ancho disponible
- Los botones mantienen un tamaño adecuado para interacción táctil

## ❓ Solución de Problemas Comunes

### 🔷 La página no carga

- Verifica que la URL sea correcta
- Comprueba tu conexión a internet
- Verifica que la instancia EC2 esté en ejecución
- Contacta al administrador del sistema

### 🔷 No se pueden guardar productos

- Verifica que todos los campos estén completos
- Comprueba que los valores numéricos sean válidos
- Asegúrate de hacer clic en "Guardar"
- Verifica si hay mensajes de error en la consola del navegador (F12)

### 🔷 Cambios no reflejados

- Intenta recargar la página (F5)
- Comprueba la conexión a internet
- Verifica que no haya errores en la consola del navegador