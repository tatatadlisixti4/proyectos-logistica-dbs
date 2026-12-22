# 03 — Sistema de Gestión de Devoluciones E-commerce (ADR)

## Contexto operacional
Los bultos de devolución provenientes de tiendas hacia el centro de distribución contenían múltiples pedidos web (cada bolsa/unidad podía corresponder a un pedido distinto). Cada pedido tenía un ciclo de vida sistémico propio: despacho desde el CD a la tienda, recepción en tienda, anulación por distintos motivos, redespacho al CD y recepción en logística inversa.

La gestión diaria implicaba:
- Cambiar el estado de cada pedido en la web interna **ADR**.
- Auditar devoluciones cuando el pedido no traía voucher ni detalle físico.
- Obtener códigos, cantidades, importes, fechas y datos del cliente directamente de la interfaz web, ya que ADR no disponía de una función nativa para exportar el detalle de un pedido.

Todo el proceso se realizaba manualmente, pedido por pedido y sin trazabilidad consolidada.

## Módulos y capacidades construidas

### 1. Automatización de cambio de estado de pedidos en ADR
- Procesamiento **individual** o **masivo desde archivos CSV**.
- Flujo automatizado con Python + Playwright:
  1. Inicio de sesión en la plataforma web interna.
  2. Navegación por menús y redirección a la URL de cambio de estado.
  3. Espera controlada de renderizado de componentes clave.
  4. Recorrido del DataFrame (CSV) y carga secuencial del número de pedido en el input correspondiente.
  5. Localización del control de cambio de estado por su identificador en el DOM y ejecución.
  6. Validación de mensajes de éxito/error y paso al siguiente pedido.

### 2. Extracción automatizada del detalle de pedidos
- Módulo en Python + Playwright que extrae información directamente desde la interfaz de ADR y la consolida en un DataFrame:
  - Códigos de producto
  - Cantidades
  - Importes
  - Fechas
  - Datos asociados al pedido y al cliente
- Funciona tanto para un pedido individual como de forma **masiva** a partir de un CSV de entrada, guardando el resultado consolidado para su uso en auditorías, métricas y valorizaciones.

### 3. Trazabilidad y auditoría física de devoluciones
- Flujo de recepción y clasificación:
  - Entrega → bulto → pedido → unidad vendible / unidad merma.
- Auditoría tipo "caja registradora": al ingresar códigos/unidades, el sistema cruza contra el detalle extraído de ADR y calcula importes en base a lo cobrado al cliente al momento de la compra.
- Generación de métricas operacionales y trazabilidad por bulto, pedido y unidad.
- Automatización de extracción de detalles y generación de rótulos ZPL (DataMatrix / LPN) para los bultos procesados.

## Stack técnico
- **Lenguaje y automatización:** Python (`pandas`, `Playwright`)
- **Entrada/Salida:** lectura de CSV, consolidación en DataFrames, exportación a CSV/XLSX
- **Web interna:** ADR (automatización DOM, manejo de sesión, validación de renderizado y mensajes)
- **Logística y hardware:** WMS, Zebra ZPL, DataMatrix, HU/LPN
- **Integración:** cruce con auditorías y métricas de logística inversa

## Evidencia visual


**1. Cambio de estado masivo y extracción de detalle en ADR**

<p align="center">
  <img src="../media/01-web-1.jpg" height="300" alt="Automatización ADR 1">
  <img src="../media/02-web-2.jpeg" height="300" alt="Automatización ADR 2">
</p>

**2. Automatización cambio de estado y detalle pedido**

<p align="center">
  <video width="720" controls>
    <source src="../media/dbsweb.mp4" type="video/mp4">
    Tu navegador no soporta la etiqueta de video.
  </video>
</p>

## Impacto
- Reducción drástica del tiempo operativo en el cambio de estado de pedidos: de digitación manual pedido por pedido a procesamiento masivo desde CSV.
- Eliminación de la copia manual de detalles de pedidos desde ADR.
- Trazabilidad completa de bultos, pedidos y unidades (vendible vs. merma).
- Valorización precisa de devoluciones e-commerce en base al precio cobrado al cliente.
- Integración directa de la información con el sistema de auditoría y generación de rótulos ZPL.

## Nota técnica
El módulo se diseñó para operar sobre una web interna sin API pública, por lo que la automatización con Playwright contempla manejo de sesión, navegación por menús, espera de renderizado de componentes dinámicos y validación de mensajes de éxito/error. La versión masiva procesa lotes desde CSV y consolida la salida en DataFrames reutilizables para auditoría, métricas y reportes.
