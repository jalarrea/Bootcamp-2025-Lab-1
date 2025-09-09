# Bootcamp 2025 - Lab 1

Este es un proyecto de ejemplo desarrollado para el **Bootcamp 2025 - Lab 1** que demuestra los conceptos básicos de una API REST usando Node.js y Express.js.

## 📋 Descripción

API REST simple para la gestión de usuarios que incluye operaciones CRUD (Create, Read, Update, Delete) con validación de datos usando express-validator.

## 🚀 Características

- **CRUD completo de usuarios**: Crear, leer, actualizar y eliminar usuarios
- **Validación de datos**: Implementada con express-validator
- **Estructura RESTful**: Endpoints siguiendo convenciones REST
- **Respuestas consistentes**: Formato estandarizado de respuestas JSON
- **Hot reload**: Configurado con nodemon para desarrollo

## 🛠️ Tecnologías

- **Node.js**: Entorno de ejecución de JavaScript
- **Express.js**: Framework web para Node.js
- **express-validator**: Librería para validación de datos
- **nodemon**: Herramienta para desarrollo que reinicia automáticamente el servidor

## 📦 Instalación

1. Clona el repositorio:
```bash
git clone https://github.com/jalarrea/Bootcamp-2025-Clase-1.git
cd Bootcamp-2025-Lab-1
```

2. Instala las dependencias:
```bash
npm install
```

3. Inicia el servidor:
```bash
npm start
```

El servidor estará ejecutándose en `http://localhost:3001`

## 🔗 Endpoints

### Obtener todos los usuarios
```http
GET /api/users
```

**Respuesta exitosa:**
```json
{
  "code": "OK",
  "message": "Users are available!",
  "data": {
    "users": [
      {
        "id": 1,
        "name": "Carlos",
        "email": "carlos@gmail.com",
        "age": 20
      }
    ]
  }
}
```

### Obtener usuario por ID
```http
GET /api/users/query?id=1
```

**Parámetros de consulta:**
- `id` (requerido): ID del usuario

**Respuesta exitosa:**
```json
{
  "code": "OK",
  "message": "Users are available!",
  "data": {
    "user": {
      "id": 1,
      "name": "Carlos",
      "email": "carlos@gmail.com",
      "age": 20
    }
  }
}
```

### Crear un nuevo usuario
```http
POST /api/users
```

**Body:**
```json
{
  "name": "Juan",
  "age": 25
}
```

**Respuesta exitosa:**
```json
{
  "code": "OK",
  "message": "User created successfully!",
  "data": {
    "user": {
      "name": "Juan",
      "age": 25
    }
  }
}
```

### Actualizar un usuario
```http
PUT /api/users/:id
```

**Parámetros de ruta:**
- `id`: ID del usuario a actualizar

**Body:**
```json
{
  "name": "Juan Carlos",
  "email": "juan.carlos@gmail.com"
}
```

**Respuesta exitosa:**
```json
{
  "code": "OK",
  "message": "User updated successfully!",
  "data": {
    "user": {
      "id": 1,
      "name": "Juan Carlos",
      "email": "juan.carlos@gmail.com",
      "age": 20
    }
  }
}
```

### Eliminar un usuario
```http
DELETE /api/users/:id
```

**Parámetros de ruta:**
- `id`: ID del usuario a eliminar

**Respuesta exitosa:**
```json
{
  "code": "OK",
  "message": "User deleted!",
  "data": {
    "user": {
      "id": 1,
      "name": "Carlos",
      "email": "carlos@gmail.com",
      "age": 20
    }
  }
}
```

## 📝 Códigos de respuesta

- `OK`: Operación exitosa
- `PF`: Error de validación o parámetros faltantes
- `NF`: Recurso no encontrado

## 🧪 Pruebas

Puedes probar los endpoints usando herramientas como:
- **Postman**
- **Thunder Client** (extensión de VS Code)
- **curl**

### Ejemplo con curl:

```bash
# Obtener todos los usuarios
curl http://localhost:3001/api/users

# Crear un nuevo usuario
curl -X POST http://localhost:3001/api/users \
  -H "Content-Type: application/json" \
  -d '{"name": "Ana", "age": 28}'

# Obtener usuario por ID
curl "http://localhost:3001/api/users/query?id=1"
```

## 🤝 Contribuir

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia ISC. Ver el archivo `LICENSE` para más detalles.

## 👨‍💻 Autor

**Leonardo Larrea** - [leonardo.larrea1@gmail.com](mailto:leonardo.larrea1@gmail.com)

## 🔗 Enlaces

- [Repositorio del proyecto](https://github.com/jalarrea/Bootcamp-2025-Clase-1)
- [Reportar un bug](https://github.com/jalarrea/Bootcamp-2025-Clase-1/issues)

---

*Desarrollado como parte del Bootcamp 2025 - Lab 1*
