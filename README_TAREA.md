 # Personalización Ficha de Empleado - ERPNext

## Objetivo
Agregar información de activos de la empresa dentro del formulario 
de Empleado usando únicamente Custom Fields.

## Campos Agregados al DocType Employee

| Campo                  | Tipo   | Detalles              |
|------------------------|--------|-----------------------|
| Herramienta Asignada   | Link   | Options: Item         |
| Fecha de Entrega       | Date   |                       |
| Estado de la Herramienta | Select | Nuevo, Usado, Dañado |

## Configuración especial
- Estado de la Herramienta es obligatorio solo cuando se selecciona una herramienta.
- Mandatory Depends On: eval:doc.herramienta_asignada

## Archivos
- /backups/ - Backup de la base de datos exportado desde ERPNext
