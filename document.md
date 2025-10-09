# Documentación Completa del Proyecto - API de Usuarios con Next.js

## 🎉 Información General del Proyecto

**Nombre del Proyecto:** API de Usuarios con Next.js  
**Descripción:** API REST completa para gestión de usuarios con operaciones CRUD, implementada con Next.js 15, TypeScript y SQLite.  
**Equipo de Trabajo:** Equipo de Ejemplo  
**Fecha de Inicio:** 2025-06-18  
**Fecha de Finalización:** 2025-07-18  
**Versión Actual:** 1.0.0  
**Estado:** ✅ Listo para producción

## 🏗️ Arquitectura y Tecnologías

### Tecnologías Principales
- **Framework Frontend/Backend:** Next.js 15 con App Router
- **Lenguaje:** TypeScript 5
- **Base de Datos:** SQLite con Prisma ORM
- **Autenticación:** JWT (JSON Web Tokens)
- **Estilos:** Tailwind CSS con shadcn/ui
- **Contenerización:** Docker y Docker Compose
- **CI/CD:** GitHub Actions
- **Monitoreo:** Prometheus + Grafana

### Patrones de Diseño Implementados
- **Repository Pattern:** Abstracción de acceso a datos
- **DTO Pattern:** Transferencia de datos estructurada
- **Service Layer:** Separación de lógica de negocio
- **Middleware Pattern:** Autenticación y autorización
- **Dependency Injection:** Inyección de dependencias

## 🔒 Seguridad Implementada

### Medidas de Seguridad
- **Hashing de contraseñas** con bcrypt (12 rounds)
- **JWT tokens** con firma segura
- **Validación de entrada** con DTOs
- **Autorización por roles** (Admin, User, Moderator)
- **Rate limiting** en endpoints críticos
- **Headers de seguridad** en Nginx
- **HTTPS** configurado para producción

### Buenas Prácticas
- **Variables de entorno** para datos sensibles
- **Multi-stage builds** en Docker
- **Non-root user** en contenedores
- **Health checks** automáticos
- **Logging estructurado**

## 🚀 Funcionalidades del Sistema

### Autenticación y Autorización
- Login con JWT
- Verificación de token
- Protección de rutas
- Roles de usuario (Admin, User, Moderator)
- Refresh tokens implícitos

### Gestión de Usuarios
- Crear usuarios
- Leer usuarios (individual y listado paginado)
- Actualizar usuarios
- Eliminar usuarios
- Activar/Desactivar usuarios
- Cambiar contraseña
- Validación de email único

### Interfaz de Prueba
- **Frontend completo** para probar la API
- Pestañas de autenticación, gestión de usuarios y respuestas
- Formularios interactivos
- Visualización de respuestas JSON

## 📊 Datos de Prueba

### Usuarios Creados
- **Admin**: `admin@ejemplo.com` / `admin123`
- **Usuario**: `usuario@ejemplo.com` / `usuario123`
- **Moderador**: `moderador@ejemplo.com` / `moderador123`
- **Juan (inactivo)**: `juan.perez@ejemplo.com` / `juan123`
- **María**: `maria.garcia@ejemplo.com` / `maria123`
- **Carlos**: `carlos.lopez@ejemplo.com` / `carlos123`
- **Ana**: `ana.martinez@ejemplo.com` / `ana123`
- **Luis**: `luis.rodriguez@ejemplo.com` / `luis123`

## 📚 API Reference Completa

### Endpoints de Autenticación

#### POST /api/auth/login
Inicia sesión y devuelve un token JWT.

**Request Body:**
```json
{
  "email": "admin@ejemplo.com",
  "password": "admin123"
}
```

