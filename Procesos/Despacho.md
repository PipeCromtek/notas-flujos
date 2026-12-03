---
tags:
  - proceso
estado: borrador
roles:
  - Ventas
  - Usuario avanzado
  - Bodeguero
sistemas:
  - Laudus
  - Check
  - Monday
---

# Despacho

## Para qué

Entregar lo vendido al cliente, sacarlo de la bodega y dejar el stock correcto en Laudus y en Check.

## Disparador

Ventas crea una nota de venta en Laudus. La integración la envía a Check como una *futura salida* y se avisa a bodega por Monday.

## Diagrama

```mermaid
flowchart TB
    subgraph Ventas
        A[Crea nota de venta en Laudus]
        B[Avisa a bodega por Monday]
    end
    subgraph Integración
        C[Check recibe futura salida]
    end
    subgraph Usuario avanzado
        D[Elige la nota en salidas pendientes]
        E[Crea orden de piqueo]
    end
    subgraph Bodeguero
        F[Recibe la orden en el celular]
        G[Va a la ubicación y pistolea]
        H[Lleva a Despacho: caja virtual]
        I[Despacha en modo despacho]
    end
    subgraph Guía
        J[Emite guía de despacho en Laudus]
    end
    A --> B
    A --> C --> D --> E --> F --> G --> H --> I --> J
```

## Pasos y evidencia

| # | Rol | Qué hace | Sistema | Documento o registro |
| - | --- | -------- | ------- | -------------------- |
| 1 | Ventas | Crea la nota de venta | Laudus | Nota de venta |
| 2 | Automático | Genera la futura salida | Laudus → Check | Salida pendiente |
| 3 | Ventas | Avisa a bodega | Monday | Elemento o alerta |
| 4 | Usuario avanzado | Crea la orden de piqueo | Check | Orden de piqueo |
| 5 | Bodeguero | Busca, pistolea y lleva a despacho | Check (celular) | Piqueo |
| 6 | Bodeguero | Despacha en modo despacho | Check (celular) | Despacho |
| 7 | Bodega | Emite la guía de despacho | Laudus | Guía de despacho |

## Efecto en el stock

Ver [[Eventos de stock]]: nota de venta, piqueo, despacho y guía.

## Brechas y errores frecuentes

> [!warning]
> - **La guía de despacho no vuelve a Check.** Es un paso manual y sin integración. Si el despacho en Check y la guía en Laudus no ocurren juntos, hay diferencia de stock.
> - A veces ventas pide despachar de inmediato, sin pasar por el orden habitual.
> - Hay productos que no se almacenan, sino que quedan en un lugar fijo hasta su salida.
> - Un producto que se vende suelto pero viene en caja de 10 obliga a abrir la caja.

## Preguntas abiertas

- [ ] ¿Cuánto tiempo pasa normalmente entre el despacho en Check y la guía en Laudus?
- [ ] ¿Quién emite la guía y cómo sabe que ya se despachó?
- [ ] ¿Qué pasa con despachos parciales?
- [ ] ¿Cómo se manejan devoluciones y notas de crédito?
