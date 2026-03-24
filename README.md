# 🖥️ Node.js Backend 2026

> Backend robusto y escalable con Node.js 20+, configuración lista para producción con TypeScript, testing completo y CI/CD integrado.

[![Node.js](https://img.shields.io/badge/Node.js-20+-green.svg)](https://nodejs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue.svg)](https://www.typescriptlang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Docker](https://img.shields.io/badge/Docker-Ready-blue.svg)](https://docker.com)
[![Security: Grype](https://img.shields.io/badge/Security-Grype-orange.svg)](.grype.yaml)
[![CI/CD](https://img.shields.io/badge/GitHub%20Actions-Auto-blue.svg)](.github/workflows/)

## 📋 Descripción

Backend empresarial construido con Node.js y TypeScript, siguiendo las mejores prácticas de la industria con arquitectura limpia, tests exhaustivos y despliegues automatizados.

## ✨ Características

- ⚡ **Node.js 20+** - Runtime moderno con soporte ES Modules
- 📦 **TypeScript 5** - Tipado estático opcional
- 🏗️ **Arquitectura Limpia** - Separación clara de capas
- 🔒 **Seguridad** - Helmet, JWT, Rate Limiting, validación Zod
- 📊 **Logging** - Winston con correlación de IDs
- ✅ **Testing** - Jest con coverage >80%
- 🐳 **Docker** - Multi-stage builds optimizados
- 🔍 **Security Scanning** - Grype en cada commit
- 📈 **CI/CD** - GitHub Actions completo
- 🗄️ **Database** - Prisma ORM con migrations
- 📝 **API Documentation** - OpenAPI/Swagger
- 🔄 **Environment Config** - dotenv con validación

## 🚀 Inicio Rápido

### Prerequisites

- Node.js 20+
- npm 10+
- Docker y Docker Compose (para desarrollo local)

### Instalación

```bash
# Clonar repositorio
git clone https://github.com/alexkore12/nodejs-backend-20260323.git
cd nodejs-backend-20260323

# Instalar dependencias
npm install

# Configurar variables de entorno
cp .env.example .env
# Editar .env con tu configuración

# Ejecutar en desarrollo
npm run dev

# Build y producción
npm run build && npm start
```

### Docker Compose

```bash
# Iniciar todos los servicios
docker-compose up -d

# Ver logs
docker-compose logs -f app

# Detener
docker-compose down
```

## 📁 Estructura del Proyecto

```
nodejs-backend-20260323/
├── src/
│   ├── index.ts              # Entry point
│   ├── app.ts                # Configuración Express
│   ├── config/               # Configuraciones
│   │   ├── index.ts
│   │   ├── database.ts
│   │   └── logger.ts
│   ├── modules/              # Funcionalidades por dominio
│   │   ├── users/
│   │   │   ├── users.controller.ts
│   │   │   ├── users.service.ts
│   │   │   ├── users.repository.ts
│   │   │   ├── users.routes.ts
│   │   │   └── users.test.ts
│   │   ├── auth/
│   │   └── products/
│   ├── shared/               # Código compartido
│   │   ├── middleware/
│   │   ├── utils/
│   │   ├── errors/
│   │   └── types/
│   └── infrastructure/       # Integraciones externas
│       ├── database/
│       ├── cache/
│       └── queue/
├── prisma/
│   ├── schema.prisma
│   └── migrations/
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── cd.yml
├── .env.example
├── .grype.yaml
├── docker-compose.yml
├── Dockerfile
├── Makefile
├── SECURITY.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── LICENSE
└── README.md
```

## 🏗️ Arquitectura

```
┌─────────────────────────────────────────────────────────────┐
│                      CLIENT REQUEST                         │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    PRESENTATION LAYER                        │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │   Routes    │  │ Controllers │  │     Middleware      │ │
│  └─────────────┘  └─────────────┘  └─────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    APPLICATION LAYER                        │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │  Services   │  │    DTOs     │  │   Use Cases/Flows   │ │
│  └─────────────┘  └─────────────┘  └─────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      DOMAIN LAYER                            │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │   Entities   │  │ Interfaces  │  │   Domain Services   │ │
│  └─────────────┘  └─────────────┘  └─────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                 INFRASTRUCTURE LAYER                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │ Repository  │  │    Cache    │  │   External APIs     │ │
│  │  (Prisma)   │  │   (Redis)   │  │                     │ │
│  └─────────────┘  └─────────────┘  └─────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

## 🔧 Configuración

### Variables de Entorno

```bash
# Server
NODE_ENV=development
PORT=3000
API_PREFIX=/api/v1

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/mydb

# Redis
REDIS_URL=redis://localhost:6379

# JWT
JWT_SECRET=your-super-secret-key
JWT_EXPIRES_IN=7d
JWT_REFRESH_EXPIRES_IN=30d

# Security
BCRYPT_ROUNDS=12
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100

# Logging
LOG_LEVEL=info
LOG_FORMAT=json
```

## 🧪 Testing

```bash
# Todos los tests
npm test

# Coverage
npm run test:coverage

# Watch mode
npm run test:watch

# Tests específicos
npm test -- --grep "users"
```

### Coverage Target

```
------------------------|---------|----------|---------|---------|
File                    | % Stmts | % Branch | % Funcs | % Lines |
------------------------|---------|----------|---------|---------|
src/modules/users/...   |   95.00 |    85.00 |  100.00 |   95.00 |
src/shared/middleware/..|   90.00 |    80.00 |   90.00 |   90.00 |
------------------------|---------|----------|---------|---------|
All files               |   85.00 |    78.00 |   88.00 |   85.00 |
```

## 📦 API Endpoints

### Health

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/health` | Health check básico |
| GET | `/health/ready` | Readiness probe |
| GET | `/health/live` | Liveness probe |

### Autenticación

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | `/api/v1/auth/register` | Registro |
| POST | `/api/v1/auth/login` | Login |
| POST | `/api/v1/auth/refresh` | Refresh token |
| POST | `/api/v1/auth/logout` | Logout |

### Usuarios

| Método | Endpoint | Descripción | Auth |
|--------|----------|-------------|------|
| GET | `/api/v1/users` | Listar usuarios | Admin |
| GET | `/api/v1/users/:id` | Obtener usuario | User |
| PUT | `/api/v1/users/:id` | Actualizar | User |
| DELETE | `/api/v1/users/:id` | Eliminar | Admin |

## 🐳 Docker

```bash
# Desarrollo
docker-compose up -d

# Build producción
docker build --target production -t backend:prod .

# Ejecutar producción
docker run -p 3000:3000 --env-file .env backend:prod
```

## 🔍 Security Scanning

```bash
# Escanear imagen
grype nodejs-backend-20260323:latest

# Con threshold
grype nodejs-backend-20260323:latest --fail-on critical

# Escaneo de dependencias
npm audit
```

## 📈 CI/CD Pipeline

```
┌──────────┐    ┌────────┐    ┌────────┐    ┌─────────┐
│  Lint    │───▶│ Test   │───▶│ Build  │───▶│ Security│
└──────────┘    └────────┘    └────────┘    └─────────┘
                                                   │
                                                   ▼
┌──────────┐    ┌────────┐    ┌────────┐    ┌─────────┐
│ Deploy   │◀───│ Notify │◀───│ Push   │◀───│ Scan    │
└──────────┘    └────────┘    └────────┘    └─────────┘
```

## 🤝 Contribuir

1. Fork → Branch → Commit → PR
2. Seguir TypeScript style guide
3. Mantener coverage >80%
4. Actualizar documentación

## 📄 Licencia

MIT - ver [LICENSE](LICENSE)

## 🔗 Recursos

- [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
