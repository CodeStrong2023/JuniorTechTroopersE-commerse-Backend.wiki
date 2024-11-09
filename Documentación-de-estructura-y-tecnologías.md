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