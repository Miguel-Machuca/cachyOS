# Guía de Estudio: Sistema Credit Suisse
## Documentación Completa para Entender y Explicar el Sistema

---

## 🎯 **RESUMEN EJECUTIVO**

Este sistema es una aplicación completa de gestión de solicitudes de tarjetas de crédito con:
- **Frontend**: Aplicación web moderna con Next.js + TypeScript
- **Backend**: API REST con Express.js + TypeScript  
- **Contenedores**: Docker para desarrollo y producción
- **Base de datos**: PostgreSQL (preparado)
- **Cache**: Redis (preparado)
- **Proxy**: Nginx (producción)

---

## 🏗️ **ARQUITECTURA DEL SISTEMA**

### **Diagrama de Componentes**
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   FRONTEND      │    │    BACKEND      │    │   DATABASES     │
│   (Next.js)     │◄──►│   (Express)     │◄──►│ PostgreSQL+Redis│
│   Puerto 3000   │    │   Puerto 3001   │    │   Puerto 5432   │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
                    ┌─────────────────┐
                    │     NGINX       │
                    │   Puerto 80/443 │
                    └─────────────────┘
```

### **Servicios en Docker Compose**
- **frontend**: Aplicación Next.js (puerto 3000)
- **backend**: API Express (puerto 3001)  
- **backend-dev**: API desarrollo (puerto 3002)
- **postgres**: Base de datos (puerto 5432)
- **redis**: Cache (puerto 6379)
- **nginx**: Proxy reverso (puertos 80/443)

---

## 🎨 **FRONTEND (Next.js 14)**

### **Tecnologías Utilizadas**
- **Next.js 14.0.4**: Framework React con App Router
- **TypeScript 5.3.3**: Tipado estático
- **Tailwind CSS 3.3.6**: Framework CSS utilitario
- **Radix UI**: Componentes accesibles

### **Estructura del Frontend**
```
frontend/
├── app/                    # App Router (Next.js 14)
│   ├── globals.css         # Estilos globales
│   ├── layout.tsx          # Layout principal
│   └── page.tsx            # Página de inicio
├── components/             # Componentes React
├── lib/                    # Utilidades
├── package.json            # Dependencias
└── Dockerfile              # Configuración Docker
```


### **Configuración Next.js**
```javascript
// next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {
  experimental: {
    appDir: true,  // Usar App Router
  },
  typescript: {
    ignoreBuildErrors: false,
  },
  output: 'standalone',  // Para Docker
  trailingSlash: true,
  images: {
    unoptimized: true  // Para Docker
  }
}
```

### **Variables de Entorno Frontend**
```bash
# .env.example
NEXT_PUBLIC_API_URL=http://localhost:3001  # URL del backend
```

---

## ⚙️ **BACKEND (Express.js)**

### **Tecnologías Utilizadas**
- **Express.js**: Framework web minimalista
- **TypeScript 5.3.3**: Tipado estático
- **Winston**: Sistema de logging
- **Express-validator**: Validación de datos
- **Helmet**: Seguridad
- **CORS**: Cross-Origin Resource Sharing
- **Rate limiting**: Protección contra spam

### **Estructura del Backend**
```
backend/
├── src/
│   ├── index.ts            # Servidor principal
│   ├── routes/             # Rutas de la API
│   │   └── creditCardRoutes.ts
│   ├── middleware/         # Middleware personalizado
│   │   ├── validation.ts
│   │   └── errorHandler.ts
│   ├── utils/              # Utilidades
│   │   └── logger.ts
│   ├── data/               # Datos mock
│   │   └── mockData.ts
│   └── types/              # Tipos TypeScript
│       └── application.ts
├── package.json
├── tsconfig.json
└── Dockerfile
```

### **Servidor Principal (index.ts)**
```typescript
import express from 'express';
import cors from 'cors';
import helmet from 'helmet';
import rateLimit from 'express-rate-limit';
import creditCardRoutes from './routes/creditCardRoutes';
import { errorHandler } from './middleware/errorHandler';
import { logger } from './utils/logger';

const app = express();
const PORT = process.env.PORT || 3001;

