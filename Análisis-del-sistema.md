# Documentación de análisis del sistema

## Diagrama de casos de uso
ToDo
## Modelo conceptual
```mermaid
usecaseDiagram
  :Usuario: --> (Consultar Servicios)
  :Usuario: --> (Contratar o Cambiar Servicios)
  :Usuario: --> (Consultar Volumen Mensual)
  :Usuario: --> (Consultar Desglose)
  :Usuario: --> (Descargar Facturas)
  :Usuario: --> (Activar Opciones)
  :Usuario: --> (Enviar Consultas/Reclamaciones)

  :Departamento de Ventas y Marketing: --> (Gestionar Características)
  :Departamento de Ventas y Marketing: --> (Gestionar Tarifas)

  :Departamento de Atención al Cliente: --> (Gestionar Contratos)
  :Departamento de Atención al Cliente: --> (Atender Consultas/Reclamaciones)

  :Departamento de Finanzas: --> (Generar Facturas)
  :Departamento de Finanzas: --> (Enviar Facturas)

```

## Modelo de interfaz de usuario y navegación
ToDo