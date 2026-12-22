# Automatización y Logística Inversa — Portafolio Técnico (Desensibilizado)

Documentación técnica, diagramas de arquitectura y evidencia visual (desensibilizada) de los sistemas que desarrollé en un centro de distribución retail para automatizar logística inversa, ETL, auditoría y rotulado industrial.

> ⚠️ **Nota de confidencialidad:** Todo el contenido de este repositorio está desensibilizado. No incluye código propietario, credenciales, URLs internas, datos de clientes, RUT, montos reales ni información operativa sensible. Las capturas y videos fueron editados para proteger la información de la empresa.

---

## 📌 Proyectos documentados

| # | Proyecto | Enfoque | Stack principal |
|---|---|---|---|
| 1 | [Plataforma Modular de Logística Inversa](docs/01-logistica-inversa.md) | Auditoría por escaneo, ciclo de devoluciones, solicitud de NC y recepción WMS | Python, Playwright, WMS, ZPL |
| 2 | [Ecosistema ETL y Analítica de Merma e Inventario](docs/02-etl-analitica.md) | Integración multi-fuente, valorización, dashboards SLA/merma/saldos | Python, Power Query, Power BI, Oracle |
| 3 | [Gestión de Devoluciones E-commerce y ADR](docs/03-ecommerce-adr.md) | Trazabilidad de bultos, cambio de estados masivo y extracción de pedidos | Python, Playwright, pandas, CSV |
| 4 | [Rotulado Logístico ZPL / Zebra](docs/04-rotulado-zpl-marketing.md) | Etiquetas industriales con DataMatrix, DUN14 y LPN para bodega y marketing | Python, Zebra ZPL, DataMatrix |

---

## 🛠️ Stack técnico utilizado

- **Lenguajes y automatización:** Python (pandas, Playwright), PowerShell, SQL
- **Datos y BI:** PostgreSQL, Power Query, Power BI, modelado relacional
- **Sistemas y logística:** WMS (GetPoint ATC), Oracle, Zebra ZPL, DataMatrix, DUN14, trazabilidad
- **Integración:** parseo de XML, APIs REST, formularios corporativos, web interna ADR

---

## 📈 Impacto de referencia (proyecto real base)

- Reducción del ciclo manual de una devolución de **~2 horas a menos de 10 minutos**.
- Integración de **4 fuentes de datos** (WMS, portal de facturación XML, ajustes de tienda y e-commerce).
- Rótulos Zebra ZPL/DataMatrix utilizados por **otros departamentos** del centro de distribución.

---

## 🧭 Contexto operacional

Antes de programar, pasé más de 5 años en tiendas y bodegas en prevención de pérdidas y control de inventario. Eso me permitió entender el proceso desde la operación real antes de automatizarlo: auditoría física, clasificación de riesgo, interpretación de lotes, merma, sobrestock y devoluciones.
