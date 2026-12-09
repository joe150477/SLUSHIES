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
- Antes: v43 cupo perros; v42 fix conteo por cantidad + grados Prek/Preesc.

## PENDIENTE
1. Celular: cerrar/reabrir la app hasta que diga **v45**.
2. Ofrecido a Joe (respondió "SI" ambiguo): filtro **"solo externos"** para ver el vacacional aparte — por confirmar.
3. Sin procesar: audio WhatsApp 9-dic (`~/Downloads/WhatsApp Audio 2026-12-09 at 09.07.33.opus`) — falta herramienta de transcripción; preguntado a Joe.

## Reglas
- Probar de verdad antes de declarar hecho. Precio en `firebase-config.js`; subir APP_VERSION e `sw.js` a la par.
