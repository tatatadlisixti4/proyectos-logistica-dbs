# 02 — Ecosistema ETL y Analítica de Logística Inversa, Merma e Inventario

## Contexto operacional
El control de la logística inversa y los ajustes de tienda dependía de información dispersa en múltiples sistemas sin integración entre sí. Los reportes se armaban manualmente cruzando planillas Excel, exportaciones del WMS, vouchers de ajuste y facturas en XML, lo que impedía tener una visión consolidada de SLA, merma, devoluciones y saldos por canal.

Las fuentes principales de información eran:
- **WMS GetPoint ATC:** RDM, detalle de RDM y saldos.
- **Prisma / Web Krunch:** ajustes de tienda y vouchers de devolución (`Mertra`, `Merent`, `Vensal`, `Mersal`, etc.).
- **Portal de facturación:** facturas y notas de crédito en formato XML.
- **Planilla colaborativa:** solicitudes de nc.

## Arquitectura del ecosistema ETL
El flujo integraba extracción multi-fuente, cruce relacional, valorización y publicación analítica:
1. **Extracción:** pipelines en Python y Playwright que consolidan datos desde WMS, Prisma/Web Krunch, portal de facturación (XML parseado) y hojas colaborativas de notas de crédito.
2. **Transformación y cruce:** limpieza en pandas y cruces relacionales en Power Query entre RDM del WMS, vouchers de ajuste y facturas por canal (tiendas DBS, terceros y profesionales).
3. **Valorización:** cálculo de importes y merma bruta/neta en función de las unidades recepcionadas y los valores facturados.
4. **Carga y modelado:** estructuración de tablas para dashboards en Power BI con vistas por tienda, SKU, estado, bodega, zona y ubicación.

## Módulos y capacidades construidas

### 1. Ingesta y consolidación multi-fuente
- **WMS GetPoint ATC:** extracción de RDM, detalle de RDM y saldos de existencias (para obtener ubicación, sku, hu, lpn, etc).
- **Prisma / Web Krunch:** extracción de ajustes de tienda, vouchers de devolución y tipos de merma (`Mersal`, `Mertra`, `Merent`, `Vensal`, etc.).
- **Portal de facturación:** descarga y parseo en memoria de XML de facturas para obtener razón social, RUT, referencia, fecha, montos y SKUs facturados.
- **Notas de crédito:** consolidación desde hojas colaborativas y solicitudes generadas por la plataforma de logística inversa.

### 2. Cruces relacionales y valorización
- Cruce entre el detalle de RDM del WMS y los vouchers de ajuste de tienda DBS / facturas clientes terceros y canal profesional.
- Cruce entre RDM y solcitudes NC.
- Cálculo de importes en base a unidades auditadas/recepcionadas y montos facturados/ajustados.
- Separación de merma bruta y merma neta por tienda y por canal.
- Clasificación de riesgo asociada a los SKUs (inocuos, inflamables, etc.).

### 3. Modelo analítico en Power BI (6 vistas principales)
- **Gestión de RDM y SLA:** seguimiento de tiempos de recepción, aprobación y cierre.
- **Composición y riesgo de devoluciones:** distribución por motivo, canal y clasificación de riesgo.
- **Auditoría de merma bruta y neta por tienda:** evolución y comparativa entre tiendas.
- **Control de saldos y existencias:** 2 vistas con jerarquía **Bodega → Zona → Ubicación → Estado**, con filtros por SKU, HU y LPN.
- **Valorización de devoluciones y refacturación:** cruce con documentos financieros para control de notas de crédito y refacturación.
- **KPIs operacionales:** evolución semanal/mensual y top registros para priorizar investigación de quiebres y diferencias.

### 4. Automatización de extracción de ajustes de tienda
- Pipeline ETL que automatiza la extracción completa de los ajustes de inventario de tiendas (`MERSAL`, `MERTRA`, `AJUENT`, `DJENT`, etc.) y vouchers para control de existencias y auditoría.
- Tableros de KPIs con evolución semanal y mensual segmentada por tienda, SKU y montos financieros, con vistas de top records para priorizar la investigación de quiebres y diferencias de inventario.

## Stack técnico
- **Lenguaje y automatización:** Python (`pandas`, `Playwright`), SQL
- **Integración:** parseo de XML, extracción web desde WMS y Prisma/Web Krunch, hojas colaborativas
- **Datos y BI:** Power Query, Power BI, modelado relacional, Oracle, PostgreSQL, Excel
- **Logística:** WMS GetPoint ATC, HU/LPN, ajustes de tienda, merma, SLA

## Evidencia visual

**1. Vistas en Power BI (SLA, merma y devoluciones)**

<p align="center">
  <img src="../media/devoluciones.png" width="480" height="360" alt="Dashboard Power BI 1">
  <img src="../media/merma-tiendas.png" width="480" height="360" alt="Dashboard Power BI 2">
</p>
<p align="center">
  <img src="../media/productos.png" width="480" height="360" alt="Dashboard Power BI 3">
</p>

**2. Extracción y consolidación ETL en consola**

<p align="center">
  <img src="../media/04-etl-4.jpeg" width="480" height="360" alt="Extracción ETL en consola 1">
  <img src="../media/05-etl-5.jpeg" width="480" height="360" alt="Extracción ETL en consola 2">
</p>

## Impacto
- Consolidación de **4 fuentes de datos** en un solo modelo analítico.
- Eliminación del armado manual de reportes en Excel para SLA, merma, devoluciones y saldos.
- Visibilidad de existencias y saldos por bodega, zona y ubicación con filtros por SKU, HU y LPN.
- Valorización trazable de devoluciones y refacturación cruzando WMS, ajustes de tienda y facturación XML.
- Priorización de quiebres y diferencias de inventario mediante KPIs semanales/mensuales y top records.

## Nota técnica
El ecosistema ETL se diseñó para operar sobre sistemas corporativos sin API pública, combinando automatización web (Playwright) con parseo de XML en memoria y cruces relacionales en Power Query. El objetivo fue pasar de reportes manuales y desarticulados a un modelo único, auditable y actualizable para la toma de decisiones operacionales.
