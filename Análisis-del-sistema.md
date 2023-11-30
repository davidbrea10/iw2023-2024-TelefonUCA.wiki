# Documentación de análisis del sistema

## Diagrama de casos de uso
ToDo
## Modelo conceptual
```mermaid
graph TD
  subgraph "Usuario"
    Consultar_Servicios
    Contratar_Cambiar_Servicios
    Consultar_Volumen_Mensual
    Consultar_Desglose
    Descargar_Facturas
    Activar_Opciones
    Enviar_Consultas_Reclamaciones
  end

  subgraph "Sistema"
    Canalizar_Consultas_Reclamaciones
  end

  subgraph "Departamento de Ventas y Marketing"
    Gestionar_Caracteristicas
    Gestionar_Tarifas
  end

  subgraph "Departamento de Atención al Cliente"
    Gestionar_Contratos
    Atender_Consultas_Reclamaciones
  end

  subgraph "Departamento de Finanzas"
    Generar_Facturas
    Enviar_Facturas
  end

  Consultar_Servicios --> Canalizar_Consultas_Reclamaciones
  Contratar_Cambiar_Servicios --> Canalizar_Consultas_Reclamaciones
  Consultar_Volumen_Mensual --> Canalizar_Consultas_Reclamaciones
  Consultar_Desglose --> Canalizar_Consultas_Reclamaciones
  Descargar_Facturas --> Canalizar_Consultas_Reclamaciones
  Activar_Opciones --> Canalizar_Consultas_Reclamaciones
  Enviar_Consultas_Reclamaciones --> Canalizar_Consultas_Reclamaciones

  Gestionar_Caracteristicas --> Canalizar_Consultas_Reclamaciones
  Gestionar_Tarifas --> Canalizar_Consultas_Reclamaciones
  Gestionar_Contratos --> C
```

## Modelo de interfaz de usuario y navegación
ToDo