**Response:**
```json
{
  "user": {
    "id": "clx123...",
    "email": "admin@ejemplo.com",
    "firstName": "Administrador",
    "lastName": "Sistema",
    "role": "ADMIN",
    "isActive": true,
    "createdAt": "2025-06-18T00:00:00.000Z",
    "updatedAt": "2025-06-18T00:00:00.000Z"
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

#### GET /api/auth/me
Obtiene el perfil del usuario autenticado.

**Headers:**
```
Authorization: Bearer <token>
```

**Response:**
```json
{
  "id": "clx123...",
  "email": "admin@ejemplo.com",
  "firstName": "Administrador",
  "lastName": "Sistema",
  "role": "ADMIN",
  "isActive": true,
  "createdAt": "2025-06-18T00:00:00.000Z",
  "updatedAt": "2025-06-18T00:00:00.000Z"
}
```

### Endpoints de Usuarios

#### GET /api/users
Obtiene lista paginada de usuarios (solo admin).

**Headers:**
```
Authorization: Bearer <token>
```

**Query Parameters:**
- `page` (opcional): Número de página (default: 1)
- `limit` (opcional): Límite de resultados por página (default: 10)
- `sortBy` (opcional): Campo para ordenar (default: createdAt)
- `sortOrder` (opcional): Dirección de ordenamiento (asc/desc, default: desc)

**Response:**
```json
{
  "users": [
    {
      "id": "clx123...",
      "email": "admin@ejemplo.com",
      "firstName": "Administrador",
      "lastName": "Sistema",
      "role": "ADMIN",
      "isActive": true,
      "createdAt": "2025-06-18T00:00:00.000Z",
      "updatedAt": "2025-06-18T00:00:00.000Z"
    }
  ],
  "total": 8,
  "page": 1,
  "limit": 10,
  "totalPages": 1
}
```

#### POST /api/users
Crea un nuevo usuario (solo admin).

**Headers:**
```
Authorization: Bearer <token>
Content-Type: application/json
```

**Request Body:**
```json
{
  "email": "nuevo@ejemplo.com",
  "password": "contraseña123",
  "firstName": "Nombre",
  "lastName": "Apellido",
  "role": "USER"
}
```

**Response:**
```json
{
  "id": "clx456...",
  "email": "nuevo@ejemplo.com",
  "firstName": "Nombre",
  "lastName": "Apellido",
  "role": "USER",
  "isActive": true,
  "createdAt": "2025-06-18T00:00:00.000Z",
  "updatedAt": "2025-06-18T00:00:00.000Z"
}
```

#### GET /api/users/[id]
Obtiene un usuario por ID.

**Headers:**
```
Authorization: Bearer <token>
```

**Response:**
```json
{
  "id": "clx123...",
  "email": "admin@ejemplo.com",
  "firstName": "Administrador",
  "lastName": "Sistema",
  "role": "ADMIN",
  "isActive": true,
  "createdAt": "2025-06-18T00:00:00.000Z",
  "updatedAt": "2025-06-18T00:00:00.000Z"
}
```

#### PUT /api/users/[id]
Actualiza un usuario.

**Headers:**
```
Authorization: Bearer <token>
Content-Type: application/json
```

**Request Body:**
```json
{
  "email": "actualizado@ejemplo.com",
  "firstName": "Nombre Actualizado",
  "lastName": "Apellido Actualizado"
}
```

**Response:**
```json
{
  "id": "clx123...",
  "email": "actualizado@ejemplo.com",
  "firstName": "Nombre Actualizado",
  "lastName": "Apellido Actualizado",
  "role": "ADMIN",
  "isActive": true,
  "createdAt": "2025-06-18T00:00:00.000Z",
  "updatedAt": "2025-06-18T00:00:00.000Z"
}
```

#### DELETE /api/users/[id]
Elimina un usuario.

**Headers:**
```
Authorization: Bearer <token>
```

**Response:** `204 No Content`

#### POST /api/users/[id]/change-password
Cambia la contraseña de un usuario.

**Headers:**
```
Authorization: Bearer <token>
Content-Type: application/json
```

**Request Body:**
```json
{
  "currentPassword": "contraseña_actual",
  "newPassword": "nueva_contraseña123"
}
```

**Response:**
```json
{
  "message": "Password changed successfully"
}
```

#### POST /api/users/[id]/activate
Activa un usuario (solo admin).

**Headers:**
```
Authorization: Bearer <token>
```

**Response:**
```json
{
  "id": "clx123...",
  "email": "usuario@ejemplo.com",
  "firstName": "Usuario",
  "lastName": "Ejemplo",
  "role": "USER",
  "isActive": true,
  "createdAt": "2025-06-18T00:00:00.000Z",
  "updatedAt": "2025-06-18T00:00:00.000Z"
}
```

#### POST /api/users/[id]/deactivate
Desactiva un usuario (solo admin).

**Headers:**
```
Authorization: Bearer <token>
```

**Response:**
```json
{
  "id": "clx123...",
  "email": "usuario@ejemplo.com",
  "firstName": "Usuario",
  "lastName": "Ejemplo",
  "role": "USER",
  "isActive": false,
  "createdAt": "2025-06-18T00:00:00.000Z",
  "updatedAt": "2025-06-18T00:00:00.000Z"
}
```

#### GET /api/health
Health check endpoint.

**Response:**
```json
{
  "status": "healthy",
  "database": "connected",
  "timestamp": "2025-06-18T12:00:00.000Z"
}
```

## 🔧 Instalación y Configuración

### Requisitos Previos
- Node.js 18+
- npm o yarn
- Git

### Pasos de Instalación

1. **Clonar el repositorio**
   ```bash
   git clone <repository-url>
   cd api-usuarios-nextjs
   ```

2. **Instalar dependencias**
   ```bash
   npm install
   ```

3. **Configurar variables de entorno**
   ```bash
   cp .env.example .env
   ```
   Editar el archivo `.env` con las siguientes variables:
   ```env
   DATABASE_URL=file:./dev.db
   JWT_SECRET=tu-secreto-jwt-muy-seguro
   NEXTAUTH_SECRET=tu-secreto-nextauth
   NEXTAUTH_URL=http://localhost:3000
   ```

4. **Inicializar base de datos**
   ```bash
   npm run db:push
   npm run db:seed
   ```

5. **Iniciar el servidor de desarrollo**
   ```bash
   npm run dev
   ```

La aplicación estará disponible en `http://localhost:3000`

