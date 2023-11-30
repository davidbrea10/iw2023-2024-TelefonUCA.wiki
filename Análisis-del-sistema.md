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
    subgraph "Ventas y Marketing"
      Gestionar_Caracteristicas
      Gestionar_Tarifas
    end

    subgraph "Atencion al Cliente"
      Gestionar_Contratos
      Atender_Consultas_Reclamaciones
    end

    subgraph "Finanzas"
      Generar_Facturas
      Enviar_Facturas
    end
  end

  subgraph "Sistema"
    Canalizar_Consultas_Reclamaciones
  end

  "Front-Office para Clientes" --> Canalizar_Consultas_Reclamaciones : Consultas/Reclamaciones
  Canalizar_Consultas_Reclamaciones --> "Back-Office para Empleados" : Canalizar Consultas/Reclamaciones

```

## Modelo de interfaz de usuario y navegación
ToDo