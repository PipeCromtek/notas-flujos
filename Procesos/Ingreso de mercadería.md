---
tags:
  - proceso
estado: borrador
roles:
  - Compras
  - Usuario avanzado
  - Bodeguero
sistemas:
  - Laudus
  - Check
---

# Ingreso de mercadería

## Para qué

Recibir lo que se compró, dejarlo registrado en Check y ubicado físicamente en su lugar definitivo.

## Disparador

Se crea una orden de compra (PO) en Laudus. La integración la envía a Check como un *futuro ingreso*. Cada PO genera uno.

## Diagrama

```mermaid
flowchart TB
    subgraph Compras
        A[Crea PO en Laudus]
    end
    subgraph Integración
        B[Check recibe futuro ingreso]
    end
    subgraph Usuario avanzado
        D[Busca la PO pendiente en Check]
        E[Crea orden de recepción]
    end
    subgraph Bodeguero
        F[Recibe la orden en el celular]
        G[Verifica lo que llegó contra la PO]
        H[Queda en bodega Recepción]
        I[Traslado a ubicación definitiva]
        J[Escanea ubicación y etiqueta de caja]
    end
    A --> B --> D --> E --> F --> G --> H --> I --> J
```

## Pasos y evidencia

| # | Rol | Qué hace | Sistema | Documento o registro |
| - | --- | -------- | ------- | -------------------- |
| 1 | Compras | Crea la PO | Laudus | PO |
| 2 | Automático | Genera el futuro ingreso | Laudus → Check | Pendiente de ingreso |
| 3 | Usuario avanzado | Busca la PO y crea la orden de recepción | Check (computador) | Orden de recepción |
| 4 | Bodeguero | Recibe y verifica en el celular | Check (celular) | Recepción |
| 5 | Bodeguero | Traslada a la ubicación definitiva y escanea | Check (celular) | Traslado |

## Efecto en el stock

Ver [[Eventos de stock]]: PO creada, recepción y traslado.

## Brechas y errores frecuentes

> [!warning]
> - La etiqueta de la mercadería a veces no trae la PO o no se identifica con facilidad.
> - Si el producto se compra en caja de 10 y se vende suelto, la unidad no coincide entre sistemas.
> - Una recepción parcial deja la PO abierta; el listado de pendientes crece.
> - Un traslado sin escanear deja el stock en la ubicación equivocada.

## Preguntas abiertas

- [ ] ¿Cuándo sube el stock físico en Laudus: con la recepción, con la factura o con otro documento?
- [ ] ¿Qué pasa cuando llega más o menos de lo que dice la PO?
- [ ] ¿Quién decide la ubicación definitiva y con qué criterio?
- [ ] ¿Qué pasa con mercadería que llega sin PO?
