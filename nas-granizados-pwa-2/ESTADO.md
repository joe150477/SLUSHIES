# ESTADO — Munchies NAS (PWA snacks escolar)

PWA de pedidos/entrega de snacks (NAS). Productos: slushies, brownies, crispetas, combo pop,
aguita, agua, hot dogs, sánduche, donut. Sync Firebase; PIN 1987; auto-update por versión.
Repo `joe150477/SLUSHIES` → Pages https://joe150477.github.io/SLUSHIES/nas-granizados-pwa-2/

## Archivos clave
- `index.html` — TODO (UI+lógica+CSS). `PRODUCTS` (precios desde firebase-config; cada uno con
  `unit`/`unitP`). Vistas filtran por `state.activeProduct`. Resumen es por mes. `owedOf`/`abonoOf`/`orderTotal`.
- `firebase-config.js` — Firebase + precios (UNIT/BROWNIE/COMBO/COMBO_POP/POP/AGUA/PERRO/BOTELLA/DONUT) + `APP_PIN`.
- `sw.js` — cache `nas-granizados-vNN` (= APP_VERSION). `icons/*-flat.png` íconos propios (python en scratchpad).

## Despliegue
- **SSH**: remoto `origin` = `git@github-joe:joe150477/SLUSHIES.git` (alias en ~/.ssh/config, llave
  `id_ed25519_joe150477`). Push: `git push origin HEAD:main`. OJO: git en ~/Documents LENTO (iCloud).
- Commitear mis archivos aparte de ESTADO.md (el plugin lo auto-commitea → choca por lock).
- Subir APP_VERSION (index) y cache de `sw.js` a la par. Validar JS con `node --check` antes de publicar.

## Historial (en vivo ✅)
- v42-43: fix conteo por cantidad, grados Prek/Preesc, cupo de perros.
- v45: quitado "vacacional por fechas" (causaba bug) → botón **"👤 Externo"** (producto real + `external:true` + `price`).
  Auditoría nov: reclasificados 42 pedidos mal marcados `vacacional`. Nov real: granizados 55, perros 63, crispetas 10.
- v46: **Crispetas $5.000** (POP_PRICE 2500→5000; mal desde 26-oct). Recuperado déficit $40.000. Joe: crispetas SIEMPRE $5.000.
- v47-48: producto **Donut $5.000** con ícono propio `donut-flat.png`.
- **v49 (20 dic)**: "Por cobrar" mes vs total diferenciado. Calendario muestra por cobrar **del mes visto**;
  Resumen agrega bloque **"Por cobrar · TOTAL acumulado"** + ecuación mes + meses anteriores.
- **v50 (21 dic)**: botón **"📷 Imagen de deudas"** en Resumen. PNG client-side en canvas (sin librerías,
  offline): deudas por mes→persona (nombre, grado/Externo, qué debe, saldo) + total + mayor deudor.
  Móvil `navigator.share` (WhatsApp); escritorio descarga. Funcs `collectDebtData`/`prodSummary`/`generateDebtImage`
  (act `gen-debts-img`). Probado en vivo con datos reales. También PNG manual en `~/Desktop/Deudas-Munchies-NAS-21dic2026.png`.

## PENDIENTE
1. Celular: cerrar/reabrir la app hasta que diga **v50**.
2. Cobrar deudas viejas **$120.500 atrasado**: $64.500 oct, $40.000 nov, $6.000 sep, $10.000 ago.
   Mayor deudora: **Anahí Hernández (3°) $58.000** (sep+oct+nov).

## Reglas
- Probar de verdad antes de declarar hecho. Botón `open` por entregable. Nunca ráfagas al sitio NAS (Firebase OK).
