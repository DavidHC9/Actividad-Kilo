# Stack Tecnológico - API de Usuarios con Next.js

## Introducción

Este documento describe detalladamente el stack tecnológico utilizado en el proyecto **API de Usuarios con Next.js**. El proyecto implementa una API REST completa para gestión de usuarios con operaciones CRUD, autenticación JWT, roles de usuario, y funcionalidades avanzadas como WebSockets y monitoreo. El stack está diseñado para ser moderno, escalable y fácil de mantener.

## Framework Principal: Next.js 15

### Versión y Características
- **Versión**: 15.1.6
- **App Router**: Utiliza el nuevo sistema de enrutamiento basado en carpetas
- **API Routes**: Implementa endpoints REST en `/src/app/api/`
- **Server Components**: Optimización automática de componentes del servidor
- **Middleware**: Autenticación y autorización a nivel de middleware

### Integración Técnica
- Los endpoints API están organizados en carpetas bajo `/src/app/api/`
- Cada endpoint tiene su propio archivo `route.ts` con handlers HTTP
- El middleware de autenticación se ejecuta antes de procesar las rutas protegidas
- Soporte nativo para TypeScript sin configuración adicional

## Lenguaje: TypeScript 5

### Versión y Configuración
- **Versión**: 5.x
- **Configuración**: `tsconfig.json` optimizado para Next.js
- **Strict Mode**: Habilitado para mayor seguridad de tipos
- **Path Mapping**: Configurado con `@/` para imports limpios

### Beneficios Implementados
- Tipado fuerte en todos los modelos de datos (User, DTOs)
- Validación de tipos en tiempo de compilación
- IntelliSense mejorado en el IDE
- Reducción de errores en runtime

## Base de Datos: Prisma ORM con SQLite

### Versión y Configuración
- **Prisma Version**: 6.4.0
- **Base de Datos**: SQLite (archivo local `custom.db`)
- **Schema**: Definido en `prisma/schema.prisma`
- **Cliente**: `@prisma/client` versión 6.4.0

### Modelo de Datos
```prisma
model User {
  id          String   @id @default(cuid())
  email       String   @unique
  password    String
  firstName   String
  lastName    String
  role        UserRole @default(USER)
  isActive    Boolean  @default(true)
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
  lastLoginAt DateTime?
}

enum UserRole {
  ADMIN
  USER
  MODERATOR
}
```

### Funcionalidades
- Migraciones automáticas con `prisma db push`
- Seed de datos con scripts en TypeScript
- Prisma Studio para gestión visual de la base de datos
- Relaciones y constraints definidas en el schema

## Autenticación: JWT (JSON Web Tokens)

### Librerías Utilizadas
- **jsonwebtoken**: Versión 9.0.2 para generación y verificación de tokens
- **bcryptjs**: Versión 2.4.3 para hash de contraseñas

### Implementación
- **Login Endpoint**: `/api/auth/login` valida credenciales y retorna JWT
- **Middleware de Autenticación**: Verifica tokens en rutas protegidas
- **Roles**: Sistema de autorización basado en roles (ADMIN, USER, MODERATOR)
- **Hashing**: Contraseñas hasheadas con bcrypt (salt rounds configurables)

### Seguridad
- Tokens con expiración configurable
- Verificación de firma HMAC-SHA256
- Protección contra ataques de timing en comparación de hashes
- Autorización granular por roles y ownership

## UI/UX: Tailwind CSS y shadcn/ui

### Tailwind CSS
- **Versión**: 4.0.0
- **Configuración**: `tailwind.config.ts` con tema personalizado
- **PostCSS**: Configurado en `postcss.config.mjs`
- **Componentes**: Sistema de diseño consistente

### shadcn/ui
- **Base**: Radix UI primitives (versión 1.x)
- **Componentes**: Más de 40 componentes preconstruidos
- **Tema**: Configurable con CSS variables
- **Accesibilidad**: Cumple estándares WCAG

### Integración
- Componentes UI en `/src/components/ui/`
- Tema consistente aplicado globalmente en `globals.css`
- Iconos de Lucide React (versión 0.474.0)
- Formularios con React Hook Form y Zod validation

