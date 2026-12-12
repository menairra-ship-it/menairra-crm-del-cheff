# Control de ventas y gastos

Control diario de ventas y gastos para una tienda, en un solo archivo HTML. No necesita servidor, instalación ni internet. Es independiente del CRM Del Cheff: tiene sus propios datos.

## Uso

Abre `index.html` en el navegador (en la computadora o en el celular). Toca **Mi tienda**, arriba a la izquierda, para poner el nombre de tu negocio.

### Caja del día

- Elige **Venta** o **Gasto**, escribe el monto, la categoría, un detalle si quieres y la forma de pago, y toca **Agregar**.
- Categorías de venta: *Ventas en tienda, Pedidos y encargos, Otros ingresos*. Categorías de gasto: *Compras de mercadería, Alquiler, Luz, agua e internet, Sueldos, Transporte, Mantenimiento, Impuestos y permisos, Otros gastos*. Con **Otra categoría…** creas las tuyas.
- Muestra las ventas, los gastos, la ganancia y el **efectivo neto** del día (para cuadrar la caja), comparados con el mismo día de la semana anterior.
- Cada venta o gasto se puede **editar** o **eliminar**.
- Abajo está lo acumulado de la semana, el mes y el año.
- Con ‹ › o el calendario anotas en otro día.

### Gráficos

- Ventas y gastos por **día, semana, mes o año**, con comparación contra el periodo anterior y contra el año pasado. Si el periodo aún no termina, se compara con los mismos días del periodo anterior.
- Ganancia de cada periodo, ventas y gastos mes a mes contra el año anterior, y en qué categorías vendes y gastas más.
- Toca una barra para ver ese periodo. "Ver los números en tabla" muestra las cifras exactas.

### Datos de ejemplo

Mientras el control está vacío aparece **Ver con datos de ejemplo**, para ver cómo se llenan los gráficos. Se quitan con **Quitar ejemplos y empezar con mis datos**.

## Tus datos

- Se guardan en el `localStorage` del navegador, así que solo existen en ese equipo y en ese navegador.
- Usa **Respaldo** con regularidad: descarga un archivo `.json`. Con **Restaurar** lo cargas en otro equipo o después de borrar el navegador.
- **Exportar a Excel** descarga tres hojas: *Movimientos*, *Resumen por día* y *Resumen por mes*.
- No subas tus archivos de respaldo al repositorio.

## Seguridad

La página no carga nada de internet ni envía datos a ningún lado (política de seguridad de contenido). No se deja meter dentro de otro sitio. Todo lo que muestra se escapa, y los respaldos se revisan y se limpian antes de usarse (máximo 10 MB).
