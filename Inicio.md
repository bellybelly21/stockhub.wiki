# StockHub – Documentación

Bienvenido a la Wiki oficial de **StockHub**. Aquí encontrarás la arquitectura del sistema, diagramas varios, el flujo de despliegue automatizado (CI/CD), la configuración de entornos y los reportes de rendimiento.

---

## Índice

* **[Arquitectura y servicios](/):** Detalle técnico del Backend, Frontend y base de datos.
* **[Diagramas varios](/):** Lista de diagramas que explican un poco la lógica y arquitectura de Stockhub.
* **[Pipelines CI/CD (GitHub Actions)](/):** Funcionamiento de los 3 workflows de despliegue hacia Railway.
* **[Entornos y variables](/):** Configuración de QA y producción, secretos y dominios.
* **[Resultados de pruebas de calidad y testing](/):** Historial de pruebas de carga, estrés y métricas de rendimiento.
* **[Guía de desarrollo local](/):** Pasos para levantar el proyecto en local.

---

## Resumen

El ecosistema de **StockHub** está compuesto por **3 servicios desplegados en Railway**, gestionados a través de **2 entornos aislados** (`QA` y `Producción`):

| Servicio | Rol / Descripción | Tecnología |
| :--- | :--- | :--- |
| **StockHub Frontend** | Interfaz de usuario web | *React / Vite / Typescript* |
| **StockHub Backend** | API REST, lógica de negocio y autenticación | *Node.js / Express / Typescript* |
| **Base de datos Postgres** | Persistencia de datos | *PostgreSQL / Prisma* |

---

## Entornos

| Entorno | Rama Git | Propósito | Health Check |
| :--- | :--- | :--- | :--- |
| **QA (Pruebas)** | `Push` a `main` | Automático vía GitHub Actions → Railway (`env QA`) | Validación funcional, integración y pruebas JMeter
| **Producción** | `Pull Request` (Release) | Aprobación manual + Workflow de despliegue → Railway (`env Prod`) | Entorno estable para usuarios finales |

---

## 🔄 Flujo de Despliegue (GitHub Actions → Railway)

El proyecto cuenta con **3 workflows automatizados** en `.github/workflows/`:

1. **`Deploy App to Railway`:** Despliega los servicios (Frontend, Backend y BD) hacia **QA** tras un `push` a `main`. Una vez validado y aprobado el **PR de promoción**, despliega la aplicación en **Producción**.
2. **`Load Testing (JMeter QA)`:** Se ejecuta automáticamente **después de un despliegue exitoso en QA**. Corre los planes de prueba de Apache JMeter contra `QA_API_HOST` y genera los artefactos/reportes de rendimiento.
3. **`DB Backup Producción (Cronjob 8h)`:** Tarea programada que se ejecuta cada **8 horas** para generar y resguardar copias de seguridad de la base de datos de **Producción**.
