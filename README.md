# API de Autenticación - Node.js + Express

API REST simple para autenticación de usuarios con registro, login y recuperación de contraseña.

## Instalación

1. Navega a la carpeta del proyecto:
```bash
cd AuthAPI
```

2. Instala las dependencias:
```bash
npm install
```

## Uso

### Desarrollo
```bash
npm run dev
```

### Producción
```bash
npm start
```

El servidor se ejecutará en `http://localhost:3000`

## Endpoints

### 1. Registro de Usuario
**POST** `/api/auth/register`

Body:
```json
{
  "email": "usuario@ejemplo.com",
  "password": "password123"
}
```

Response:
```json
{
  "success": true,
  "message": "Usuario registrado correctamente"
}
```

### 2. Login
**POST** `/api/auth/login`

Body:
```json
{
  "email": "usuario@ejemplo.com",
  "password": "password123"
}
```

Response:
```json
{
  "success": true,
  "message": "Inicio de sesión exitoso",
  "user": {
    "id": 1234567890,
    "email": "usuario@ejemplo.com"
  }
}
```

### 3. Recuperación de Contraseña
**POST** `/api/auth/recoverPassword`

Body:
```json
{
  "email": "usuario@ejemplo.com"
}
```

Response:
```json
{
  "success": true,
  "message": "Si el email existe, recibirá instrucciones de recuperación"
}
```

### 4. Verificar Estado
**GET** `/api/health`

Response:
```json
{
  "status": "OK",
  "message": "API funcionando correctamente"
}
```

## Tecnologías

- **Express.js** - Framework web
- **bcryptjs** - Encriptación de contraseñas
- **CORS** - Control de acceso cross-origin
- **dotenv** - Gestión de variables de entorno

## Notas Importantes

- Las contraseñas se encriptan con bcryptjs
- La API valida email y contraseña
- La contraseña debe tener mínimo 6 caracteres
- Usa base de datos en memoria (solo para desarrollo)
- En producción, implementar base de datos real (MongoDB, PostgreSQL, etc.)

## Configuración para Android

Si tu emulador está en localhost y necesitas conectar a la API en tu máquina:

En `RetrofitClient.kt` (tu app Android):
```kotlin
private const val BASE_URL = "http://10.0.2.2:3000/"
```

- `10.0.2.2` es la dirección especial para que el emulador acceda a localhost
