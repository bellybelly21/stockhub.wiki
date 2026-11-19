# Resultados de Pruebas de Rendimiento (JMeter)

Historial de ejecuciones de carga y estrés sobre **StockHub Backend (QA)** correspondientes al ciclo **18/11/2026 – 18/12/2026**.

## Resumen histórico

| Fecha | ID Prueba | Tipo | Endpoint(s) | Usuarios | P95 | Error % | Estado |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| 18/11/2026 | **Prueba 1** | Load Test (Básica) | `GET /api/health` | 25 | 193.70 ms | 0.00% | ✅ Completada |
| 19/11/2026 | **Prueba 2** | Load Test (Duplicada) | `GET /api/health` | 25 | 279.40 ms | 0.00% | ✅ Completada |
| 19/11/2026 | **Prueba 3** | Load, Stress & Security (Suite) | Múltiples (POS, Stock, Auth, Seguridad) | 42 (Totales) | > 11,000 ms (Picos) | ⚠️ Errores 500 | ❌ Fallida (Cuellos de botella) |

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

### Desglose de resultados por fase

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

### Análisis de resultados y causa raíz

- **Estabilidad en lecturas y seguridad:** El sistema es altamente robusto para operaciones de lectura (`GET`) y validaciones de seguridad. Los filtros de payload y fuerza bruta (Rate Limit) detuvieron ataques en un promedio de `200 ms`.
- **Fallo crítico en transacciones de escritura:** Se detectó un cuello de botella severo al intentar escribir datos concurrentes (`POST /api/sales` y `POST /api/movements`).
  - **Deadlocks / Lock Timeout:** El uso de bloqueos pesados (`FOR UPDATE`) provocó que múltiples peticiones compitieran por la misma fila de inventario, generando tiempos de espera extremos (hasta `11,399 ms`).
  - **Exhaustión de conexiones:** Estos tiempos de espera prolongados probablemente saturaron el *Connection Pool* de la aplicación, derivando en excepciones no controladas en el servidor y devolviendo múltiples **Errores HTTP 500**.
  
### Oportunidades de mejora y siguientes pasos

1. **Reescribir estrategia de concurrencia:** Evaluar la migración de *Pessimistic Locking* (`FOR UPDATE`) a *Optimistic Locking* (campo `version` en BD) para evitar deadlocks de 11 segundos.
2. **Manejo de Excepciones (Try/Catch):** Interceptar las fallas de la base de datos y mapearlas a códigos HTTP amigables (ej. `409 Conflict` o `400 Bad Request`) para evitar exponer un `500 Internal Server Error`.
3. **Optimizar Timeouts (Fail-Fast):** Reducir el timeout de la base de datos a `2-3 segundos`. Es preferible rechazar la transacción rápidamente que mantener conexiones colgadas que boten el servidor entero.
4. **Auditar Idempotencia:** Revisar por qué el reintento de venta devolvió éxito en `~300 ms` a pesar de que el primer intento falló por timeout.

Link del artifact: [[https://github.com/bellybelly21/stockhub/actions/runs/44585813845/artifacts/14559438966]]
</details>