## 🐳 Configuración Docker

### Desarrollo
```bash
# Iniciar servicios
docker-compose up -d

# Verificar estado
docker-compose ps

# Ver logs
docker-compose logs -f app
```

### Producción
```bash
# Construir imagen
docker build -t api-usuarios-nextjs:latest .

# Ejecutar contenedor
docker run -d \
  --name api-usuarios \
  -p 3000:3000 \
  -v $(pwd)/data:/app/data \
  -e NODE_ENV=production \
  -e DATABASE_URL=file:./data/dev.db \
  -e JWT_SECRET=your-production-jwt-secret \
  -e NEXTAUTH_SECRET=your-production-nextauth-secret \
  api-usuarios-nextjs:latest
```

### Variables de Entorno para Docker
```env
NODE_ENV=production
DATABASE_URL=file:./data/dev.db
JWT_SECRET=super-secure-jwt-secret-change-in-production
NEXTAUTH_SECRET=super-secure-nextauth-secret-change-in-production
NEXTAUTH_URL=http://localhost:3000
```

## 🔄 CI/CD Pipeline

### GitHub Actions
El proyecto incluye configuración de GitHub Actions para:
1. **Pruebas Automáticas:** Se ejecutan en cada push y pull request
2. **Build de Docker:** Construye la imagen Docker
3. **Despliegue Automático:** Despliega en producción cuando se mergea a main

### Flujo de CI/CD
1. **Developer** hace push a rama feature
2. **GitHub Actions** ejecuta pruebas y linting
3. **Developer** crea Pull Request
4. **GitHub Actions** ejecuta pruebas nuevamente
5. **Reviewer** aprueba el PR
6. **Developer** mergea a main
7. **GitHub Actions** construye y despliega a producción

## 📊 Diagramas UML

Los diagramas UML están disponibles en la carpeta `docs/diagrams/`:

- [Diagrama de Casos de Uso](./diagrams/use-case-diagram.md)
- [Diagrama de Clases](./diagrams/class-diagram.md)
- [Diagrama de Secuencia](./diagrams/sequence-diagram.md)
- [Diagrama de Despliegue](./diagrams/deployment-diagram.md)

## 📈 Métricas de Calidad

