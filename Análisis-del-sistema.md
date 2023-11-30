# Documentación de análisis del sistema

## Diagrama de casos de uso
ToDo
## Modelo conceptual
```mermaid
graph TD
  Usuario -->|Utiliza| FrontOffice
  FrontOffice -->|Canaliza| Sistema
  Sistema -->|Canaliza| BackOffice
  BackOffice -->|Gestiona| VentasMarketing
  BackOffice -->|Gestiona| AtencionCliente
  BackOffice -->|Gestiona| Finanzas

  subgraph Usuario
    ConsultarServicios
    ContratarCambiarServicios
    ConsultarVolumenMensual
    ConsultarDesglose
    DescargarFacturas
    ActivarOpciones
    EnviarConsultasReclamaciones
  end

  subgraph VentasMarketing
    GestionarCaracteristicas
    GestionarTarifas
  end

  subgraph AtencionCliente
    GestionarContratos
    AtenderConsultasReclamaciones
  end

  subgraph Finanzas
    GenerarFacturas
    EnviarFacturas
  end
```

## Modelo de interfaz de usuario y navegación
ToDo