// Middleware de seguridad
app.use(helmet());
app.use(cors({
  origin: process.env.CORS_ORIGIN || 'http://localhost:3000'
}));

// Rate limiting: 100 requests por 15 minutos
app.use(rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 100
}));

app.use(express.json());
app.use(express.urlencoded({ extended: true }));

// Rutas
app.use('/api/credit-card-applications', creditCardRoutes);
app.get('/api/health', (req, res) => {
  res.json({ status: 'OK', timestamp: new Date().toISOString() });
});

// Manejo de errores
app.use(errorHandler);

app.listen(PORT, () => {
  logger.info(`Servidor ejecutándose en puerto ${PORT}`);
});
```

### **Rutas de la API (creditCardRoutes.ts)**

#### **Endpoints Disponibles**

1. **POST /api/credit-card-applications**
   - Crear nueva solicitud
   - Validación completa de datos
   ```typescript
   {
     "applicantName": "Juan Pérez",
     "email": "juan@email.com",
     "annualIncome": 50000,
     "employmentStatus": "employed",
     "creditScore": 750
   }
   ```

2. **GET /api/credit-card-applications**
   - Obtener todas las solicitudes
   - Query parameters para filtros

3. **GET /api/credit-card-applications/approved**
   - Solo solicitudes aprobadas
   - Incluye monto aprobado

4. **PATCH /api/credit-card-applications/:id/status**
   - Actualizar estado (pending, approved, rejected)
   - Solo para administradores

5. **PATCH /api/credit-card-applications/:id/approved-amount**
   - Actualizar monto aprobado
   - Solo para solicitudes aprobadas

#### **Ejemplo de Validación**
```typescript
import { body, param, query } from 'express-validator';

const createApplicationValidation = [
  body('applicantName')
    .isLength({ min: 2, max: 100 })
    .withMessage('Nombre debe tener entre 2 y 100 caracteres'),
  body('email')
    .isEmail()
    .withMessage('Email inválido'),
  body('annualIncome')
    .isNumeric()
    .custom(value => {
      if (value < 0) throw new Error('Ingresos no pueden ser negativos');
      return true;
    })
];
```

### **Sistema de Logging (Winston)**
```typescript
// utils/logger.ts
import winston from 'winston';

export const logger = winston.createLogger({
  level: 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.json()
  ),
  transports: [
    new winston.transports.File({ filename: 'logs/error.log', level: 'error' }),
    new winston.transports.File({ filename: 'logs/combined.log' }),
    new winston.transports.Console({
      format: winston.format.simple()
    })
  ]
});
```

### **Manejo de Errores**
```typescript
// middleware/errorHandler.ts
export const errorHandler = (err: Error, req: Request, res: Response, next: NextFunction) => {
  logger.error('Error capturado:', {
    error: err.message,
    stack: err.stack,
    url: req.url,
    method: req.method
  });

  res.status(500).json({
    error: 'Error interno del servidor',
    message: process.env.NODE_ENV === 'production' ? undefined : err.message
  });
};
```

### **Datos Mock**
```typescript
// data/mockData.ts
export const mockApplications = [
  {
    id: '1',
    applicantName: 'Ana García',
    email: 'ana.garcia@email.com',
    annualIncome: 75000,
    employmentStatus: 'employed',
    creditScore: 800,
    status: 'approved',
    approvedAmount: 10000,
    createdAt: new Date('2024-01-15'),
    updatedAt: new Date('2024-01-20')
  }
  // ... más datos
];
```
----

#### **Desarrollo**
```bash
# Solo backend y frontend desarrollo
docker-compose --profile dev up -d backend-dev frontend-dev

# Ver logs
docker-compose --profile dev logs -f

# Acceso a servicios
# Frontend: http://localhost:3003
# Backend: http://localhost:3002
```

#### **Producción**
```bash
# Todos los servicios
docker-compose up -d

# Con base de datos
docker-compose --profile db up -d

# Con todo incluido
docker-compose --profile dev --profile db up -d
```

#### **Comandos Útiles**
```bash
# Ver logs
docker-compose logs -f [servicio]

