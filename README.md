device_systems — EV09
FastAPI con SQLAlchemy: Persistencia de Datos y CRUD sobre Base de Datos.
Autora: Yessika Gomez  
GitHub: https://github.com/YessikaGP  
Versión: 3.0.0
---
Descripción
API REST para la gestión de usuarios del sistema `device_systems`. Esta versión evoluciona el EV08 incorporando persistencia real de datos mediante SQLAlchemy y SQLite, reemplazando el almacenamiento en memoria por una base de datos relacional.
Funcionalidades implementadas:
Conexión a base de datos SQLite con SQLAlchemy
Modelo ORM `User` con constraints y tipos de datos
Separación entre modelos SQLAlchemy y schemas Pydantic
CRUD completo sobre base de datos
Filtrado por rol, estado activo y ordenamiento
Validaciones con Pydantic v2
Manejo de errores con `HTTPException`
Documentación automática Swagger/OpenAPI
---
Tecnologías
Python 3.10+
FastAPI
Uvicorn
SQLAlchemy 2.0
Pydantic v2
SQLite
---
Instalación de dependencias
```bash
pip install -r requirements.txt
```
Ejecución del servidor
```bash
uvicorn app.main:app --reload
```
---
Estructura del proyecto
```
device_systems/
├── app/
│   ├── main.py
│   ├── database/
│   │   └── connection.py
│   ├── models/
│   │   └── user_model.py
│   ├── schemas/
│   │   └── user_schema.py
│   ├── services/
│   │   └── user_service.py
│   ├── dependencies/
│   │   └── database_dependency.py
│   └── routes/
│       └── user_routes.py
├── device_systems.db
├── requirements.txt
└── README.md
```
![Estructura del proyecto](images/imagen1.png)
---
Base de datos generada
Al ejecutar el servidor por primera vez, SQLAlchemy crea automáticamente el archivo `device_systems.db` con la tabla `users`.
![Base de datos generada](images/imagen2.png)
---
Endpoints
Método	Ruta	Descripción	Código
GET	/users	Listar usuarios	200
GET	/users/{id}	Obtener usuario por ID	200
POST	/users	Crear usuario	201
PUT	/users/{id}	Actualizar usuario completo	200
PATCH	/users/{id}	Actualizar usuario parcialmente	200
DELETE	/users/{id}	Eliminar usuario	204
---
Códigos de estado HTTP
Caso	Código
Listar / Consultar	200 OK
Crear	201 Created
Actualizar	200 OK
Eliminar	204 No Content
Usuario no encontrado	404 Not Found
Email duplicado / Rol no válido	400 Bad Request
Datos inválidos (Pydantic)	422 Unprocessable Entity
PATCH sin datos	400 Bad Request
---
Swagger UI
![Swagger UI - Vista general](images/imagen3.png)
---
Pruebas de endpoints
POST /users — Crear usuario (201 Created)
![POST crear usuario](images/imagen4.png)
---
POST /users — Email duplicado (400 Bad Request)
![POST email duplicado](images/imagen5.png)
---
GET /users — Listar usuarios (200 OK)
![GET listar usuarios](images/imagen6.png)
---
GET /users/{id} — Obtener por ID (200 OK)
![GET usuario por ID](images/imagen7.png)
---
GET /users/{id} — Usuario inexistente (404 Not Found)
![GET usuario no encontrado](images/imagen8.png)
---
PUT /users/{id} — Actualizar completo (200 OK)
![PUT actualizar usuario](images/imagen9.png)
---
PATCH /users/{id} — Actualizar parcial (200 OK)
![PATCH actualizar parcial](images/imagen10.png)
---
DELETE /users/{id} — Eliminar usuario (204 No Content)
![DELETE eliminar usuario](images/imagen11.png)
---
GET /users/{id} — Verificar eliminación (404 Not Found)
![GET verificar eliminacion](images/imagen12.png)
---
Diferencia entre Modelo SQLAlchemy y Schema Pydantic
Aspecto	Modelo SQLAlchemy (`user_model.py`)	Schema Pydantic (`user_schema.py`)
Propósito	Representar la tabla en base de datos	Validar y serializar datos de la API
Uso	ORM, consultas, persistencia	Entrada (request) y salida (response)
Validación	Constraints de BD (unique, nullable)	Validaciones de negocio (min_length, email)
Ejemplo	`Column(String, nullable=False)`	`Field(..., min_length=3)`
Relación con BD	Sí, mapea directamente a una tabla	No, solo existe en la capa de la API
Diferencia clave: El modelo SQLAlchemy define cómo se almacena la información en la base de datos. El schema Pydantic define cómo se recibe y se responde desde la API. Son capas separadas: el modelo habla con la base de datos, el schema habla con el cliente.
---
Reflexión final
Incorporar SQLAlchemy a la API transformó completamente la forma en que se gestionan los datos. En las versiones anteriores (EV07 y EV08), los usuarios se almacenaban en listas en memoria y se perdían al reiniciar el servidor. Con SQLAlchemy y SQLite, los datos persisten de forma real entre sesiones.
El uso de un ORM permite escribir consultas en Python en lugar de SQL puro, aplicar constraints directamente en el modelo (como `unique=True` en el email o `nullable=False` en campos obligatorios), y mantener una separación clara entre la capa de base de datos y la capa de la API mediante los schemas Pydantic.
Este es el paso fundamental para construir APIs REST listas para producción: sin persistencia real, una API no tiene utilidad práctica.
---
Documentación automática
Swagger UI: http://127.0.0.1:8000/docs
ReDoc: http://127.0.0.1:8000/redoc