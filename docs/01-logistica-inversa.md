# 01 — Plataforma Modular de Logística Inversa y Control Operacional

## Contexto
El área de logística inversa gestionaba bultos desde tiendas, clientes terceros y profesionales mediante planillas Excel, digitación manual y solicitudes de nota de crédito repetitivas. No existía trazabilidad integrada entre auditoría, facturación y recepción en WMS.

## Qué construí
Una plataforma modular en Python que unificaba cuatro frentes:

1. **Auditoría física tipo "caja registradora":** carga del maestro WMS en memoria y captura por escaneo EAN13 + lote para obtener SKU, descripción, vencimiento y clasificación de riesgo en un DataFrame.
2. **Solicitud de nota de crédito automatizada:** navegación al portal de facturación, descarga y parseo de XML, cruce con la auditoría, cálculo de importes y completado del formulario corporativo.
3. **Rotulado ZPL / DataMatrix:** generación e impresión de etiquetas Zebra con HU/LPN, EAN13, SKU, lote, vencimiento, riesgo, bodega y destino.
4. **Recepción WMS (SDR/RDM):** automatización de aprobación de SDR, generación de RDM y HU, volcado de registros desde auditoría, verificación de cuadratura 0 y aprobación.

## Stack
Python · Playwright · pandas · XML Parsing · WMS GetPoint ATC · Zebra ZPL · DataMatrix

## Evidencia visual

**1. Auditoría y consultas sobre WMS (saldos y control operacional)**  
<p align="center">
  <img src="../media/01-log-inv-atc-saldo.webp" width="280" alt="Consulta de saldos WMS">
  <img src="../media/02-log-inv-atc-saldo-2.webp" width="280" alt="Operación WMS">
</p>

**2. Solicitud de Nota de Crédito y flujo documental automatizado**  
<p align="center">
  <img src="../media/05-log-inv-sol-nc.webp" width="280" alt="Solicitud NC">
  <img src="../media/06-log-inv-sol-nc-2.webp" width="280" alt="Solicitud NC 2">
</p>

**3. Generación de rótulos ZPL / Zebra y estación de trabajo**  
<p align="center">
  <img src="../media/03-log-inv-zpl-1.webp" width="280" alt="Rotulado ZPL 1">
  <img src="../media/04-log-inv-zpl-2.webp" width="48%" alt="Rotulado ZPL 2">
</p>

## Resultado
Ciclo manual reducido de ~2 horas a menos de 10 minutos por devolución; trazabilidad completa desde la auditoría hasta la recepción en WMS.
