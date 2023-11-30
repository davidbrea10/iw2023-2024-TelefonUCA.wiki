# Documentación de análisis del sistema

## Diagrama de casos de uso
ToDo
## Modelo conceptual
@startuml
actor Usuario
actor "Departamento de Ventas y Marketing" as DVM
actor "Departamento de Atencion al Cliente" as DAC
actor "Departamento de Finanzas" as DF

Usuario --> (Contratar/Cambiar servicios)
Usuario --> (Consultar volumen y desglose)
Usuario --> (Descargar facturas)
Usuario --> (Activar opciones)
Usuario --> (Realizar consultas/reclamaciones)

DVM --> (Gestionar características y tarifas de los servicios)
DAC --> (Gestionar contratos y atender consultas/reclamaciones)
DF --> (Generar y enviar facturas)
@enduml

## Modelo de interfaz de usuario y navegación
ToDo