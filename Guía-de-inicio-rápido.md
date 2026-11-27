# 1. Guía de Inicio Rápido

> **Navegación rápida:** 
* [Flujo de instalación](#flujo-de-instalación)
* [Prerrequisitos](#prerrequisitos)
* [Stack y versiones](#stack-y-versiones-clave-del-repositorio)
* [Instalación local](#instalación-local)
* [Variables de entorno](#configuración-de-archivos-env)
* [Base de datos y seed](#inicialización-de-base-de-datos-migraciones-y-seed)
* [Ejecución y verificación](#comandos-de-inicio-y-verificación)

---

## Flujo de instalación

```mermaid
flowchart LR
    A["1. Prerrequisitos<br/>"] --> B["2. Instalación<br/>"]
    B --> C["3. Entorno<br/>"]
    C --> D["4. Base de Datos<br/>"]
    D --> E["5. Ejecución<br/>"]
    E --> F["6. Verificación<br/>"]
```

---

## Prerrequisitos

Antes de clonar e iniciar el proyecto, verifica que tu entorno cuente con las siguientes herramientas:

| Herramienta | Versión requerida | Notas técnicas |
| :--- | :--- | :--- |
| **Node.js** | `v20.x LTS` | Versión fijada en el pipeline de CI/CD (`actions/setup-node@v4`). |
| **npm** | `v10+` | Gestor de paquetes utilizado mediante `package-lock.json` y `npm ci`. |
| **PostgreSQL** | `v18` *(recomendado)* / `v15+` | Alineado con `postgresql-client-18` del workflow de respaldo. Debe soportar `UUID`, `TIMESTAMPTZ(3)` y triggers `PL/pgSQL`. |
| **Git** | `v2.40+` | Control de versiones del repositorio. |
| **Apache JMeter + JRE** | `5.6.3` *(opcional)* | Requerido únicamente para ejecución local de pruebas de carga. |

---

## Stack y versiones clave del repositorio

| Capa | Carpeta | Tecnologías y versiones exactas (`package.json`) |
| :--- | :---: | :--- |
| **Backend (API REST)** | `./server` | `TypeScript ^6.0.3`, `Node.js 20`, `Express ^5.3.0`, `Prisma ORM` + `@prisma/adapter-pg ^7.10.1`, `pg ^8.23.1`, `Zod ^4.6.7`, `bcrypt ^6.0.0`, `jsonwebtoken ^9.0.3`, `helmet ^8.3.0`, `express-rate-limit ^8.7.1`, `cors ^2.8.6`, `cookie-parser ^1.4.7`, `exceljs ^3.4.0` |
| **Frontend (SPA)** | `./client` | `React ^19.3.1`, `React Router ^8.5.1`, `Vite ^8.3.4`, `TypeScript ^5.8.3`, `Tailwind CSS v4` (`@tailwindcss/vite ^4.3.3`), `Axios ^1.20.0`, `Chart.js ^4.6.1`, `react-chartjs-2 ^5.3.1`, `lucide-react ^1.61.0` |

---

## Instalación local

Ejecuta los siguientes comandos desde tu terminal para clonar el repositorio e instalar las dependencias de ambas capas de forma reproducible:

```bash
# 1. Clonar el repositorio
git clone https://github.com/bellybelly21/stockhub.git

# 2. Instalar dependencias del Backend (ejecuta automáticamente `postinstall: prisma generate`)
cd server
npm ci

# 3. Instalar dependencias del Frontend
cd ../client
npm ci
```

---

## Configuración de archivos `.env`

> [!CAUTION]
> **Seguridad de credenciales:** Nunca versiones los archivos `.env` con credenciales reales en Git. Ambos archivos deben permanecer excluidos en `.gitignore`.

### Backend (`./server/.env`)

```env
PORT=3000
NODE_ENV=development
APP_ENV=local
DATABASE_URL="postgresql://postgres:TU_PASSWORD@localhost:5432/stockhub_dev?schema=public"
JWT_SECRET="reemplaza-con-secreto-criptografico-aleatorio-de-al-menos-64-caracteres"
FRONTEND_URL="http://localhost:5173"

# Opcionales para el script seed.ts (por defecto: admin@stockhub.cl / Admin123456!)
INITIAL_ADMIN_EMAIL="admin@stockhub.cl"
INITIAL_ADMIN_PASSWORD="Admin123456!"
```

### Frontend (`./client/.env`)

```env
VITE_API_URL=http://localhost:3000/api
```

---

## Inicialización de base de datos (Migraciones y Seed)

> [!NOTE]
> **Prisma 7:** El backend utiliza el adaptador nativo `@prisma/adapter-pg` junto al archivo `server/prisma7.config.ts` para gestionar las migraciones y el seed idempotente.

```bash
cd server

# 1. Aplicar las 11 migraciones SQL existentes (incluye CHECK de stock >= 0 y triggers de inmutabilidad)
npx prisma migrate deploy

# 2. Generar el cliente Prisma tipado
npx prisma generate

# 3. Ejecutar el seed idempotente (3 bodegas, 3 usuarios y 8 SKUs de prueba)
npx prisma db seed (si  no te funciona, usa npx ts-node prisma/seed.ts)
```

### Entorno base generado por `prisma/seed.ts`

El script ejecuta inserciones idempotentes vía `upsert` para poblar un entorno funcional de desarrollo y QA:

#### Bodegas iniciales

| Bodega | Ubicación |
| :--- | :--- |
| **Bodega Central** | Casa Matriz - Sector A |
| **Bodega Norte** | Sucursal Norte |
| **Bodega Sur** | Sucursal Sur |

#### Usuarios semilla

| Rol | Correo electrónico | Contraseña | RUT | Bodega asignada |
| :--- | :--- | :--- | :---: | :--- |
| **Administrador** | `admin@stockhub.cl` | `Admin123456!` | `11111111-1` | Bodega Central |
| **Vendedor** | `vendedor@stockhub.cl` | `Vendedor123!` | `22222222-2` | Bodega Central |
| **Bodeguero** | `bodeguero@stockhub.cl` | `Bodeguero123!` | `3333333-1` | Bodega Norte |

#### Catálogo semilla

* **Rango de productos:** `SKU-001` a `SKU-008`
* **Códigos de barras:** `7801234560001` a `7801234560008`
* **Estados incluidos:** `ACTIVO`, `EN_OFERTA` e `INACTIVO`
* **Existencias:** Saldos iniciales distribuidos entre las tres bodegas

---

## Comandos de inicio y verificación

### Arranque en desarrollo

Abre dos terminales independientes para levantar el servidor API y la interfaz web:

```bash
# Terminal 1: Backend en modo desarrollo (escucha en 0.0.0.0:3000)
cd server
npm run dev
```

```bash
# Terminal 2: Frontend en modo desarrollo (Vite en http://localhost:5173)
cd client
npm run dev
```

### Referencia de scripts disponibles

| Entorno / Acción | Carpeta | Comando | Qué ejecuta |
| :--- | :---: | :--- | :--- |
| Desarrollo API | `./server` | `npm run dev` | `ts-node src/index.ts` |
| Compilación API | `./server` | `npm run build` | `prisma generate && tsc` |
| Inicio Producción API | `./server` | `npm run start` | `prisma migrate deploy && node dist/index.js` |
| Desarrollo SPA | `./client` | `npm run dev` | `vite` |
| Compilación SPA | `./client` | `npm run build` | `tsc -b && vite build` |
| Linter SPA | `./client` | `npm run lint` | `eslint .` |
| Previsualización SPA | `./client` | `npm run preview` | `vite preview` |

### Verificación rápida de salud de la API

```bash
curl http://localhost:3000/api/health
```

**Respuesta esperada (`HTTP 200 OK`):**

```json
{
  "status": "ok",
  "timestamp": "2026-..."
}
```