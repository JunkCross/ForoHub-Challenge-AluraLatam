#  ForoHub API REST - Challenge Alura Latam

![Java](https://img.shields.io/badge/Java-17+-orange.svg)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen.svg)
![Maven](https://img.shields.io/badge/Maven-4.0-blue.svg)
![MySQL](https://img.shields.io/badge/MySQL-8.0-blue.svg)
![JWT](https://img.shields.io/badge/JWT-Auth-red.svg)


## 📖 Descripción del Proyecto

**ForoHub** es una API REST que simula el backend de un foro de discusión, permitiendo a los usuarios crear, leer, actualizar y eliminar tópicos. Este proyecto fue desarrollado como parte del Challenge de Back-End de Alura Latam, aplicando las mejores prácticas de desarrollo con Spring Boot.

## Tecnologías Utilizadas

- **Java 17+**
- **Spring Boot 3**
- **Spring Data JPA**
- **Spring Security**
- **MySQL**
- **Flyway** (Migraciones de base de datos)
- **JWT** (Autenticación basada en tokens)
- **Lombok**
- **Bean Validation**

## Funcionalidades

1. **Gestión de Tópicos (CRUD):**
   - Registrar un nuevo tópico (`POST /topicos`).
   - Listar todos los tópicos con paginación y ordenación (`GET /topicos`).
   - Mostrar el detalle de un tópico específico (`GET /topicos/{id}`).
   - Actualizar el título y mensaje de un tópico (`PUT /topicos/{id}`).
   - Eliminar un tópico (`DELETE /topicos/{id}`).
2. **Autenticación:**
   - Inicio de sesión (`POST /login`) para obtener un token JWT.
   - Protección de endpoints de escritura mediante tokens Bearer.
3. **Validaciones de Negocio**:
   - No se permiten tópicos con título y mensaje duplicados.
   - Campos obligatorios validados mediante Bean Validation.
4. **Paginación y Ordenamiento**: 
   - El listado de tópicos está paginado y ordenado por fecha de creación.
5. **Tratamiento de Errores:**
   - Manejo centralizado de excepciones con `RestControllerAdvice`.

## 🚀 API Endpoints

| Acción | Método | URL | Requiere Auth | Body (JSON) | Respuesta Exitosa |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Autenticar Usuario** | `POST` | `/login` | No | `{ "email", "contrasena" }` | `200 OK` + Token JWT |
| **Listar Tópicos** | `GET` | `/topicos` | No | N/A | `200 OK` + Lista paginada |
| **Ver Tópico** | `GET` | `/topicos/{id}` | No | N/A | `200 OK` + Datos del tópico |
| **Crear Tópico** | `POST` | `/topicos` | **Sí** (Bearer) | `{ "titulo", "mensaje", "autorId", "curso" }` | `201 Created` + Datos del tópico |
| **Actualizar Tópico** | `PUT` | `/topicos/{id}` | **Sí** (Bearer) | `{ "titulo", "mensaje" }` | `200 OK` + Datos actualizados |
| **Eliminar Tópico** | `DELETE`| `/topicos/{id}` | **Sí** (Bearer) | N/A | `204 No Content` |

---

## Configuración del Proyecto

### Requisitos Previos

- JDK 17 o superior.
- Maven 4.0+.
- MySQL 8.0+.

### Pasos para la Configuración
1.  **Clonar el Repositorio**:
    ```bash
    git clone <URL_DEL_REPOSITORIO>
    cd ForoHub
    ```

2.  **Configurar la Base de Datos**:
    -   Abre MySQL y crea una nueva base de datos:
        ```sql
        CREATE DATABASE forohub_api;
        ```
    -   Edita el archivo `src/main/resources/application.properties` con tus credenciales de MySQL:
        ```properties
        spring.datasource.url=jdbc:mysql://localhost:3306/forohub_api
        spring.datasource.username=tu_usuario
        spring.datasource.password=tu_contraseña
        ```

3.  **Crear un Usuario para Pruebas**:
    -   Para poder obtener un token, necesitas un usuario en la base de datos. La contraseña debe estar encriptada con BCrypt.
    -   Puedes generar un hash BCrypt online y ejecutar el siguiente `INSERT` en tu base de datos:
        ```sql
        INSERT INTO usuarios (nombre, email, contrasena) VALUES ('Admin', 'admin@forohub.com', 'HASH_BCRYPT_GENERADO_AQUI');
        ```

### Ejecución
-   La aplicación utiliza **Flyway** para ejecutar las migraciones de la base de datos automáticamente al arrancar.
-   Para iniciar la API, ejecuta el siguiente comando en la raíz del proyecto:
    ```bash
    mvn spring-boot:run
    ```
-   La API estará disponible en `http://localhost:8081`.

---

## Endpoints Principales

- `POST /login`: Envía `email` y `contrasena` en formato JSON para obtener el token.
- `GET /topicos`: Lista paginada de tópicos. Requiere token Bearer en el header.
- `POST /topicos`: Crea un nuevo tópico. Requiere token Bearer.

## Endpoints Secundarios
- `GET /topicos/{id}`: Detalle de un tópico.
- `PUT /topicos/{id}`: Actualiza un tópico. Requiere token Bearer.
- `DELETE /topicos/{id}`: Elimina un tópico. Requiere token Bearer.

---
Desarrollado para el Challenge ForoHub de Alura Latam.
