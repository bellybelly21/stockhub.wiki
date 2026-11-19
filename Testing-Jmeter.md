# Resultados de Pruebas de Rendimiento (JMeter)

Historial de ejecuciones de carga y estrés sobre **StockHub Backend (QA)** correspondientes al ciclo **18/11/2026 – 18/12/2026**.

## Resumen histórico

| Fecha | ID Prueba | Tipo | Endpoint(s) | Usuarios | P95 | Error % | Estado |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| 18/11/2026 | **Prueba 1** | Load Test (Básica) | `GET /api/health` | 25 | 193.70 ms | 0.00% | ✅ Completada |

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