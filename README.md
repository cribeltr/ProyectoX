# HHHA — Gestión de Mantención de Equipamiento Médico

Aplicación web de una sola página (**`app.html`**) para gestionar la mantención
**preventiva (MP)** y **correctiva** del equipamiento médico de un hospital:
inventario de equipos, carta gantt de programación PMP, ciclos correctivos,
pendientes/tareas, asignaciones por ejecutor y conciliación con el maestro.

## Uso

Abre **`app.html`** en un navegador (Chrome recomendado). No requiere servidor:
funciona como archivo local. Los datos se guardan en `localStorage` del navegador.

> ⚠️ Chrome guarda los datos por **ruta del archivo**. Si mueves `app.html` a otra
> carpeta, la app arranca vacía. Usa el botón **💾 Backup** para descargar tu
> respaldo JSON y **📥** para reimportarlo.

### Barra superior
| Botón | Acción |
|-------|--------|
| ☰ | Mostrar/ocultar el menú lateral |
| 📊 | Exportar a Excel (requiere SheetJS) |
| 💾 | Descargar backup JSON |
| 📥 | Importar backup JSON |
| 🌞 / 🌙 | Cambiar tema claro/oscuro |
| ↺ | Resetear a datos iniciales |

Atajos: **Ctrl/Cmd + K** o **`/`** abren el buscador rápido de equipos.

## Arquitectura

`app.html` es **autocontenido**: incluye el sistema de diseño (CSS, tema claro/oscuro),
el scaffold HTML que la lógica espera (`#nav`, `#main`, `#modal-root`, `#toast-root`,
el grabador de sesión, etc.) y toda la lógica de la aplicación en JavaScript.

- **Dependencias** (vía CDN, con guardas: si no cargan, la app sigue funcionando sin
  Excel/compresión): [SheetJS](https://sheetjs.com) y
  [lz-string](https://github.com/pieroxy/lz-string).
- **Datos iniciales (`SEED`)**: el archivo incluye un set de **demostración** (14
  equipos de UCI, Pabellón, Urgencias, Imagenología, Laboratorio y Neonatología, con
  eventos MP, ciclos y pendientes de ejemplo). En producción este `SEED` se reemplaza
  por el `seed.json` real (≈893 equipos).

## Vistas principales

- **Resumen** — KPIs, MP del año por mes/resultado, equipos por servicio, MP del mes por
  ejecutor y alertas >30 días.
- **Buscar equipos** — planilla filtrable/ordenable; clic en una fila abre la ficha.
- **Ficha del equipo** — datos, carta gantt PMP, historial de eventos, pendientes y ciclos.
- **Pendientes** — gestión de documentos/firmas/reprogramaciones/tareas.
- **Asignaciones** — reparto de MP del mes por ejecutor.
- **Conciliación** — resolución de conflictos contra el maestro.
