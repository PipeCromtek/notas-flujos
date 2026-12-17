---
tags:
  - flujo
estado: activo
sistemas:
  - Monday
  - Laudus
  - Google Sheets
horario: A mano (botón de la pantalla /panel)
script: flujos/cobranza_cobros.py
workflow: .github/workflows/cobranza-cobros.yml
---

# Cobranza cobros

## Para qué

Sube a Laudus, como cobros, los abonos que ya tienen factura elegida en Monday. Migrado desde el flujo n8n "3. cobros duematch monday al laudus v2". Es el paso siguiente a [[Cobranza abonos]].

## Pasos

1. Agrega a Cobranza_auto y Sábana las facturas nuevas y hasta 2 notas de crédito.
2. Busca en "Pendiente identificar" los abonos con ELEGIR! marcado o con Factura - Manual (la manual manda).
3. Arma el cobro:
	- Si calza exacto o falta plata, abona lo depositado.
	- Si sobran hasta $3.000, van a la cuenta de ajuste.
	- Si sobra más, queda por revisar y no se cobra.
4. Crea el cobro en Laudus, lo anota en las planillas y mueve el abono a Archivado.

## Lee / escribe

| Sistema | Lee | Escribe |
| ------- | --- | ------- |
| Monday "Duematch - Cobros" | Pendiente identificar | Mueve a Archivado |
| Laudus | Facturas por cobrar y cobros | Cobros |
| Cobranza_auto | Facturas y NCV | Facturas nuevas, NC y pagos |
| Sábana | Hitos | Factura emitida, nota de crédito y pago |

> [!info] No duplica
> El cobro lleva en sus notas el id del abono de Monday. Si ya existe en Laudus no crea otro: solo completa lo que faltaba.

## Secretos

`GOOGLE_OAUTH_PLANILLAS_JSON` en GitHub. En el PC, `laudus-flows/google-oauth-planillas`.

Usa el token de [[Renovar token Laudus]].
