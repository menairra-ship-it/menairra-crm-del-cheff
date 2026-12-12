# CRM Productos Del Cheff

CRM de ventas y reparto en un solo archivo HTML. No necesita servidor ni instalación.

## Funciones

- **Tablero de ventas**: embudo por etapas (Prospecto → Contactado → Cotización → Negociación → Cliente activo / Perdido)
- **Contactos**: alta, edición y eliminación de clientes
- **Pedidos y reparto**: pedidos por día, reparto por zonas, repartidores y envío de la ruta por WhatsApp
- **Recordatorios**: tareas de seguimiento
- **Datos de ejemplo**: basados en la encuesta B2B; se quitan con "Quitar ejemplos y empezar con datos reales"
- **Métricas**: ventas de los últimos 6 meses, ventas por municipio, mejores clientes
- **Exportar a Excel** y **Respaldo / Restaurar** de los datos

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

## Control de ventas y gastos (otra tienda)

La carpeta [`control-ventas/`](control-ventas/) tiene un control de ventas y gastos independiente de este CRM, para otra tienda. Tiene sus propios datos y su propio respaldo. Con GitHub Pages queda en https://menairra-ship-it.github.io/menairra-crm-del-cheff/control-ventas/.