# Reiniciar servicio
docker-compose restart [servicio]

# Eliminar todo
docker-compose down -v

# Ver estado
docker-compose ps
```

---

## 🔒 **CONFIGURACIÓN DE GIT**

### **.gitignore (Archivos Excluidos)**

#### **Node.js/Next.js**
```
node_modules/
.next/
out/
build/
dist/
npm-debug.log*
yarn-debug.log*
yarn-error.log*
.pnpm-debug.log*
```

#### **Entornos y Secretos**
```
.env
.env.local
.env.development.local
.env.test.local
.env.production.local
.env.*.local
```

#### **Logs y Datos**
```
logs/
*.log
npm-debug.log*
yarn-debug.log*
yarn-error.log*
lerna-debug.log*
.pnpm-debug.log*
```


#### **IDE y OS**
```
.DS_Store
Thumbs.db
.vscode/
.idea/
*.swp
*.swo
*~

# Windows
Desktop.ini
$RECYCLE.BIN/
```

### **.gitattributes (Configuración de Archivos)**
```gitattributes
# Line endings
* text=auto
*.js text eol=lf
*.jsx text eol=lf
*.ts text eol=lf
*.tsx text eol=lf
*.json text eol=lf
*.css text eol=lf
*.scss text eol=lf
*.md text eol=lf

# Binary files
*.png binary
*.jpg binary
*.jpeg binary
*.gif binary
*.ico binary
*.pdf binary
```

---

## 🔄 **FLUJO DE DESARROLLO**

### **1. Configuración Inicial**
```bash
# Clonar repositorio
git clone [repository-url]
cd credit-suisse-frontend-new

# Configurar Git (si es nuevo)
git config --global user.name "Tu Nombre"
git config --global user.email "tu@email.com"

# Configurar GitHub (PAT o SSH)
git remote set-url origin [repository-url-con-pat-o-ssh]
```

### **2. Desarrollo Local**
```bash
# Opción A: Solo frontend y backend
docker-compose --profile dev up -d

# Opción B: Con base de datos
docker-compose --profile dev --profile db up -d

# Ver logs en tiempo real
docker-compose logs -f
```

### **3. Acceso a Servicios**
- **Frontend Desarrollo**: http://localhost:3003
- **Backend API**: http://localhost:3002/api
- **Health Check**: http://localhost:3002/api/health

### **4. Realizar Cambios**
```bash
# Verificar cambios
git status

# Agregar archivos
git add .

# Commit con mensaje descriptivo
git commit -m "feat: agregar nueva funcionalidad"

# Push al repositorio
git push origin main
```

---

## 🛠️ **PATRONES DE DISEÑO Y CONCEPTOS CLAVE**


**Beneficios:**
- Imágenes más pequeñas
- Mejor seguridad (menos vulnerabilidades)
- Build más rápido en CI/CD

### **2. Middleware de Validación**
```typescript
// Separación de responsabilidades
const createApplicationValidation = [
  body('email').isEmail().withMessage('Email inválido'),
  body('annualIncome').isNumeric().custom(validateIncome)
];

router.post('/', createApplicationValidation, createApplication);
```

**Beneficios:**
- Código reutilizable
- Validación centralizada
- Manejo de errores consistente

### **3. Error Handling Centralizado**
```typescript
// Un punto único para todos los errores
export const errorHandler = (err, req, res, next) => {
  // Log del error
  logger.error('Error:', { error: err.message, stack: err.stack });
  
  // Respuesta estructurada
  res.status(500).json({
    error: 'Error interno del servidor',
    requestId: req.id
  });
};
```

**Beneficios:**
- Consistencia en respuestas
- Logging automático
- Fácil debugging

### **4. Separación de Entornos**
```yaml
# Desarrollo: Hot reload, logs detallados
frontend-dev:
  volumes:
    - .:/app  # Código en tiempo real
  environment:
    - NODE_ENV=development

# Producción: Optimizado, logging mínimo
frontend:
  environment:
    - NODE_ENV=production
