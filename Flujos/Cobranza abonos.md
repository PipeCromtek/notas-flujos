---
tags:
  - flujo
estado: ensayo
sistemas:
  - Fintoc
  - Monday
  - Laudus
horario: Lunes 09:00 (Chile) y a mano eligiendo mes
script: flujos/cobranza_abonos.py, flujos/cobranza_proponer.py
workflow: .github/workflows/cobranza-abonos.yml
variable_apply: APLICAR_COBRANZA
---

# Cobranza abonos

## Para qué

Trae los depósitos de clientes desde los bancos y propone qué facturas paga cada uno. Migrado desde los flujos n8n "1. abonos fintoc duematch V2" y "2. comparar pagos sin identificar con facturas por pagar v3", que ahora corren seguidos.

## Pasos

1. **Abonos** (`cobranza_abonos.py`): pide a Fintoc los movimientos del mes de BCI, Chile y Scotiabank. Sin mes elegido usa el actual, y los días 1 al 7 también el anterior.
2. Deja solo depósitos de clientes: excluye traspasos propios, algunos RUT y la línea de sobregiro.
3. Completa el RUT y el nombre faltantes con la glosa, con otros movimientos o con lo que ya está en Monday.
4. Crea en "Pendiente identificar" los abonos que no están en Monday (tampoco en Archivado) y corrige el RUT y el nombre de los pendientes.
5. **Propuestas** (`cobranza_proponer.py`): por cada abono pendiente crea subelementos con facturas candidatas, en este orden:
	- NV exacta: el abono trae Nota de Venta.
	- RUT exacto: facturas del mismo RUT que suman el monto exacto.
	- RUT aproximado: hasta $100 de tolerancia.
	- Pago parcial: las 3 facturas más antiguas del RUT.
	- Por monto en otro RUT.
	- Aviso de factura cedida a factoring.
6. No repite facturas ya propuestas ni toca los abonos con ELEGIR! marcado.

## Lee / escribe

| Sistema | Lee | Escribe |
| ------- | --- | ------- |
| Fintoc | Movimientos de las 3 cuentas | |
| Monday "Duematch - Cobros" | Pendiente identificar y Archivado | Abonos nuevos, RUT/nombre, subelementos |
| Monday "Factoring" | Facturas cedidas sin pagar al factor | |
| Laudus | Clientes, facturas por cobrar, trazas NV ↔ factura | |

## Secretos

`FINTOC_SECRET_KEY` y `FINTOC_CUENTAS` en GitHub. En el PC, en el Administrador de credenciales (`laudus-flows/fintoc-*`).

> [!info] Ensayo
> El botón de la pantalla /panel escribe de verdad. La corrida automática del lunes solo muestra lo que haría mientras `APLICAR_COBRANZA` no sea `si`.

Usa el token de [[Renovar token Laudus]]. El paso siguiente es [[Cobranza cobros]].
