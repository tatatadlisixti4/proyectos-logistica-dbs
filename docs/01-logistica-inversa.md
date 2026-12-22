# 01 — Plataforma Modular de Logística Inversa y Control Operacional

## Contexto operacional
La logística inversa del centro de distribución recibía bultos desde **tres canales**:
- **Tiendas:** transporte interno en Región Metropolitana y FedEx en regiones, bajo motivos muy variados de devolución (merma, sobrestock, recall, etc.).
- **Clientes terceros** y **profesionales:** flujos con documentos y orígenes distintos, pero convergentes en la auditoría física y en la solicitud de devolución sobre WMS.

Antes de la plataforma, todo el proceso era manual: planillas Excel, digitación repetida, solicitudes de nota de crédito (NC) llenadas en formularios de Teams, etiquetado precario y recepción en WMS con doble pistoleo en PDA.

## Clasificación y destino de los bultos
Los bultos aceptados se clasificaban en:
- **Merma** (`Mertra`, `Merent`, `Vensal`, `Mersal`)
- **E-commerce**
- **Devolución** (sobrestock, recall y otros motivos con destino físico al CD/bodega)
- **Traspasos** (entre tiendas o hacia E-commerce)

El sistema integraba el **WMS del CD (GetPoint ATC)**, sistemas de existencias paralelos, el **portal de facturación** y la **plataforma web interna** de e-commerce.

## Arquitectura y módulos construidos

### 1. Auditoría física/sistémica (modo "caja registradora")
- Carga en memoria del maestro del WMS.
- Al pistolear **EAN13 + lote**, el sistema obtiene al instante: SKU, descripción, clasificación de riesgo, interpretación de lote y vencimiento.
- Los datos quedan en un **DataFrame estructurado** que alimenta automáticamente el resto de módulos (NC, RDM, reportes `.xlsx`, KPIs y dashboards internos).

### 2. Solicitud de Nota de Crédito automatizada
Flujo completo del módulo:
1. El usuario selecciona tipo de devolución y documento asociado.
2. El sistema filtra por rango de fechas en el portal de facturación, descarga y **parsea el XML** en memoria (razón social, RUT, referencia, montos y SKUs).
3. Cruza los SKUs facturados contra la auditoría seleccionada y calcula importes exactos según las unidades auditadas.
4. Actualiza estados internos de la plataforma (sin solicitud, abierto, recepcionado, cerrado).
5. Inicia sesión en el formulario corporativo de Teams, completa los campos secuencialmente, adjunta el archivo generado por código (sin abrir el explorador de Windows) y registra la solicitud.
6. Guarda el respaldo en `.csv` y mantiene integrada la información entre auditorías, solicitudes y procesos posteriores.

### 3. Trazabilidad y rotulado ZPL / Zebra
- Generación de etiquetas de **100x50 mm** con: HU/LPN, EAN13, SKU, descripción, lote, vencimiento, unidades, clasificación de riesgo, bodega, destino y clave `auditoría - registro`.
- Inclusión de **DataMatrix con DUN14 (EAN13 + 0)** para operación con PDA en almacén (recepcionar, reubicar, reponer, pickear), además del LPN en texto plano.
- Visualización destacada de clasificación de riesgo y destino real (ej.: "Merma" o zona de disponible) para que la operación no tenga que adivinar.

### 4. Automatización de SDR, RDM y labores WMS
Proceso manual anterior: asignar RDM, abrir en PDA, pistolear LPN/HU por cada movimiento, cerrar LPN y revisar cuadratura 0 en la web.
Automatización desarrollada:
1. Aprobar SDR para generar RDM.
2. Generar HU y volcar los registros desde la auditoría (agrupando por destino para crear LPN únicos).
3. Verificar **cuadratura 0**.
4. Gestionar la interpretación de lotes por marca importada.
5. Aprobar RDM.
6. Imprimir rótulos.

**Resultado:** el proceso completo se reduce a seleccionar SDR, seleccionar auditoría, validar cuadratura 0 e imprimir.

### 5. Integraciones adicionales
- **E-commerce ADR:** automatización de cambio de estado de pedidos (individual y masivo desde CSV) y extracción de detalle de pedidos mediante Playwright, consolidando códigos, cantidades, importes, fechas y datos asociados.
- **Rotulado masivo para Marketing:** pipeline ETL que procesa planillas de pedidos de terceros y genera en lote código ZPL nativo para impresión directa en Zebra.
- **Saldos y existencias WMS:** consultas por ubicación y existencias con detalle LPN/HU y exportación directa a `.xlsx` en dos pasos.

## Stack técnico
- **Lenguaje y automatización:** Python (`pandas`, `Playwright`), PowerShell
- **Integración:** parseo de XML, automatización web sobre WMS, portal de facturación y formularios corporativos
- **Logística y hardware:** WMS GetPoint ATC, Oracle, Zebra ZPL, DataMatrix, DUN14, HU/LPN
- **Datos y BI:** DataFrames en pandas, exportación `.xlsx`/`.csv`, KPIs internos y alimentación a dashboards en Power BI

## Evidencia visual

**1. Rotulado ZPL y Solicitud de Nota de Crédito**

<p align="center">
  <img src="../media/03-log-inv-zpl-1.webp" width="280" alt="Rotulado ZPL 1">
  <img src="../media/06-log-inv-sol-nc-2.webp" width="280" alt="Solicitud NC 2">
</p>

**2. Solicitud de Nota de Crédito y Consulta de Saldos WMS**

<p align="center">
  <img src="../media/05-log-inv-sol-nc.webp" width="280" alt="Solicitud NC">
  <img src="../media/01-log-inv-atc-saldo.webp" width="280" alt="Consulta de saldos WMS">
</p>

**3. Operación en estación de trabajo (consola + WMS)**

<p align="center">
  <img src="../media/04-log-inv-zpl-2.webp" width="48%" alt="Rotulado ZPL 2">
  <img src="../media/02-log-inv-atc-saldo-2.webp" width="48%" alt="Operación WMS">
</p>

## Impacto
- Reducción del ciclo manual de devolución de **~2 horas a menos de 10 minutos** por devolución.
- Eliminación del doble pistoleo en PDA y de la digitación repetida de facturas en Excel.
- Etiquetado estandarizado utilizado por otros departamentos del centro de distribución.
- Trazabilidad integral desde la auditoría hasta la recepción en WMS y la solicitud de NC.

## Nota técnica
La plataforma fue diseñada para operar desde consola/PowerShell, integrando automatización web sobre sistemas corporativos sin API pública. El foco estuvo en reducir el error humano, mantener trazabilidad y dejar registros exportables para auditoría y analítica.
