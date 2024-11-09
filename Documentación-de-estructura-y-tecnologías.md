### Descripción General 

Este proyecto es una aplicación backend desarrollada en Java con Spring Boot, orientada a brindar servicios de reserva y administración de hospedajes. Utiliza una arquitectura robusta con PostgreSQL para la gestión de datos, desplegada en los servidores de Aiven para asegurar alta disponibilidad y rendimiento. El backend está desplegado en Render, lo que facilita la escalabilidad y permite integraciones con servicios externos. Además, se conecta con una API de localidades y provincias de Argentina para la obtención de datos geográficos y se integra con Firebase Storage para el manejo eficiente de imágenes.

--- 

### Tecnologías Usadas
Java y Spring Boot: Framework principal para el desarrollo del backend, permitiendo una arquitectura escalable y modular.
PostgreSQL: Base de datos relacional, utilizada para almacenar información de usuarios, hospedajes, reservas e imágenes.
Aiven: Plataforma para el alojamiento de PostgreSQL, garantizando alta disponibilidad y rendimiento en la gestión de datos.
Render: Servicio de despliegue en la nube utilizado para alojar el backend, facilitando escalabilidad y administración continua.
JJWT: Biblioteca para la generación y validación de tokens JWT, mejorando la seguridad en la autenticación de usuarios.
Spring Security y BCrypt: Para la autenticación y el cifrado seguro de contraseñas.
Spring Boot Mail: Servicio de envío de correos electrónicos, utilizado para notificaciones de reservas y confirmaciones de cuenta.

---

### Estructura del Proyecto

#### Controller
El paquete `controller` contiene los controladores de la aplicación. Estos son los puntos de entrada de las solicitudes HTTP y se encargan de gestionar las peticiones, validarlas, y dirigirlas a los servicios correspondientes para procesar la lógica de negocio. Cada controlador suele estar asociado a una entidad específica (como `UsuarioController` o `ReservaController`) para manejar sus operaciones CRUD.

#### DTO (Data Transfer Object)
El paquete `DTO` agrupa los objetos de transferencia de datos. Los DTO se utilizan para definir los datos que se enviarán y recibirán entre el cliente y el servidor, proporcionando una capa de abstracción que protege las entidades del backend y evita que se expongan directamente. Esto permite una mayor seguridad y flexibilidad en el diseño de las APIs.

Dado que estás usando JDBC, puedes mantener el paquete `entity` como una representación de las tablas en la base de datos, pero sin utilizar las anotaciones de JPA (`@Entity`, `@Id`, etc.). En su lugar, estas clases simplemente actuarán como **modelos de datos** que reflejan la estructura de las tablas, y tú te encargarás de escribir consultas SQL personalizadas en las clases de repositorio para interactuar con la base de datos.

Aquí tienes una sugerencia sobre cómo estructurar tu proyecto en función del encarpetado y el uso de JDBC:

### Entity
El paquete `entity` incluye las clases que representan las tablas de la base de datos, pero en este caso, no necesitas las anotaciones de JPA. En su lugar, estas clases se pueden usar como **POJOs (Plain Old Java Objects)** con atributos que reflejan las columnas de cada tabla. Por ejemplo:
   - `User` (representa la tabla de usuarios con atributos como `id`, `username`, `email`, etc.)
   - `Reserva` (para las reservas de alojamiento)
   - `Hospedaje` (para detalles de los hospedajes)

### Repository
En lugar de interfaces de repositorio que extienden `CrudRepository` o `JpaRepository`, el paquete `repository` incluirá clases que **gestionan las operaciones SQL directamente** mediante JDBC. Por ejemplo:
   - `UserRepository`: Incluye métodos como `findById`, `save`, `delete`, etc., con consultas SQL escritas manualmente.
   - `HospedajeRepository`: Para las operaciones relacionadas con hospedajes, como buscar por ubicación, capacidad, etc.
   
### Service
El paquete `service` mantiene la **lógica de negocio** y llama a los métodos de los repositorios para realizar operaciones en la base de datos. Aquí, podrías tener servicios como `UserService`, `ReservaService`, etc., que contengan la lógica específica para el flujo de negocio, como verificar la disponibilidad de un hospedaje o gestionar reservas.

### DTO
El paquete `DTO` se utiliza para las clases que envuelven datos específicos que se envían o reciben a través de las API. Como ejemplo:
   - `UserDTO` para transferir datos del usuario sin exponer toda la entidad.
   - `ReservaDTO` para representar los datos de las reservas de manera simplificada.

### Otros Paquetes

- **JWT**: Si manejas autenticación, este paquete gestionará la lógica de generación y verificación de tokens.
- **Utils**: Incluye utilidades genéricas, como métodos para formatear fechas, validar correos, etc.

Esta estructura permite separar de manera clara la lógica de negocio, las consultas SQL personalizadas y las representaciones de datos en el backend.

---

