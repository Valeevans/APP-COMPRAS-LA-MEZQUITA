[LEEME - Instalacion.md](https://github.com/user-attachments/files/36571256/LEEME.-.Instalacion.md)
# Stock La Mezquita: cómo instalarla

## Para probar ya (modo demo)
Abrí `index.html` en la tablet o en la compu, o subilo tal cual a GitHub Pages.
- Funciona sin conexión a ninguna planilla.
- Los datos quedan guardados **solo en ese dispositivo**.
- La contraseña de Administración es `mezquita`.
- Trae cargados los productos y el stock de la planilla actual de vencimientos, los proveedores del L-CO-001 y el historial de evaluaciones de agosto de 2026.

## Puesta en marcha real (Google Sheets + Apps Script)
1. **Planilla:** subí `Stock La Mezquita - Base de datos.xlsx` a Google Drive. Abrila con Google Sheets y usá *Archivo → Guardar como Hoja de cálculo de Google*.
2. **Script:** en esa hoja, abrí *Extensiones → Apps Script* y borrá lo que trae.
   - Pegá todo `Code.gs`.
   - En *Configuración del proyecto*, poné la zona horaria **America/Argentina/Buenos_Aires**.
3. **Contraseña:** en la línea `var NUEVA_CLAVE = '...'` escribí la contraseña de Tamara.
   - Ejecutá `configurarHojas`. La primera vez pide permisos: aceptalos.
   - Si después hay que cambiar la contraseña, se cambia la línea y se ejecuta `cambiarClave`.
4. **Alerta por mail:** ejecutá `crearAlertaDiaria`. Desde ese momento llega todos los días a las 7 h un mail con vencimientos urgentes y stock bajo el mínimo. El mail de destino se carga en *Administración → Configuración* de la app.
5. **Publicar:** *Implementar → Nueva implementación → Aplicación web*.
   - Ejecutar como: **Yo**.
   - Quién tiene acceso: **Cualquier usuario**.
   - Copiá la URL que termina en `/exec`.
6. **Conectar la app:** en `index.html`, pegá esa URL en `var API_URL = '';` (arriba de todo, en CONFIGURACIÓN) y subilo a GitHub Pages.
7. **Tablet:** abrí la página en la tablet y, desde el navegador, usá *Agregar a pantalla de inicio* para que quede como una app.

> Cada vez que se cambia `Code.gs` hay que publicar una nueva versión: *Implementar → Administrar implementaciones → Editar → Nueva versión*.

## Qué hace cada hoja
| Hoja | Contenido |
|---|---|
| Productos | Catálogo: categoría, sector, unidad, criterio de vencimiento, vida útil, stock mínimo y proveedor habitual |
| Proveedores | Solo los que están en **Aprobado** se pueden elegir para comprar |
| Documentos | Documentación de cada proveedor: si la tiene, vencimiento y referencia o archivo |
| Evaluaciones | Evaluaciones de proveedores (excluyentes E1/E2, puntajes, resultado y próxima fecha). Incluye el historial de agosto de 2026 |
| Lotes | Stock real por lote, con saldo y vencimiento |
| Movimientos | Registro de ingresos, egresos, traslados, descartes, rechazos y ajustes, con remito, N° de pedido, resultado de los controles de recepción, quién lo hizo y cuándo. **Es el registro para auditoría** |
| Pedidos | Pedidos de compra (una fila por producto, agrupadas por N° de pedido): envío, cantidad recibida, remito y quién recibió |
| Usuarios | Personal que aparece en la tablet |
| Config | Sectores, criterios de vencimiento, mail de alertas y tiempo de cierre de sesión |

Los datos se editan desde la app, no a mano en la planilla.
