# Resultados de Pruebas de Rendimiento (JMeter)

Historial de ejecuciones de carga y estrés sobre **StockHub Backend (QA)** correspondientes al ciclo **18/11/2026 – 18/12/2026**.

## Resumen histórico

| Fecha | ID Prueba | Tipo | Endpoint(s) | Usuarios | P95 | Error % | Estado |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| 18/11/2026 | **Prueba 1** | Load Test (Básica) | `GET /api/health` | 25 | 193.70 ms | 0.00% | ✅ Completada |
| 19/11/2026 | **Prueba 2** | Load Test (Duplicada) | `GET /api/health` | 25 | 279.40 ms | 0.00% | ✅ Completada |
| 19/11/2026 | **Prueba 3** | Load, Stress & Security (Suite) | Múltiples (POS, Stock, Auth, Seguridad) | 42 (Totales) | > 11,000 ms (Picos) | ⚠️ Errores 500 | ❌ Fallida (Cuellos de botella) |
| 19/11/2026 | **Prueba 4** | Load, Stress & Security (Suite) | Múltiples (POS, Stock, Auth, Seguridad) | 42 (Totales) | > 13,200 ms (Picos) | ⚠️ Errores 500 y 400 | ❌ Fallida (Cuellos de botella y validación) |

<br/>

## ¿Cómo correr una prueba de Jmeter?
1. **Preparar el test (VS Code):** Define qué flujo vas a probar, guarda el `.jmx` en `tests/performance/` y asegúrate de usar & en las URLs.
2. **Configurar CI/CD:** Si añadiste variables `${__P(VAR)}` al `.jmx`, agrégalas como `-JVAR=${{ secrets.SECRET }}` en `.github/workflows/load-testing.yml`.
3. **Ejecutar en QA:** Haz commit en tu rama, después abre un PR hacia main. En GitHub Actions, espera a que termine el despliegue y corra Load Testing (JMeter QA).
4. **Ver resultados en local:**
* Descarga y descomprime el ZIP en la sección Artifacts del workflow.
* Abre `html-report/index.html` en tu navegador para ver los gráficos, o abre CMD en tu carpeta `...\apache-jmeter-5.6.3\bin`, ejecuta `jmeter.bat`, y carga `results.jtl` en un Listener (View Results Tree o Aggregate Report).
5. Validar antes del Merge: Confirma 0% de error en flujos normales, códigos 401/413/429 correctos en seguridad y cero errores 500/502. Si todo cumple, haz merge del PR.

<br/>

## Pruebas Jmeter ejecutadas

<details>
<summary>
<strong>
Prueba 1 – Load test básico (18/11/2026) | ✅ 0.00% Error | P95: 193.70 ms
</strong>
</summary>

Se realizó una prueba de carga básica enviando 125 peticiones HTTP GET al endpoint /api/health del servidor en Railway stockhub backend env QA.

| Parámetro | Valor Configurado |
| :--- | :--- |
| **Servicio / Entorno** | StockHub Backend – QA (Railway) |
| **Endpoint evaluado** | `HTTPS GET /api/health` (Puerto 443, `QA_API_HOST`) |
| **Fecha y hora** | 18/11/2026 (17:29 – 17:30) |
| **Carga de usuarios** | 25 usuarios concurrentes (`num_threads: 25`) |
| **Rampa e iteraciones** | 10s ramp-up (`ramp_time: 10`) × 5 loops (`loops: 5`) = **125 peticiones** |
| **Validación / Aserciones** | Sin aserciones configuradas (acción ante error: `continue`) |

---

| Endpoint | Muestras | Errores | Promedio | Mín / Máx | P95 | P99 | Throughput | Apdex |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `GET /api/health` | 125 | 0 (0.00%) | 127.09 ms | 96 / 691 ms | 193.70 ms | 605.46 ms | 12.36 req/s | 0.996 |

---
<img width="1500" alt="image" src="https://github.com/user-attachments/assets/f25c8a6f-bc91-44ab-abd6-cbe4e3d7712f" />

---