```

**Beneficios:**
- Desarrollo más rápido
- Producción más estable
- Configuraciones específicas

---

## 📊 **MONITOREO Y LOGGING**

### **Winston Logger Configuración**
```typescript
// Niveles de log
const levels = {
  error: 0,
  warn: 1,
  info: 2,
  http: 3,
  debug: 4,
};

// Configuración de transporte
const transports = [
  new winston.transports.Console(),
  new winston.transports.File({ filename: 'logs/error.log', level: 'error' }),
  new winston.transports.File({ filename: 'logs/combined.log' })
];
```

### **Health Check Endpoint**
```typescript
app.get('/api/health', (req, res) => {
  res.json({
    status: 'OK',
    timestamp: new Date().toISOString(),
    uptime: process.uptime(),
    memory: process.memoryUsage(),
    version: process.version
  });
});
```

---

## 🔒 **SEGURIDAD IMPLEMENTADA**

### **1. Headers de Seguridad (Helmet)**
```javascript
app.use(helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      styleSrc: ["'self'", "'unsafe-inline'"],
      scriptSrc: ["'self'"]
    }
  }
}));
```

### **2. CORS Configurado**
```typescript
app.use(cors({
  origin: process.env.CORS_ORIGIN || 'http://localhost:3000',
  credentials: true
}));
```

### **3. Rate Limiting**
```typescript
const limiter = rateLimit({
  windowMs: 15 * 60 * 1000,  // 15 minutos
  max: 100,  // máximo 100 requests
  message: 'Demasiadas requests, intenta más tarde'
});
```

### **4. Usuarios No-Root en Docker**
```dockerfile
RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs
USER nextjs
```

---

## 🚀 **CASOS DE USO PRINCIPALES**

### **1. Usuario Completa Solicitud**
```
1. Usuario accede a http://localhost:3000
2. Completa formulario de solicitud
3. Frontend envía POST a /api/credit-card-applications
4. Backend valida datos con express-validator
5. Se guarda en base de datos (mockData por ahora)
6. Se retorna confirmación al usuario
```

### **2. Administrador Revisa Solicitudes**
```
1. Admin accede al panel de administración
2. Frontend hace GET a /api/credit-card-applications
3. Backend retorna lista de solicitudes
4. Admin puede aprobar/rechazar (PATCH requests)
5. Backend actualiza estado y registra log
```

### **3. Desarrollo con Hot Reload**
```
1. Desarrollador modifica código frontend
2. Volumen montado detecta cambios
3. Next.js recompila automáticamente
4. Cambios visibles en http://localhost:3003
5. Sin necesidad de rebuild del contenedor
```

---

## 📋 **CHECKLIST DE VERIFICACIÓN**

### **Para Entender el Sistema**
- [ ] ¿Conozco la arquitectura general?
- [ ] ¿Entiendo qué hace cada servicio?
- [ ] ¿Sé cómo se comunican frontend y backend?
- [ ] ¿Comprendo los patrones de Docker utilizados?
- [ ] ¿Entiendo el sistema de validaciones?
- [ ] ¿Sé cómo funciona el logging?
- [ ] ¿Conozco las medidas de seguridad implementadas?

### **Para Explicar a Otros**
- [ ] Puedo explicar el propósito del sistema
- [ ] Puedo describir cada tecnología utilizada
- [ ] Puedo mostrar el flujo de una solicitud
- [ ] Puedo explicar los beneficios de Docker
- [ ] Puedo demostrar cómo ejecutar el sistema
- [ ] Puedo explicar las decisiones de diseño

---

## 🎓 **CONCEPTOS CLAVE PARA RECORDAR**

1. **Microservicios**: Cada servicio hace una cosa específica
2. **Containerización**: Aislamiento y portabilidad
3. **Hot Reload**: Desarrollo más rápido
4. **Validación**: Datos siempre verificados
5. **Logging**: Problemas más fáciles de encontrar
6. **Separación de ambientes**: Dev vs Producción
7. **Seguridad**: Múltiples capas de protección
8. **Escalabilidad**: Fácil agregar más servicios

---

¡Con esta documentación tendrás todo lo necesario para entender y explicar el sistema completo! 

**¿Te gustaría que profundice en algún aspecto específico o que añada más detalles a alguna sección?**