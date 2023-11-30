# Documentación de análisis del sistema

## Diagrama de casos de uso
ToDo
## Modelo conceptual
```mermaid
graph TD
    A[Usuario] -->|Contratar/Cambiar servicios| B((Sistema))
    A -->|Consultar volumen y desglose| B
    A -->|Descargar facturas| B
    A -->|Activar opciones (roaming, compartir datos, bloquear números)| B
    A -->|Realizar consultas/reclamaciones| B
    C[Departamento de Ventas y Marketing] -->|Gestionar características y tarifas de los servicios| B
    D[Departamento de Atención al Cliente] -->|Gestionar contratos y atender consultas/reclamaciones| B
    E[Departamento de Finanzas] -->|Generar y enviar facturas| B

```

## Modelo de interfaz de usuario y navegación
ToDo