* **Estabilidad:** El servicio soportó los 25 usuarios concurrentes sin errores de red ni códigos HTTP 4xx/5xx, manteniendo el **95 % de las respuestas por debajo de 194 ms** (Apdex `0.996`).
* **Alcance de la validación:** El plan no incluye aserciones explícitas (`Response Assertion` o `Duration Assertion`). El estado en verde del workflow confirma que la ejecución finalizó correctamente sin caídas ni timeouts, pero no valida el contenido del payload devuelto.


Link del artifact: [[https://github.com/bellybelly21/stockhub/actions/runs/44391530134/artifacts/14467459845]]
</details>

<details>
<summary>
<strong>
Prueba 2 – Load test básico / Repetibilidad (19/11/2026) | ✅ 0.00% Error | P95: 279.40 ms
</strong>
</summary>

Segunda ejecución de control sobre el endpoint `/api/health` en el entorno QA de Railway para verificar la estabilidad y repetibilidad de los tiempos de respuesta bajo la misma carga concurrente.

| Parámetro | Valor Configurado |
| :--- | :--- |
| **Servicio / Entorno** | StockHub Backend – QA (Railway) |
| **Endpoint evaluado** | `HTTPS GET /api/health` (Puerto 443, `QA_API_HOST`) |
| **Fecha y hora** | 19/11/2026 (14:21) |
| **Carga de usuarios** | 25 usuarios concurrentes (`num_threads: 25`) |
| **Rampa e iteraciones** | 10s ramp-up (`ramp_time: 10`) × 5 loops (`loops: 5`) = **125 peticiones** |
| **Validación / Aserciones** | Sin aserciones configuradas (acción ante error: `continue`) |

---

| Endpoint | Muestras | Errores | Promedio | Mín / Máx | P95 | P99 | Throughput | Apdex |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `GET /api/health` | 125 | 0 (0.00%) | 171.26 ms | 117 / 1315 ms | 279.40 ms | 1225.30 ms | 12.25 req/s | 0.988 |

---

<img width="1500" alt="image" src="https://github.com/user-attachments/assets/594b041d-f38f-4286-b6ea-7de28b2640fb" />

---

- **Repetibilidad y estabilidad:** Se confirma **0.00% de errores** y un throughput constante (`12.25 req/s` frente a `12.36 req/s` en la Prueba 1), manteniendo un índice Apdex excelente (`0.988`).
- **Comportamiento de latencia (cola P99):** Aunque la mediana se mantuvo en `121 ms`, se observó un pico aislado de `1315 ms` en el percentil `99.20`, comportamiento esperado en contenedores compartidos en la nube (calentamiento de conexiones o latencia de red puntual).
- **Siguiente paso:** Con la línea base de infraestructura validada en dos corridas consecutivas, la **Prueba 3** ejecutará la suite completa multi-escenario (Flujo POS, Concurrencia de Stock, Consultas Pesadas y Seguridad).

Link del artifact: [[https://github.com/bellybelly21/stockhub/actions/runs/44574642806/artifacts/14557710133]]
</details>

<details>
<summary>
<strong>
Prueba 3 – Carga, concurrencia y seguridad (19/11/2026) | ❌ Fallida | Picos de latencia: > 11.3s
</strong>
</summary>

Tercera ejecución, esta vez utilizando la suite completa de JMeter contra el entorno QA de Railway. El objetivo fue validar flujos de negocio completos (POS), someter la base de datos a condiciones de carrera (concurrencia), probar consultas pesadas y validar las defensas de seguridad.

| Parámetro | Valor Configurado |
| :--- | :--- |
| **Servicio / Entorno** | StockHub Backend – QA (Railway) |
| **Endpoints evaluados** | `Flujo POS`, `Movimientos Bodega`, `Consultas Paginadas`, `Filtros Stock`, `Autenticación` |
| **Fecha y hora** | 19/11/2026 (15:15) |
| **Carga de usuarios** | 42 hilos distribuidos (1 Setup, 15 POS, 15 Concurrencia, 10 Consultas, 1 Seguridad) |
| **Rampa e iteraciones** | Loops escalonados según el grupo de pruebas. |
| **Validación / Aserciones** | Códigos HTTP específicos (200, 201, 400, 401, 413, 429) y validación de payload (`"success":true`). |

---

**Desglose de resultados por fase**

| Grupo de Prueba | Objetivo | Rendimiento Promedio | Estado / Errores | Observaciones |
| :--- | :--- | :---: | :---: | :--- |
| **0. Setup QA** | Preparar sesión y stock inicial | 372 – 1677 ms | ✅ 0.00% | Flujo inicial exitoso. |
| **1. Flujo POS** | Lecturas (Login, Catálogos, Búsquedas) | 300 – 700 ms | ✅ 0.00% | Lecturas estables y rápidas. |
| **1. Flujo POS (Escritura)** | `POST /api/sales` e Idempotencia | **> 10,000 ms** | ❌ Errores `500` | Las ventas fallaron por timeout (hasta 11.1s). La idempotencia resolvió rápido (280-700ms). |
| **2. Race Condition** | `FOR UPDATE` y `POST /api/movements` | **> 11,300 ms** | ❌ Errores `500` | Colapso total bajo presión concurrente sobre las mismas filas de stock. |
| **3. Consultas Pesadas** | Paginación y múltiples filtros `GET` | 280 – 500 ms | ✅ 0.00% | Base de datos soporta lecturas complejas sin degradación de servicio. |
| **4. Seguridad** | Rate Limit, Payload Gigante, Auth | 145 – 330 ms | ✅ 0.00% | Bloqueos defensivos (`401`, `413`, `429`) actuaron perfectamente. |

---

<img width="1500" alt="image" src="https://github.com/user-attachments/assets/50ac9749-580d-4b83-830f-23d74ab231d0" />

---

**Análisis de resultados y causa raíz**

- **Estabilidad en lecturas y seguridad:** El sistema es altamente robusto para operaciones de lectura (`GET`) y validaciones de seguridad. Los filtros de payload y fuerza bruta (Rate Limit) detuvieron ataques en un promedio de `200 ms`.
- **Fallo crítico en transacciones de escritura:** Se detectó un cuello de botella severo al intentar escribir datos concurrentes (`POST /api/sales` y `POST /api/movements`).
  - **Deadlocks / Lock Timeout:** El uso de bloqueos pesados (`FOR UPDATE`) provocó que múltiples peticiones compitieran por la misma fila de inventario, generando tiempos de espera extremos (hasta `11,399 ms`).
  - **Exhaustión de conexiones:** Estos tiempos de espera prolongados probablemente saturaron el *Connection Pool* de la aplicación, derivando en excepciones no controladas en el servidor y devolviendo múltiples **Errores HTTP 500**.
  
**Oportunidades de mejora y siguientes pasos**

1. **Reescribir estrategia de concurrencia:** Evaluar la migración de *Pessimistic Locking* (`FOR UPDATE`) a *Optimistic Locking* (campo `version` en BD) para evitar deadlocks de 11 segundos.
2. **Manejo de Excepciones (Try/Catch):** Interceptar las fallas de la base de datos y mapearlas a códigos HTTP amigables (ej. `409 Conflict` o `400 Bad Request`) para evitar exponer un `500 Internal Server Error`.
3. **Optimizar Timeouts (Fail-Fast):** Reducir el timeout de la base de datos a `2-3 segundos`. Es preferible rechazar la transacción rápidamente que mantener conexiones colgadas que boten el servidor entero.
4. **Auditar Idempotencia:** Revisar por qué el reintento de venta devolvió éxito en `~300 ms` a pesar de que el primer intento falló por timeout.

Link del artifact: [[https://github.com/bellybelly21/stockhub/actions/runs/44585813845/artifacts/14559438966]]
</details>

<details>
<summary>
<strong>
Prueba 4 – Carga, concurrencia y seguridad (20/11/2026) | ❌ Fallida | Picos de latencia: > 13.2s
</strong>
</summary>

Cuarta ejecución utilizando la suite completa de JMeter contra el entorno QA de Railway. El objetivo fue validar flujos de negocio completos (POS), someter la base de datos a condiciones de carrera (concurrencia), probar consultas pesadas y validar las defensas de seguridad y tamaño de carga útil.

| Parámetro | Valor Configurado |
| :--- | :--- |
| **Servicio / Entorno** | StockHub Backend – QA (`stockhub-qa.up.railway.app`) |
| **Endpoints evaluados** | `/api/auth/login`, `/api/products`, `/api/movements`, `/api/sales`, `/api/stock/global`, `/api/users` |
| **Fecha y hora** | 20/11/2026 (Ejecución secuencial por grupos: `serialize_threadgroups=true`) |
| **Carga de usuarios** | 42 hilos distribuidos (1 Setup, 15 POS, 15 Concurrencia, 10 Consultas, 1 Seguridad) |
| **Rampa e iteraciones** | Setup (1x1), POS (15 hilos / 5s ramp / 3 loops), Concurrencia (15 hilos / 0s ramp / 2 loops), Consultas (10 hilos / 2s ramp / 3 loops), Seguridad (1 hilo / 1 loop). |
| **Validación / Aserciones** | Códigos HTTP (`200`, `201`, `400`, `401`, `413`, `429`) y payload (`"success":true`). |

---

**Desglose de resultados por fase**

| Grupo de Prueba | Objetivo | Rendimiento Promedio (Rango) | Estado / Errores | Observaciones |
| :--- | :--- | :---: | :---: | :--- |
| **0. Setup QA** | Login Admin, extracción de IDs y carga de 500 uds | 563 – 1800 ms | ✅ 0.00% | Preparación exitosa. El login inicial absorbió el *cold start* de conexión (981 ms). |
| **1. Flujo POS (Lecturas)** | Login Cajero, Catálogo y Búsqueda Rápida | 345 – 1301 ms | ✅ 0.00% | Lecturas estables en su mayoría (400-800 ms), con leve degradación puntual (> 1s) cuando coincidían con escrituras. |
| **1. Flujo POS (Escritura)** | `POST /api/sales` e Idempotencia | 992 – **13,250 ms** | ❌ **13.33% Error** (6 de 45 ventas `500`) | Picos de hasta 13.25s. Tras fallar con `500`, el reintento de idempotencia (`1.5`) respondió `201 Created` en 344–5224 ms. |
| **2. Race Condition** | Venta concurrente (`FOR UPDATE`) y Movimientos | 552 – **11,112 ms** | ❌ **16.67% Error** (10 de 60 `500`) | 6 errores `500` en ventas (`2.1`) y 4 errores `500` en movimientos (`2.2`) bajo ráfaga simultánea (`ramp_time=0`). |
| **3. Consultas Pesadas** | Inventario Global (filtros) y Paginación (`page=50`) | 344 – 483 ms | ✅ 0.00% | Rendimiento óptimo y sin degradación bajo 10 hilos concurrentes. |
| **4. Seguridad** | JWT inválido, Payload >10KB y Rate Limit Login | 165 – 418 ms | ⚠️ **1 Fallo de Aserción** | JWT (`401`) y Rate Limit (`429`) funcionaron, pero el Payload >10KB devolvió `400 Bad Request` en lugar de `413`. |

---

<img width="1500" alt="image" src="https://github.com/user-attachments/assets/73fe76b8-9953-4d67-bbb8-ae4cb33fcbd2" />


---

**Auditoría Técnica del Script JMeter (Diseño y Sesgos)**

- **Sesgo de contención artificial (Hotspot único):** En `0.2 GET Catalogo`, el script extrae **un único** `PRODUCT_ID` (`match_numbers=1`) y todos los 30 hilos de los grupos 1 y 2 operan simultáneamente sobre esa misma fila en la base de datos. Esto estresa el bloqueo a nivel de fila (*row-level lock*), pero no refleja tráfico POS distribuido real.
- **Ausencia de *Think Time* (Timers):** No existen `Constant Timer` o `Uniform Random Timer` entre peticiones. Un cajero real tarda segundos entre buscar un producto y cobrar; al omitir pausas, 15 hilos generan una presión de transacciones por segundo (TPS) equivalente a decenas de cajas reales.
- **Contaminación de métricas por reintento forzado (`1.5`):** El paso `1.5 POST Idempotencia` se ejecuta inmediatamente después de cada venta sin condicionales. Cuando la venta original (`1.4`) falla por *timeout* (`500` tras 6.6s–13.2s), el reintento (`1.5`) vuelve a ejecutar la creación desde cero (tardando hasta 5.2s en el hilo `1-9`) en lugar de leer una respuesta cacheada, inflando las métricas.
- **Falso negativo en reportes agregados de Seguridad:** JMeter marca con `success=false` todas las peticiones que devuelven códigos HTTP `4xx` (`401` y `429`) a pesar de que las `ResponseAssertion` las validan como correctas. Esto ocurre porque en los *Samplers* de seguridad no está marcada la opción **"Ignore Status"**.

---

**Análisis de resultados y causa raíz**

- **Colapso por contención de bloqueos (`FOR UPDATE`):** En el Grupo 2 (`ramp_time=0`), 15 hilos impactaron exactamente al mismo milisegundo (`1795119414555` - `14571`) contra la misma fila de stock. La cola de espera por el bloqueo pesimista escaló linealmente desde `1.4s` hasta superar el *lock timeout* o el *connection pool timeout* del servidor (~6s–13s), provocando excepciones no controladas (`500 Internal Server Error`).
- **Impacto de la ausencia de *Fail-Fast* en el Pool de Conexiones:** Mientras los hilos esperan el bloqueo de base de datos durante 8 a 13 segundos, mantienen ocupadas las conexiones del pool de Node/Java/Python y de PostgreSQL/MySQL en Railway, provocando que peticiones vecinas (como los movimientos de bodega `2.2`) también caigan en cascada con error `500`.
- **Discrepancia en el filtro de tamaño de Payload (`400` vs `413`):** En la prueba `4.2`, el servidor recibió un payload de `13,056 bytes` (`garbage` de 12.5 KB + array `items: []` vacío). El framework (probablemente validación de esquema DTO/Joi/Zod) validó primero que `items` estaba vacío y devolvió `400 Bad Request` antes de que el middleware de límite de cuerpo (`body-parser` / Nginx / Envoy) rechazara la petición con `413 Payload Too Large`.

---

**Oportunidades de mejora y siguientes pasos**

1. **Ajustar el script de JMeter (Eliminación de sesgos):**
   - Marcar **"Ignore Status"** en las *Response Assertions* del Grupo 4 para que los códigos `401` y `429` esperados se reporten como `success=true` en el dashboard HTML.
   - Utilizar `match_numbers=0` (aleatorio) al extraer productos en `0.2` para el **Grupo 1 (POS)**, dejando el producto único exclusivo para el **Grupo 2 (Race Condition)**.
   - Agregar un `Uniform Random Timer` (ej. 500ms–1500ms) en el Grupo 1 para simular tiempos humanos de operación en caja.
   - En la prueba `4.2` (Payload Gigante), enviar un `item` válido acompañado de un campo extra gigante para asegurar que supere la validación de esquema y pruebe realmente el límite de tamaño HTTP (`413`).
2. **Optimización de Backend y Base de Datos:**
   - **Migrar a *Optimistic Locking* o actualizaciones atómicas:** Reemplazar `SELECT ... FOR UPDATE` por un `UPDATE products SET stock = stock - :qty WHERE id = :id AND stock >= :qty` (operación atómica sin bloqueo de lectura previo) o control de versión optimista con reintentos cortos.
   - **Configurar *Fail-Fast* y manejo de excepciones:** Reducir el `lock_timeout` de la base de datos a `2000 ms` y capturar los errores de concurrencia/timeout en el backend para responder `409 Conflict` o `503 Service Unavailable` con cabecera `Retry-After`, evitando errores `500` genéricos.

Link del artifact: [[https://github.com/bellybelly21/stockhub/actions/runs/44585813845/artifacts/14559438966]]
</details>