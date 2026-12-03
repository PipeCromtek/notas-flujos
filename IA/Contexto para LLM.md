---
tags:
  - ia
---

# Contexto para LLM

Resumen autocontenido para pegar o adjuntar al inicio de una conversación con un modelo. No contiene datos de clientes, montos, RUT ni credenciales, y no debe llevarlos.

## Situación

Una empresa chilena vende equipos de laboratorio. Tiene un ERP (**Laudus**) y un sistema de bodega (**Check**) que no se concilian bien. Hay que entender por qué se descuadra el stock y qué hacer.

## Sistemas

- **Laudus**: sabe el código del producto y tres cantidades: físico, estimado (entrada futura) y reservado (salida futura). Solo el físico se compara con Check.
- **Check**: sabe código, ubicación y unidad de almacenamiento (pallet o caja). Ubicaciones `P…` (pallet), `E…` (estantería) y un prefijo propio para despacho. Un producto puede estar en varias ubicaciones.

## Integración actual

- PO y nota de venta pasan solas de Laudus a Check (futuro ingreso y futura salida).
- La guía de despacho es manual y **no vuelve a Check**.

## Lo que se observa en los datos

- Cada día hay unas 180 a 190 diferencias.
- La mayoría es de 1 unidad. En más códigos sobra stock en Check que en Laudus.
- Unos 165 códigos aparecen varios días seguidos, lo que apunta a causas de proceso y no a ruido.

## Problemas conocidos

- Cajas compradas de a 10 y vendidas sueltas.
- Productos "a piso" sin criterio fijo.
- Códigos numéricos largos que pierden precisión en Excel.
- Check estuvo pausado un tiempo; los nombres de elementos de bodega pueden cambiar.
- Check tiene errores difíciles de prevenir y controlar, por eso se evalúa reemplazarlo.

## Objetivo

1. Entender los procesos de la empresa para saber dónde nace cada diferencia ([[Eventos de stock]], [[Ingreso de mercadería]], [[Despacho]]).
2. Reducir las diferencias con cambios de proceso y de automatización.
3. Evaluar si conviene reemplazar Check y por qué alternativa.

## Restricciones

- Equipo pequeño. Preferencia por Python y n8n, ensayo por defecto y `--apply` para escribir.
- Ninguna solución debe exponer datos de clientes.

## Cómo pedir ayuda

Ver [[Prompts]].