## WebSockets: Socket.io

### Implementación
- **Librería**: Socket.io Server
- **Configuración**: En `src/lib/socket.ts`
- **Funcionalidad**: Servidor de echo para mensajes en tiempo real
- **Eventos**: `connection`, `message`, `disconnect`

### Características
- Conexiones bidireccionales en tiempo real
- Manejo de eventos personalizado
- Escalabilidad para múltiples clientes
- Integración con el sistema de autenticación

## Contenerización: Docker

### Dockerfile Multi-stage
- **Base Images**: Node.js Alpine para optimización
- **Multi-stage Build**: Separación de build y runtime
- **Optimización**: Capas de cache eficientes
- **Security**: Usuario no-root en producción

### Docker Compose
- **Entornos**: Desarrollo, staging y producción
- **Servicios**: App, Nginx, Prometheus, Grafana, Prisma Studio
- **Redes**: Puente personalizado para aislamiento
- **Volúmenes**: Persistencia de datos y logs

### Configuraciones
- `docker-compose.yml`: Configuración base
- `docker-compose.dev.yml`: Desarrollo con hot reload
- `docker-compose.prod.yml`: Producción con Nginx reverse proxy

## Monitoreo: Prometheus y Grafana

### Prometheus
- **Versión**: Latest oficial
- **Configuración**: `monitoring/prometheus.yml`
- **Métricas**: Recolección automática de métricas del sistema
- **Retención**: 200 horas de datos históricos

### Grafana
- **Versión**: Latest oficial
- **Dashboards**: Configurados automáticamente
- **Datasources**: Prometheus integrado
- **Seguridad**: Autenticación básica configurada

### Health Checks
- Endpoint `/api/health` para verificación de estado
- Checks automáticos en Docker Compose
- Métricas de uptime y rendimiento

## CI/CD: GitHub Actions

### Pipeline
- **Triggers**: Push a main y pull requests
- **Jobs**: Build, test, lint, security scan
- **Environments**: Staging y production
- **Deploy**: Automático a contenedores

### Herramientas
- **ESLint**: Configurado en `eslint.config.mjs`
- **Testing**: Framework preparado para Jest/Vitest
- **Security**: Análisis de dependencias con npm audit

## Infraestructura Adicional

### Nginx Reverse Proxy
- **Configuración**: `nginx.conf` optimizado
- **SSL/TLS**: Preparado para certificados
- **Rate Limiting**: Protección contra abuso
- **Logs**: Centralizados en volúmenes Docker

### Gestión de Dependencias
- **npm**: Package manager principal
- **Scripts**: Automatizados en `package.json`
- **Lockfile**: `package-lock.json` para consistencia

### Validación y DTOs
- **Zod**: Versión 3.24.1 para validación de esquemas
- **DTOs**: Definidos en `src/lib/dto/user.dto.ts`
- **Transformación**: Datos validados antes de procesamiento

## Versiones y Compatibilidad

| Tecnología | Versión | Propósito |
|------------|---------|-----------|
| Next.js | 15.1.6 | Framework React full-stack |
| React | 19.x | Librería de UI |
| TypeScript | 5.x | Tipado estático |
| Prisma | 6.4.0 | ORM de base de datos |
| SQLite | 3.x | Base de datos embebida |
| Tailwind CSS | 4.0.0 | Framework CSS |
| Node.js | 18+ | Runtime JavaScript |
| Docker | 20+ | Contenerización |

## Arquitectura General

```
Frontend (Next.js App Router)
    ↓
API Routes (/api/*)
    ↓
Middleware (Auth/JWT)
    ↓
Services Layer (UserService)
    ↓
Database Layer (Prisma + SQLite)
```

## Conclusión

Este stack tecnológico proporciona una base sólida y moderna para el desarrollo de APIs REST con Next.js. La combinación de tecnologías permite desarrollar rápidamente, mantener el código de manera eficiente, y desplegar de forma segura y escalable. Cada herramienta ha sido seleccionada por su madurez, comunidad activa y integración perfecta con el resto del stack.