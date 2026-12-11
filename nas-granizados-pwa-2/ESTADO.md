# ESTADO — Munchies NAS (PWA snacks escolar)

PWA de pedidos/entrega de snacks (NAS). Productos: slushies, brownies, crispetas, combo pop,
aguita, agua, hot dogs, sánduche combo. Sync Firebase; PIN 1987; auto-update por versión.
Repo `joe150477/SLUSHIES` → Pages https://joe150477.github.io/SLUSHIES/nas-granizados-pwa-2/

## Archivos clave
- `index.html` — TODO (UI+lógica+CSS). `PRODUCTS` (precios desde firebase-config). Vistas
  (calendario/día/entrega/pedidos/resumen) filtran por `state.activeProduct`. Resumen es por mes.
- `firebase-config.js` — Firebase + precios (UNIT/BROWNIE/COMBO/COMBO_POP/POP/AGUA/PERRO/BOTELLA) + `APP_PIN`.
- `sw.js` — cache `nas-granizados-vNN` (igual a APP_VERSION).
- `icons/*-flat.png` — íconos propios (scripts python en scratchpad).

## Despliegue (push)
- Por **SSH** (403 resuelto): alias `github-joe`, llave `~/.ssh/id_ed25519_joe150477`, remoto
  `git@github-joe:joe150477/SLUSHIES.git`. Yo puedo commitear y pushear directo.
- OJO: git en `~/Documents` es LENTO (iCloud); el push suele tardar >120s → usar background.
  El plugin auto-commitea `ESTADO.md` → puede chocar por lock; commitear mis archivos aparte.

## DESPLEGADO ✅ v45 (4 dic 2026)
- **Quitado el "modo vacacional por fechas"** (causaba el bug). Ahora botón **"👤 Externo"** en
  *Agregar pedido* (cualquier día): eliges producto real + cantidad + precio (autollenado, editable),
  pagado/entregado → guarda `external:true` con **producto real** y `price`. **Cuenta en el mes**
  como ese producto. `orderTotal` usa `o.price` si existe (override). Productos `manual` ocultos del selector.
- **AUDITORÍA/FIX noviembre**: 42 pedidos quedaban mal como `product:'vacacional'` (24–30 nov y 2–3 dic);
  los **reclasifiqué** en Firebase a slushie/pop con cantidad deducida del precio, `external:true`.
  **Nov real: granizados 55 (mostraba 37), perros 63, crispetas 10, agua 3. Total $1.011.000, por cobrar $153.000.**
- **v46 (9 dic)**: **Crispetas a $5.000** (`POP_PRICE` 2500→5000; estaba a 2500 desde 26-oct).
  Déficit crispetas = **$40.000**: 10 pedidos de hoy (externo, autollenó 2500) → corregidos a $5000
  en Firebase (+$25.000); 6 de octubre (sin `price`) cuentan a 5000 por el cambio de precio
  (+$15.000). **Joe confirmó: crispetas SIEMPRE fueron $5.000** → octubre correcto; déficit $40.000
  recuperado. Crispetas por mes: oct 6=$30.000, nov 10=$50.000, dic 21=$105.000. Nov ya estaba a 5000.
- **v47-v48 (11 dic)**: producto **Donut $5.000** (`DONUT_PRICE`) con **ícono propio**
  `icons/donut-flat.png` (script `scratchpad/donut.py`, estilo plano rosado con chispas). Agregado a
  PRODUCTS y a las 3 listas fijas (dvList PR, dv-picker, DV) + al cache del SW. En vivo.
- Antes: v43 cupo perros; v42 fix conteo por cantidad + grados Prek/Preesc.

## PENDIENTE
1. Celular: cerrar/reabrir la app hasta que diga **v48**.
2. Ofrecido (por confirmar): filtro **"solo externos"** para ver el vacacional aparte.

## Reglas
- Probar de verdad antes de declarar hecho. Precio en `firebase-config.js`; subir APP_VERSION e `sw.js` a la par.
