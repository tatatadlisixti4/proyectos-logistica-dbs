# 04 — Sistema de Rotulado Industrial Zebra ZPL / DataMatrix

## Contexto operacional
Todos los flujos de logística inversa (auditoría, solicitud de Nota de Crédito, recepción de RDM/SDR y devoluciones e-commerce) terminaban en la necesidad de identificar físicamente cada bulto para que almacén, inventario y otras áreas pudieran operarlo sin ambigüedad.

El rotulado previo del centro de distribución no cubría las necesidades operativas: faltaba destino real, clasificación de riesgo, bodega, clave de trazabilidad interna (`auditoría - registro`) y un código 2D apto para PDA. Además, el área de Marketing enviaba insumos a tiendas y terceros con planillas armadas manualmente en PowerPoint.

## Qué construí
Un **módulo generador de etiquetas Zebra ZPL** en Python, integrado como servicio transversal dentro de la plataforma de Logística Inversa, capaz de construir e imprimir etiquetas industriales de **100x50 mm** a partir de cualquier DataFrame de auditoría o pedido, enviando **bytes directos** a la impresora Zebra.

### 1. Contenido y diseño de la etiqueta LogInv
Cada etiqueta incluye:
- **HU / LPN** (identificador único para operaciones en WMS)
- **EAN13**
- **SKU**
- **Descripción**
- **Lote**
- **Vencimiento**
- **Unidades**
- **Clasificación de riesgo** (inflamable, inocuo, suspel, etc.) en tamaño visible
- **Bodega**
- **Destino real** (ej. "Merma" o zona de disponible según riesgo)
- **Clave `auditoría - registro`** (trazabilidad interna entre el bulto físico y el registro en la plataforma)
- **DataMatrix con DUN14 (EAN13 + 0)** para lectura por PDA en almacén
- **LPN en texto plano** (para casos donde se requiere visualizar la cadena sin leer el código de barras)

### 2. Contenido y diseño etiqueta Marketing
Cada etiqueta incluye:
- **Identificador**
- **Cliente**
- **Local/Tienda**
- **N° Bulto**
- **Nombre Solicitud**
- **Fecha Solicitud**
- **Información Logística** (Posición/Caída)

### 3. Contenido y diseño etiqueta E-commerce
Cada etiqueta incluye:
- **ID Entrega e ID Bulto**
- **Total de pedidos**
- **Total unidades**
- **Tipo de bulto**(Merma/Ingresar)
- **Fecha entrega**

### 4. Integración en los distintos flujos
El módulo ZPL se invoca desde múltiples puntos del sistema:
- **Auditorías de logística inversa:** al seleccionar una auditoría se imprimen tantos rótulos como registros tenga el DataFrame.
- **Solicitud de Nota de Crédito:** al finalizar el ingreso de una NC.
- **Recepción WMS (RDM pendientes):** al aprobar una recepción, imprimiendo los rótulos definitivos para almacén.
- **LogInv E-commerce:** generación de rótulos para bultos y unidades clasificadas.
- **Marketing / insumos:** pipeline ETL que procesa planillas de pedidos de terceros y genera en lote código ZPL nativo, eliminando el armado manual en PowerPoint.

### 5. Lógica operativa y valor para almacén
- Como cada devolución es una auditoría y cada bulto un registro, la etiqueta lleva `auditoría - registro`, permitiendo que la recepción automatizada en WMS sepa exactamente qué contiene y a qué destino pertenece sin volver a pistolear en PDA.
- La clasificación de riesgo y el destino impresos en tamaño visible evitan que el operador tenga que consultar el WMS o preguntar a otra área antes de almacenar, reubicar o dar de baja.
- El DataMatrix (DUN14) permite que la operación estándar de bodega (recepcionar, reubicar, reponer, pickear) siga funcionando con PDA aunque la recepción de RDM esté automatizada.

## Stack técnico
- **Lenguaje:** Python (`pandas`)
- **Impresión / Hardware:** Zebra ZPL, DataMatrix (DUN14), HU/LPN, etiquetas 100x50 mm
- **Integración:** WMS GetPoint ATC, DataFrames de auditoría, exportación `.xlsx`/`.csv`
- **Logística:** Clasificación de riesgo, bodega, destino, lote, vencimiento, trazabilidad

## Evidencia visual

**1. Etiquetas Zebra ZPL Solicitudes Marketing**

<p align="center">
  <img src="../media/01-marketing-1.png" width="480" height="370" alt="Etiqueta Zebra ZPL 1">
  <img src="../media/02-marketing-2.png" width="480" height="370" alt="Etiqueta Zebra ZPL 2">
</p>

**2. Etiquietas Zebra ZPL Datamatrix LogInv**

<p align="center">
  <img src="../media/03-zpl-3.png" width="480" height="370" alt="Etiqueta Zebra ZPL 3">
  <img src="../media/04-zpl-4.png" width="480" height="370" alt="Etiqueta Zebra ZPL 4">
</p>


## Impacto
- Estandarización del rotulado para todos los bultos de logística inversa y otros departamentos del centro de distribución.
- Eliminación del armado manual en PowerPoint para insumos de Marketing.
- Reducción de consultas operativas y errores de clasificación gracias a la información visible en la etiqueta (riesgo, destino, bodega).
- Trazabilidad completa desde la auditoría hasta la recepción y almacenamiento del bulto.
- Módulo reutilizado por múltiples áreas y flujos del CD.

## Nota técnica
El generador ZPL construye el string de comandos concatenando parámetros desde el DataFrame de auditoría y lo envía como bytes directos al spooler de la impresora Zebra. La DataMatrix se genera con DUN14 (EAN13 + 0) para compatibilidad con lectores PDA estándar en almacén. El módulo es invocable desde cualquier flujo de la plataforma, asegurando que el rótulo refleje siempre el estado real del bulto auditado.
