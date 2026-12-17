---
tags:
  - flujo
estado: activo
sistemas:
  - Monday
  - Laudus
  - Gmail
horario: Lunes a viernes, cada hora de 09:00 a 17:00 (Chile)
script: flujos/monday_laudus_pagos.py
workflow: .github/workflows/monday-laudus-pagos.yml
variable_apply: APLICAR_PAGOS
---

# Pagos Monday a Laudus

## Para qué

Crea en Laudus los pagos a proveedores que están en Monday con su "Receta Flujo". Migrado desde el flujo n8n de Pagos.

## Pasos

1. Lee los elementos pendientes de Monday (sin "OK Laudus?").
2. Arma el pago según la receta (Simple, DIN, Camaggi, SIN F, Inter Cuenta, etc.).
3. Antes de pagar una factura revisa en Laudus que no tenga ya pagos (evita duplicados).
4. Crea el pago, marca "OK Laudus?" y envía el correo con el resumen.

Usa el token de [[Renovar token Laudus]].
