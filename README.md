# CronoExcel — Cronogramas del Depósito de Farmacia

Aplicación web para armar el cronograma mensual de turnos del personal de un depósito de farmacia y exportarlo listo para imprimir o compartir. Reemplaza el armado manual de la planilla en Excel.

Se usa en un depósito real y se puede instalar en la computadora o el celular como app (PWA).

## Qué hace

- **Asistente por pasos:** configuración general del mes, gestión de empleados y vista previa del cronograma.
- **Turnos y francos:** horarios de trabajo, francos y licencias (L.A.R.), con feriados marcados en el calendario.
- **Gestión de empleados:** alta, búsqueda, orden con arrastrar y soltar, y avisos cuando falta un dato.
- **Exportación:** a Excel (.xlsx) con el formato de la planilla original y a PDF para compartir.
- **Guardado en la nube:** inicio de sesión y guardado de cronogramas y del listado de empleados en Firebase.
- **Comodidades:** deshacer y rehacer, resumen de horas, vista compacta y tema claro u oscuro.
- **Instalable y offline:** manifest y service worker para usarla como app.

## Tecnologías

JavaScript · HTML · CSS · Firebase (Authentication y Firestore) · ExcelJS · jsPDF · SortableJS · PWA

## Cómo correrla

No necesita compilación. Desde la carpeta del proyecto:

```bash
python -m http.server 8080
```

y abrí <http://localhost:8080>. En Windows también podés usar `Actualizar_App.bat`.

Para usar tu propio proyecto de Firebase, reemplazá el objeto `firebaseConfig` en `app.js` y configurá las reglas de Firestore para que solo los usuarios autenticados puedan leer y escribir.

## Estructura

```
index.html      interfaz y pasos del asistente
app.js          lógica del cronograma, exportación y Firebase
index.css       estilos
manifest.json   configuración de la app instalable
sw.js           service worker (uso sin conexión)
```
