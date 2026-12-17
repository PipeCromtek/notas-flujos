---
tags:
  - flujo
estado: activo
sistemas:
  - GitHub
  - Gmail
horario: Todos los días, 17:15 (Chile)
script: flujos/resumen_diario.py
workflow: .github/workflows/resumen-diario.yml
---

# Resumen diario

## Para qué

Un solo correo al día con todas las corridas de los flujos: las que se lograron, las que no y los flujos que debían correr y no corrieron.

## Pasos

1. Busca en GitHub las corridas desde las 17:15 de ayer hasta las 17:15 de hoy.
2. Lee el registro de cada una: qué cargó, qué quedó por revisar y, si falló, el motivo.
3. Envía el correo, aunque no haya habido nada que cargar.

## Lee / escribe

| Sistema | Lee | Escribe |
| ------- | --- | ------- |
| GitHub | Corridas y registros de los flujos | |
| Gmail | | Correo del resumen |

> [!warning] Si a las 17:15 no llega correo
> Falló el reloj de Cloudflare o este mismo flujo: hay que revisarlo.

Los flujos nuevos aparecen solos. Para que avise cuando uno no corrió, hay que agregarlo a `FLUJOS` en el script.

Incluye: [[Pagos Monday a Laudus]], [[DTE Maestro]], [[TC BCCh]], [[Cobranza abonos]] y [[Renovar token Laudus]].