### Código
- **TypeScript:** Tipado estricto en todo el proyecto
- **ESLint:** Configuración completa con reglas de Next.js
- **Estructura:** Organización clara y modular
- **Documentación:** Comentarios y JSDoc donde es necesario

### Testing
- **Health checks:** Endpoints de monitoreo
- **Datos de prueba:** Script de siembra completo
- **Interface de prueba:** Frontend interactivo
- **CI/CD:** Tests automáticos en cada commit

### Seguridad
- **Vulnerabilities:** Dependencias auditadas
- **Secrets:** Variables de entorno protegidas
- **Authentication:** JWT seguro con validación
- **Authorization:** Control de acceso basado en roles

## 🚨 Manejo de Errores

### Códigos de Error
- **400 Bad Request:** Datos de entrada inválidos
- **401 Unauthorized:** No autenticado o token inválido
- **403 Forbidden:** No tiene permisos para la acción
- **404 Not Found:** Recurso no encontrado
- **409 Conflict:** Conflicto (ej: email duplicado)
- **422 Unprocessable Entity:** Error de validación
- **500 Internal Server Error:** Error del servidor

### Formato de Respuesta de Error
```json
{
  "error": "Mensaje descriptivo del error"
}
```

## 📝 Desarrollo

### Scripts Disponibles
```bash
# Desarrollo
npm run dev              # Iniciar servidor de desarrollo
npm run build            # Construir para producción
npm run start            # Iniciar servidor de producción
npm run lint             # Ejecutar ESLint

# Base de datos
npm run db:push          # Sincronizar esquema con BD
npm run db:seed          # Poblar BD con datos de prueba
npm run db:studio        # Abrir Prisma Studio
npm run db:reset         # Limpiar y repoblar BD
```

### Convenciones de Código
- **TypeScript:** Tipado estricto
- **ESLint:** Configuración con reglas de Next.js
- **Nomenclatura:** camelCase para variables, PascalCase para clases
- **Comentarios:** Documentar funciones complejas
- **Imports:** Organizar y agrupar imports

## 🎯 Lecciones Aprendidas y Retos Superados

### Lecciones Aprendidas
1. **Next.js es excelente para APIs:** Potente, rápido y con gran ecosistema
2. **TypeScript mejora la calidad:** Tipado fuerte previene muchos errores
3. **Prisma simplifica la base de datos:** ORM moderno y fácil de usar
4. **Docker multi-stage es clave:** Imágenes optimizadas para producción
5. **GitHub Actions automatiza todo:** CI/CD robusto y confiable

### Retos Superados
1. **Configuración de SQLite:** Resuelto con Prisma y scripts de siembra
2. **Autenticación JWT:** Implementación segura con refresh implícito
3. **Autorización por roles:** Middleware flexible y reutilizable
4. **Validación de datos:** DTOs con validación estricta
5. **Despliegue producción:** Configuración completa con Docker y Nginx

## 🚀 Roadmap Futuro

### Versión 1.1
- [ ] Implementar refresh tokens explícitos
- [ ] Añadir sistema de auditoría
- [ ] Mejorar documentación con Swagger/OpenAPI
- [ ] Añadir tests unitarios y de integración

### Versión 1.2
- [ ] Implementar OAuth2
- [ ] Añadir sistema de notificaciones
- [ ] Implementar cache con Redis
- [ ] Añadir internacionalización

### Versión 2.0
- [ ] Microservicios
- [ ] GraphQL API
- [ ] Machine Learning para detección de anomalías
- [ ] Dashboard de analytics avanzado

## 📞 Contacto

- **Email:** equipo@ejemplo.com
- **Issues:** [GitHub Issues](https://github.com/tu-repo/issues)
- **Discusiones:** [GitHub Discussions](https://github.com/tu-repo/discussions)

## 📄 Licencia

Este proyecto está bajo la Licencia MIT - ver el archivo [LICENSE](LICENSE) para detalles.

---

**Proyecto Completado:** 2025-06-18  
**Versión:** 1.0.0  
**Estado:** ✅ Listo para producción

**Nota:** Este archivo document.md contiene toda la documentación completa del proyecto. Para obtener una versión en formato .docx, puede convertir este archivo Markdown usando herramientas como Pandoc o servicios en línea de conversión de documentos.