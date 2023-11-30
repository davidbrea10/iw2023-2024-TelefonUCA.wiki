# Documentación de análisis del sistema

## Diagrama de casos de uso
ToDo
## Modelo conceptual
```mermaid
graph TD
  subgraph "Front-Office para Clientes"
    Consultar_Servicios
    Contratar_o_Cambiar_Servicios
    Consultar_Volumen_Mensual
    Consultar_Desglose
    Descargar_Facturas
    Activar_Opciones
    Enviar_Consultas_Reclamaciones
  end

  subgraph "Back-Office para Empleados"
    Gestionar_Caracteristicas
    Gestionar_Tarifas
    Gestionar_Contratos
    Atender_Consultas_Reclamaciones
    Generar_Facturas
    Enviar_Facturas
  end

  subgraph "Sistema"
    Canalizar_Consultas_Reclamaciones
  end

  Consultar_Servicios --> Canalizar_Consultas_Reclamaciones
  Contratar_o_Cambiar_Servicios --> Canalizar_Consultas_Reclamaciones
  Consultar_Volumen_Mensual --> Canalizar_Consultas_Reclamaciones
  Consultar_Desglose --> Canalizar_Consultas_Reclamaciones
  Descargar_Facturas --> Canalizar_Consultas_Reclamaciones
  Activar_Opciones --> Canalizar_Consultas_Reclamaciones
  Enviar_Consultas_Reclamaciones --> Canalizar_Consultas_Reclamaciones

  Gestionar_Caracteristicas --> Canalizar_Consultas_Reclamaciones
  Gestionar_Tarifas --> Canalizar_Consultas_Reclamaciones
  Gestionar_Contratos --> Canalizar_Consultas_Reclamaciones
  Atender_Consultas_Reclamaciones --> Canalizar_Consultas_Reclamaciones
  Generar_Facturas --> Canalizar_Consultas_Reclamaciones
  Enviar_Facturas --> Canalizar_Consultas_Reclamaciones
```

## Modelo de interfaz de usuario y navegación
ToDo