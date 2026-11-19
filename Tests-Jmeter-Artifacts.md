# 📊 Resultados de Pruebas de Rendimiento (JMeter)

Historial de ejecuciones de carga y estrés sobre **StockHub Backend (QA)** correspondientes al ciclo **18/11/2026 – 18/12/2026**.

## Resumen Histórico de Ejecuciones

| Fecha | ID Prueba | Tipo | Endpoint(s) | Usuarios | P95 | Error % | Estado |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| 18/11/2026 | **Prueba 1** | Load Test (Básica) | `GET /api/health` | 25 | 193.70 ms | 0.00% | ✅ Completada |

---
<details>
<summary><strong>Prueba 1 – Load test básico (18/11/2026) | ✅ 0.00% Error | P95: 193.70 ms</strong></summary>
>**Prueba 1, load test** <br/>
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