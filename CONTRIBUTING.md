# 🤝 Guía de Contribución

¡Gracias por tu interés en contribuir a Node.js Backend!

## 📋 Tabla de Contenidos

- [Código de Conducta](#código-de-conducta)
- [Setup](#setup)
- [Arquitectura](#arquitectura)
- [Flujo de Trabajo](#flujo-de-trabajo)
- [TypeScript](#typescript)
- [Testing](#testing)
- [Security](#security)

## Código de Conducta

Mantén un ambiente respetuoso y profesional.

## Setup

### Prerequisites

- Node.js 20+
- npm 10+
- TypeScript 5+
- Docker y Docker Compose
- PostgreSQL

### Instalación

```bash
git clone https://github.com/alexkore12/nodejs-backend-20260323.git
cd nodejs-backend-20260323

npm install

cp .env.example .env

npm run dev
```

## Arquitectura

```
src/
├── index.ts                    # Entry point
├── app.ts                      # Express app setup
├── config/                     # Configuration
│   ├── index.ts
│   ├── database.ts
│   └── logger.ts
├── modules/                    # Feature modules
│   ├── users/
│   │   ├── users.controller.ts
│   │   ├── users.service.ts
│   │   ├── users.repository.ts
│   │   ├── users.routes.ts
│   │   ├── users.test.ts
│   │   ├── dto/
│   │   │   ├── create-user.dto.ts
│   │   │   └── update-user.dto.ts
│   │   └── entities/
│   │       └── user.entity.ts
│   └── auth/
├── shared/                     # Shared code
│   ├── middleware/
│   │   ├── auth.middleware.ts
│   │   ├── error.middleware.ts
│   │   └── validate.middleware.ts
│   ├── utils/
│   ├── errors/
│   │   ├── app.error.ts
│   │   └── error-codes.ts
│   └── types/
│       └── index.ts
└── infrastructure/             # External services
    ├── database/
    │   └── prisma/
    ├── cache/
    │   └── redis.ts
    └── queue/
```

## Flujo de Trabajo

### Commits

```
feat(users): agregar CRUD completo
fix(auth): corregir validación de JWT
docs(api): actualizar endpoint docs
style: formatear código
refactor(users): mover lógica a service
test(users): agregar tests unitarios
chore(deps): actualizar dependencias
security: agregar sanitización de input
```

## TypeScript

### Interfaces y Types

```typescript
// types/index.ts
export interface User {
  id: string;
  email: string;
  name: string;
  role: UserRole;
  createdAt: Date;
  updatedAt: Date;
}

export enum UserRole {
  ADMIN = 'ADMIN',
  USER = 'USER',
  GUEST = 'GUEST'
}

export type CreateUserDTO = Pick<User, 'email' | 'name'> & {
  password: string;
};

export type UpdateUserDTO = Partial<CreateUserDTO>;
```

### DTOs con Zod

```typescript
// modules/users/dto/create-user.dto.ts
import { z } from 'zod';

export const CreateUserSchema = z.object({
  name: z.string().min(2).max(100),
  email: z.string().email(),
  password: z.string().min(8).regex(/[A-Z]/).regex(/[0-9]/),
  role: z.nativeEnum(UserRole).optional()
});

export type CreateUserInput = z.infer<typeof CreateUserSchema>;
```

### Repository Pattern

```typescript
// modules/users/users.repository.ts
import { PrismaClient } from '@prisma/client';
import { User, CreateUserDTO } from '../types';
import { AppError } from '../../shared/errors';

export class UsersRepository {
  constructor(private prisma: PrismaClient) {}

  async findAll(): Promise<User[]> {
    return this.prisma.user.findMany({
      where: { deletedAt: null }
    });
  }

  async findById(id: string): Promise<User | null> {
    return this.prisma.user.findUnique({
      where: { id }
    });
  }

  async findByEmail(email: string): Promise<User | null> {
    return this.prisma.user.findUnique({
      where: { email }
    });
  }

  async create(dto: CreateUserDTO): Promise<User> {
    const user = await this.prisma.user.create({
      data: dto
    });
    return user;
  }

  async delete(id: string): Promise<void> {
    await this.prisma.user.update({
      where: { id },
      data: { deletedAt: new Date() }
    });
  }
}
```

### Service Layer

```typescript
// modules/users/users.service.ts
import { UsersRepository } from './users.repository';
import { CreateUserDTO, UpdateUserDTO, User } from './types';
import { AppError } from '../../shared/errors';

export class UsersService {
  constructor(private repository: UsersRepository) {}

  async getAll(): Promise<User[]> {
    return this.repository.findAll();
  }

  async getById(id: string): Promise<User> {
    const user = await this.repository.findById(id);
    if (!user) {
      throw new AppError('User not found', 404, 'USER_NOT_FOUND');
    }
    return user;
  }

  async create(dto: CreateUserDTO): Promise<User> {
    const existing = await this.repository.findByEmail(dto.email);
    if (existing) {
      throw new AppError('Email already in use', 400, 'EMAIL_EXISTS');
    }
    return this.repository.create(dto);
  }

  async update(id: string, dto: UpdateUserDTO): Promise<User> {
    await this.getById(id); // Verify exists
    return this.repository.update(id, dto);
  }

  async delete(id: string): Promise<void> {
    await this.getById(id);
    return this.repository.delete(id);
  }
}
```

## Testing

```bash
# Tests con coverage
npm test

# Coverage HTML
npm run test:coverage

# Watch mode
npm run test:watch

# Tests específicos
npm test -- --grep "UsersService"
```

### Tests Unitarios

```typescript
// modules/users/users.service.test.ts
import { UsersService } from './users.service';
import { UsersRepository } from './users.repository';
import { AppError } from '../../shared/errors';

describe('UsersService', () => {
  let service: UsersService;
  let repository: jest.Mocked<UsersRepository>;

  beforeEach(() => {
    repository = {
      findAll: jest.fn(),
      findById: jest.fn(),
      create: jest.fn(),
      update: jest.fn(),
      delete: jest.fn()
    } as any;
    service = new UsersService(repository);
  });

  describe('getById', () => {
    it('should return user when found', async () => {
      const mockUser = { id: '1', name: 'Test', email: 'test@test.com' };
      repository.findById.mockResolvedValue(mockUser);

      const result = await service.getById('1');
      expect(result).toEqual(mockUser);
    });

    it('should throw AppError when not found', async () => {
      repository.findById.mockResolvedValue(null);

      await expect(service.getById('999')).rejects.toThrow(AppError);
    });
  });
});
```

## Security

### Validación con Zod

```typescript
import { z } from 'zod';

export const LoginSchema = z.object({
  email: z.string().email(),
  password: z.string().min(1)
});

export const CreateUserSchema = z.object({
  name: z.string().min(2, 'Name too short').max(100),
  email: z.string().email('Invalid email'),
  password: z
    .string()
    .min(8, 'Password must be at least 8 characters')
    .regex(/[A-Z]/, 'Must contain uppercase')
    .regex(/[0-9]/, 'Must contain number')
});
```

## 📧 Contacto

Issues: https://github.com/alexkore12/nodejs-backend-20260323/issues

---

¡Gracias por contribuir! 🙏
