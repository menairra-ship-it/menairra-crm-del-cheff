# CRM Productos Del Cheff

CRM de ventas y reparto en un solo archivo HTML. No necesita servidor ni instalación.

## Funciones

- **Caja del día**: registra cada venta y cada gasto (compras, gas, sueldos, alquiler...) con su monto, categoría, detalle y forma de pago. Muestra lo vendido, lo gastado, la ganancia y el efectivo neto del día, y el acumulado de la semana, el mes y el año. Los pedidos entregados del CRM se pueden pasar a la caja con un botón
- **Gráficos de caja**: ventas y gastos por día, semana, mes o año, con comparación contra el periodo anterior y contra el año pasado, ganancia de cada periodo, ventas y gastos mes a mes contra el año anterior, y ventas y gastos por categoría. Si el periodo aún no termina, se compara con los mismos días del periodo anterior
- **Tablero de ventas**: embudo por etapas (Prospecto → Contactado → Cotización → Negociación → Cliente activo / Perdido)
- **Contactos**: alta, edición y eliminación de clientes
- **Pedidos y reparto**: pedidos por día, reparto por zonas, repartidores y envío de la ruta por WhatsApp
- **Recordatorios**: tareas de seguimiento
- **Datos de ejemplo**: clientes y pedidos basados en la encuesta B2B, y ventas y gastos de muestra desde el 1 de enero del año pasado; se quitan con "Quitar ejemplos y empezar con datos reales"
- **Métricas**: ventas de los últimos 6 meses, ventas por municipio, mejores clientes
- **Exportar a Excel** (incluye las hojas *Caja* y *Caja por mes*) y **Respaldo / Restaurar** de los datos

## Uso

Abre `index.html` en el navegador.

Los datos se guardan en el `localStorage` del navegador, así que solo existen en ese equipo y ese navegador. Usa **Respaldo** con regularidad para no perderlos.

## Publicar con GitHub Pages

En el repositorio ve a **Settings → Pages**, elige la rama `main` y la carpeta `/ (root)`. Así el CRM queda disponible en https://menairra-ship-it.github.io/menairra-crm-del-cheff/.

## Seguridad

- **Política de seguridad de contenido (CSP):** la página no puede cargar scripts de otros sitios ni enviar datos a internet. Lo único que sale es el mensaje de WhatsApp que tú decides enviar.
- **Protección contra código malicioso (XSS):** todo lo que se muestra se escapa, y los datos que vienen del navegador o de un respaldo se limpian antes de usarse.
- **Restaurar respaldos:** se revisa la estructura del archivo y su tamaño, que no puede pasar de 10 MB.
- **Antisecuestro de clics:** la página no se deja meter dentro de otro sitio.
- **Datos privados:** los datos nunca se suben a GitHub; viven solo en el navegador de cada dispositivo. No subas tus archivos de respaldo (`.json`) al repositorio.
