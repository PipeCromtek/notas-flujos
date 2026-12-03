---
tags:
  - proceso
estado: borrador
sistemas:
  - Laudus
  - Check
---

# Eventos de stock

Una fila por cosa que mueve inventario. La columna importante es la última: donde un sistema cambia y el otro no, nace una diferencia en la cuadratura.

Leyenda: **sí** cambia · **no** no cambia · **?** por confirmar con bodega.

| Evento | Quién | Laudus | Check | Cómo se sincroniza | Brecha |
| ------ | ----- | ------ | ----- | ------------------ | ------ |
| PO creada | Compras | Estimado (entrada futura) | Futuro ingreso | Automático | — |
| Recepción | Bodeguero | ? | Sí, bodega Recepción | ? | ¿Cuándo sube el físico en Laudus? |
| Traslado a ubicación | Bodeguero | No | Sí, cambia ubicación | No aplica | Solo Check ve la ubicación |
| Nota de venta | Ventas | Reservado (salida futura) | Futura salida | Automático | — |
| Piqueo a despacho | Bodeguero | No | Sí, pasa a caja de despacho | No aplica | — |
| Despacho (modo despacho) | Bodeguero | No | Sí, sale | No | **Check baja y Laudus no** |
| Guía de despacho | Bodega | Sí, baja el físico | **No** | **Manual, sin integración** | **Laudus baja y Check no, si no coinciden en el tiempo** |
| Apertura de caja de 10 | Bodeguero | ? | ? | ? | Unidad distinta entre compra y venta |
| Devolución | ? | ? | ? | ? | Por levantar |
| Ajuste de inventario | ? | ? | ? | ? | Por levantar |
| Servicio técnico | ? | ? | ? | ? | Por levantar |

## Cómo usar esta tabla

1. Completar los `?` con la gente de bodega.
2. Para cada diferencia de la cuadratura ([[Cuadratura de bodega Laudus vs Check]]), buscar qué evento puede explicarla.
3. Las filas con brecha son las candidatas a automatizar o a controlar con una regla.
