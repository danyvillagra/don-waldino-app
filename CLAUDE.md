# Don Waldino – App de ventas y stock

Contexto para Claude (Claude Code o chat). Leer esto antes de modificar la app.

## Qué es
App web instalable (PWA) para registrar ventas, stock y rendiciones de **Don Waldino Picantes**, sincronizada con Google Sheets.
- Dueño: Dany. Encargada de ventas: Jazmín Rodríguez. Waldi: socio/producción.
- App publicada: https://danyvillagra.github.io/don-waldino-app/
- Repositorio: https://github.com/danyvillagra/don-waldino-app (rama `main`, GitHub Pages desde la raíz)

## Fuente oficial del programa
- **Este repositorio es la única fuente oficial.** La carpeta local de Antigravity (`C:\Users\dany0\.gemini\antigravity\scratch\don-waldino-app`) quedó desactualizada (versión del 04/11): **nunca subir archivos desde ahí**, se perderían la sincronización y la app instalable.
- Archivos: `index.html` (app), `manifest.webmanifest` + `sw.js` + `icons/` (app instalable), `img/` (fotos de productos).

## Cómo publicar un cambio
1. Partir SIEMPRE del `index.html` actual de este repositorio (`main`).
2. Editar y probar en navegador (sin errores de consola, vista de celular).
3. Commit en `main`. GitHub Pages publica en 1–2 minutos; el service worker busca `index.html` primero en internet, así que los cambios se ven enseguida.
4. Si se cambian archivos precacheados (íconos, manifest), subir la versión de `CACHE` en `sw.js` (hoy `dw-app-v2`).
5. Verificar en https://danyvillagra.github.io/don-waldino-app/?v=<algo>.

## Datos
- Cada dispositivo guarda una copia en `localStorage` (claves con prefijo `dw_`) y el módulo `DWSync` la sincroniza con la planilla *Don Waldino – Base de datos App Ventas* (Drive de donwaldinopicantes@gmail.com) vía Apps Script (`SYNC_URL` en `index.html`).
- Cada dispositivo se conecta una vez con nombre + clave de sincronización (la tiene Dany). Pestañas de la planilla: `_sync` (copia exacta, no tocar), `Ventas` y `Stock` (solo lectura, se regeneran).
- Si dos dispositivos guardan a la vez, los cambios se combinan.
- Claves locales: `dw_products_v1`, `dw_sales_v1`, `dw_adjustments_v1`, `dw_aregua_v1` (viejo), `dw_aregua_v2` (Areguá actual), `dw_degusts_v1` (salidas sin venta), `dw_cierres_v1` (cierres de feria), `dw_trazas_efectivo_v1` (efectivo y pago de comisiones). Metadatos de sync: `dwsync_*`.
- Datos históricos cargados con "semillas" en el código (`HISTORICAL_FERIA_0310`, `AR_SEED`): se aplican solo si la clave no existe. Cambiar una semilla no altera datos ya guardados.
- Guía completa para usuarios: PDF *Don_Waldino_Sistema_Ventas_y_Stock.pdf* en el Drive de Don Waldino.

## Productos (código – precio)
001 Sriracha Gs 20.000 · 002 Mermelada Frutilla y Ají 40.000 · 003 Pasta de Ají 40.000 · 004 Aceite Oriental 40.000 · 005 Pickles chico 360 ml 40.000 · 006 Pickles grande 800 ml 60.000 · 007 Pasta de Ají y Morrones 40.000.
Packs: Promo 2x Sriracha 30.000 · Pack Completo 120.000 · Pack Clásico 90.000 · Pack Don Waldino 90.000 (descuentan sus componentes del stock).
Fotos en `img/<código>-*.webp` (mapa `PRODUCT_IMAGES`).

## Reglas del negocio (respetar siempre)
- **Comisiones de Jazmín:** Feria 15%, CP 10%. **Siempre se pagan por transferencia; nunca se descuentan del efectivo.**
- **Efectivo:** se entrega completo y debe ser rastreable: recaudado por Jazmín → entregado a (Dany/Waldi/otro) → depositado en cuenta Don Waldino (Banco Continental) = cerrado.
- **Feria (Plaza Italia, sábados):** mesa Gs 35.000 por feria, la paga Don Waldino (no sale de la caja de Jazmín). Cierre de feria con resumen igual al del 03/10.
- **Areguá (consignación):** comisión fija **Gs 5.000 por unidad**. El puesto transfiere el neto (ventas − comisión). Las entregas salen del stock central y pasan al stock del puesto. Ventas de Areguá se cargan como rendición (no desde "Vender").
- **Incentivo Areguá:** compromiso inicial Gs 400.000, cuenta separada; las ventas pueden aplicarse "a cuenta del incentivo".
- **Salidas sin venta:** Muestra, Gentileza, Devolución (reposición a cliente, descuenta stock), Degustación; disponibles en todas las bocas. Las de Areguá salen del stock del puesto.

## Pendientes conocidos (a nov 2026)
- Areguá: se rindieron 7 Pastas de Ají pero solo figuran 4 entregadas (diferencia −3, revisar).
- Areguá: faltan planillas con detalle de ventas 23–25/10 (Gs 95.000 neto) y 26–31/10 (Gs 200.000 neto).
- Confirmar interpretación: entrega "domingo 1" = 01/11/2026; "ventas 25 a 25 Oct" = 20–25/10.
- Feria 03/10: confirmar cómo se liquidó realmente la comisión (regla nueva vs. lo ocurrido).

## Estilo de trabajo
- Responder en español. Diseño mobile-first (Jazmín usa la app en el celular). Tailwind por CDN + íconos lucide (versión fija 0.469.0).