### 1. **Diferenciación de Rutas Públicas y Privadas**
   - **Rutas Públicas**: Estas rutas no requieren autenticación con JWT, y están orientadas a funciones básicas accesibles a cualquier usuario. En este caso, podrías incluir:
     - `POST /login`: Permite a los usuarios autenticarse con su nombre de usuario y contraseña, generando un token JWT si la autenticación es exitosa.
     - `POST /register`: Permite a nuevos usuarios crear una cuenta sin necesidad de autenticarse.
   
   - **Rutas Privadas**: Son aquellas que requieren un token JWT válido en el encabezado de la solicitud (`Authorization: Bearer <token>`) para acceder a la información o realizar acciones. Ejemplos de rutas privadas podrían ser:
     - `GET /user/profile`: Devuelve los datos del perfil del usuario autenticado.
     - `GET /hospedajes`: Permite consultar hospedajes disponibles o reservados solo si el usuario tiene una sesión activa.
     - `POST /reserva`: Permite a un usuario hacer una reserva.

   > En el frontend, `AuthGuard` asegurará que estas rutas estén protegidas, mientras que en el backend el middleware de autenticación verificará el token JWT en cada solicitud privada.

### 2. **Verificación de Contraseña en el Login**
   Implementar la verificación de contraseña en el backend es crucial para la seguridad del sistema. Aquí tienes algunas recomendaciones para implementar y describir este proceso:

   - **Encriptación de Contraseñas**: Cuando el usuario se registra, la contraseña debe ser encriptada (usando una biblioteca como `BCrypt`) antes de almacenarla en la base de datos. Al iniciar sesión, la contraseña enviada en el formulario se compara con la versión encriptada almacenada.
   - **Flujo de Login**:
       1.El frontend envía las credenciales (nombre de usuario y contraseña) al endpoint `/login`.
       2. En el backend, se obtiene la contraseña encriptada de la base de datos y se compara con la contraseña proporcionada usando `BCrypt`.
       3. Si la autenticación es exitosa, el backend genera un token JWT que se envía de vuelta al frontend.
       4. El frontend almacena el token (normalmente en `localStorage` o `sessionStorage`) y lo usa para autorizar solicitudes posteriores.

   Este flujo de autenticación asegura que los datos de los usuarios estén protegidos, y que las rutas privadas solo sean accesibles para usuarios autenticados.

### Estructura y Seguridad de Rutas en el Backend
   - **Endpoints Públicos**: Incluyen el registro y login, y no necesitan el middleware de verificación de JWT.
   - **Middleware de Autenticación**: En los endpoints privados, antes de llegar a la lógica de negocio, el middleware verifica la validez del token JWT. Si el token es válido, permite el acceso; de lo contrario, devuelve un error de autenticación.

---
### Configuración de `application.properties`

#### 1. **Configuración de la Base de Datos**
   Indica cómo configurar la conexión a la base de datos en el archivo `application.properties`.
   ```properties
   # Configuración de PostgreSQL
   spring.datasource.url=jdbc:postgresql://<host>:<port>/<dbname>
   spring.datasource.username=<dbuser>
   spring.datasource.password=<dbpassword>
   spring.datasource.driver-class-name=org.postgresql.Driver
   ```

#### 2. **Configuración de JWT**
   Para el manejo de autenticación, indica cómo configurar los parámetros del token JWT, como la clave secreta y la duración del token:
   ```properties
   # Configuración JWT
   jwt.secret=<jwt_secret_key>
   jwt.expiration=60  # Se maneja en milisegundos, pero por codigo se cambia a minutos JWTUtil.
   ```

#### 3. **Configuración de Correo Electrónico**
   Si el backend envía correos electrónicos (para verificación de cuenta y envio de ticket comprobante), es útil detallar la configuración de SMTP:
   ```properties
   # Configuración de correo SMTP
   spring.mail.host=smtp.example.com
   spring.mail.port=587
   spring.mail.username=<email_user>
   spring.mail.password=<email_password>
   spring.mail.properties.mail.smtp.auth=true
   spring.mail.properties.mail.smtp.starttls.enable=true
   ```

#### Completo `application.properties`:
   ```properties
   # Pool de conexiones
   spring.datasource.hikari.maximum-pool-size=10
   spring.datasource.hikari.minimum-idle=5
   spring.datasource.hikari.idle-timeout=30000
   spring.datasource.hikari.max-lifetime=1800000

   # Configuración de PostgreSQL
   spring.datasource.url=jdbc:postgresql://<host>:<port>/<dbname>
   spring.datasource.username=<dbuser>
   spring.datasource.password=<dbpassword>
   spring.datasource.driver-class-name=org.postgresql.Driver

   # Configuración JWT
   jwt.secret=<jwt_secret_key>
   jwt.expiration=3600000

   # Configuración de correo SMTP
   spring.mail.host=smtp.example.com
   spring.mail.port=587
   spring.mail.username=<email_user>
   spring.mail.password=<email_password>
   spring.mail.properties.mail.smtp.auth=true
   spring.mail.properties.mail.smtp.starttls.enable=true

   ```
