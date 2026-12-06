# 🚗 AutoGestor — Sistema de Gestión de Vehículos

**Aplicación web Full-Stack desarrollada con Python, FastAPI y PostgreSQL, con autenticación JWT, control de acceso por roles, gestión de vehículos y almacenamiento de imágenes en la nube.**

🌐 **[Ver aplicación en línea](https://autogestor-lkyy.onrender.com)**

## 📌 Descripción

AutoGestor es una aplicación web diseñada para administrar un inventario de vehículos mediante una interfaz sencilla y una API REST.

El proyecto fue desarrollado para poner en práctica conceptos de desarrollo Backend, arquitectura por capas, bases de datos relacionales, autenticación, autorización, almacenamiento de archivos y despliegue en la nube.

El sistema permite gestionar información de vehículos, consultar inventarios y administrar imágenes, con restricciones de acceso según el rol del usuario.

## Inicio rápido con Docker

1. Copia `.env.docker.example` a `.env.docker`. Configura `POSTGRES_PASSWORD` con una contraseña para tu entorno local y `SECRET_KEY` con una clave aleatoria larga. Usa `IMAGE_STORAGE=local` para probar sin Cloudinary.
2. Arranca la aplicación desde la raíz del repositorio:

   ```bash
   docker compose --env-file .env.docker up --build -d
   docker compose --env-file .env.docker ps
   ```

3. Cuando el servicio web esté listo, crea el primer administrador:

   ```bash
   docker compose --env-file .env.docker exec web python crear_admin.py --nombre "Admin local" --email admin@example.com
   ```

   Sustituye el correo por el de tu cuenta local. El comando pide la contraseña de forma interactiva y se detiene si ya existe un administrador.

4. Abre [AutoGestor](http://127.0.0.1:8000/) e inicia sesión. Puedes explorar la API en [Swagger](http://127.0.0.1:8000/docs).

Para detener los servicios conservando los volúmenes, ejecuta `docker compose --env-file .env.docker down`.

## 🚀 Funcionalidades principales

- Autenticación de usuarios mediante JWT.
- Almacenamiento seguro de contraseñas mediante hashing.
- Control de acceso basado en roles: administrador y usuario.
- Registro, consulta, actualización y eliminación de vehículos.
- Búsqueda y filtrado por marca, modelo, precio y estado.
- Paginación de resultados.
- Gestión de fotografías por vehículo.
- Selección de imagen principal.
- Validación de datos y manejo de errores HTTP.
- Documentación interactiva de la API mediante Swagger.
- Pruebas automatizadas de autenticación con Pytest.
- Despliegue de la aplicación y servicios de datos en la nube.

## 🛠️ Tecnologías utilizadas

| Categoría | Tecnologías |
|---|---|
| Lenguaje principal | Python |
| Framework Backend | FastAPI |
| Base de datos | PostgreSQL |
| ORM | SQLAlchemy |
| Validación | Pydantic |
| Autenticación | JWT |
| Seguridad de contraseñas | Argon2 / pwdlib |
| Frontend | HTML, CSS y JavaScript |
| Almacenamiento de imágenes | Cloudinary |
| Base de datos en la nube | Neon |
| Hosting | Render |
| Contenedores | Docker |
| Pruebas | Pytest |
| Control de versiones | Git y GitHub |

## 🏗️ Arquitectura del proyecto

AutoGestor utiliza una organización por capas para separar responsabilidades y facilitar el mantenimiento del código.

```text
AutoGestor/
├── main.py
├── database.py
├── models.py
├── security.py
├── routes/
│   ├── vehiculos.py
│   └── usuarios.py
├── services/
│   ├── vehiculos.py
│   └── usuarios.py
├── Repository/
│   ├── vehiculos.py
│   └── usuarios.py
├── tests/
│   └── test_seguridad.py
└── README.md
```

**Responsabilidades principales:**

- **Routes:** define los endpoints y recibe las solicitudes HTTP.
- **Services:** contiene la lógica de negocio.
- **Repository:** administra las operaciones de acceso a datos.
- **Models:** representa las entidades de la base de datos.
- **Security:** gestiona los tokens JWT, contraseñas y permisos.
- **Database:** configura la conexión con PostgreSQL.

Esta separación permite mantener un código más organizado, reutilizable y sencillo de ampliar.

## 🔐 Autenticación y autorización

La aplicación implementa autenticación mediante JSON Web Tokens (JWT).

Los usuarios deben iniciar sesión para acceder a las rutas protegidas.

El sistema contempla dos niveles de acceso:

**Administrador**

- Registrar vehículos.
- Modificar información.
- Eliminar vehículos.
- Administrar fotografías.
- Gestionar usuarios.

**Usuario**

- Iniciar sesión.
- Consultar el inventario.
- Buscar y filtrar vehículos.
- Consultar su perfil.

Las operaciones administrativas están protegidas mediante dependencias de autorización en FastAPI.

## 🚘 Gestión de vehículos

Cada vehículo puede almacenar información como:

- Marca y modelo.
- Año de fabricación.
- Precio.
- Kilometraje.
- Color.
- Descripción.
- Estado de disponibilidad.
- Fotografías asociadas.

El sistema permite consultar el inventario mediante filtros y paginación, facilitando la búsqueda de registros.

## 🖼️ Almacenamiento de imágenes

Las imágenes de los vehículos se gestionan mediante Cloudinary.

La aplicación permite cargar varias fotografías, seleccionar una imagen principal y eliminar imágenes asociadas.

Se implementaron validaciones de formato y tamaño para controlar los archivos recibidos por la API.

## ☁️ Despliegue en la nube

La aplicación utiliza tres servicios principales:

- **Render:** alojamiento y ejecución del Backend.
- **Neon:** base de datos PostgreSQL administrada.
- **Cloudinary:** almacenamiento y entrega de imágenes.

El despliegue permite acceder a AutoGestor desde internet sin depender de que el entorno de desarrollo local permanezca encendido.

**Aplicación:** https://autogestor-lkyy.onrender.com

*Nota: el servicio gratuito de Render puede suspenderse por inactividad y tardar un poco en responder a la primera solicitud.*

## 🧪 Pruebas automatizadas

La suite usa pytest, FastAPI TestClient y una base SQLite temporal.

| Escenario | Resultado esperado |
|---|---|
| Consultar vehículos sin sesión | `401` |
| Crear un vehículo sin sesión | `401` |
| Consultar usuarios sin sesión | `401` |
| Consultar el perfil sin sesión | `401` |
| Intentar crear un vehículo con una cuenta sin rol de administrador | `403` |
| Crear y consultar un vehículo como administrador | `201` y `200` |

Para ejecutar las seis pruebas desde la raíz del repositorio:

```bash
python -m pip install -r requirements.txt pytest httpx
python -m pytest tests/test_seguridad.py -v
```

[GitHub Actions](https://github.com/christomdf-oss/Autogestor/actions) ejecuta la suite en los pull requests hacia `main`. Por separado, se validó manualmente una instalación limpia con Docker Compose y PostgreSQL, desde el alta del primer administrador hasta el registro de un vehículo con imagen.

## 📚 Aprendizajes obtenidos

Durante el desarrollo de AutoGestor se trabajaron conceptos fundamentales del desarrollo Backend:

- Diseño e implementación de APIs REST.
- Operaciones CRUD.
- Modelado de bases de datos relacionales.
- Consultas mediante SQLAlchemy.
- Validación con Pydantic.
- Autenticación JWT y autorización por roles.
- Gestión de archivos e integración con servicios externos.
- Uso de variables de entorno.
- Contenedores con Docker.
- Despliegue y configuración de servicios en la nube.
- Pruebas automatizadas.
- Control de versiones con Git.

## 🔮 Posibles mejoras futuras

- Ampliar la cobertura de pruebas automatizadas.
- Incorporar pruebas de integración.
- Implementar migraciones con Alembic.
- Agregar monitoreo y registros de auditoría.
- Mejorar la experiencia de usuario.
- Incorporar recuperación de contraseñas.

## 👨‍💻 Autor

**Christopher — Ingeniería en Sistemas Computacionales**

Proyecto de portafolio enfocado en desarrollo Backend con Python, FastAPI, PostgreSQL y tecnologías de despliegue en la nube.

**GitHub:** https://github.com/christomdf-oss/Autogestor

---

*AutoGestor es un proyecto de aprendizaje y portafolio desarrollado para demostrar conocimientos prácticos en construcción, seguridad y despliegue de aplicaciones web.*
