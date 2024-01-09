# Documentación de análisis del sistema

## Diagrama de casos de uso

Cuando mencionamos "gestionar" en el contexto del sistema, se espera que contenga los métodos CRUD, que son las operaciones básicas utilizadas en la gestión de datos. Estas serán:

1. **Crear (Create)**: Crear nuevos registros o elementos en la base de datos.
2. **Leer (Read)**: Leer o recuperar información existente de la base de datos.
3. **Actualizar (Update)**: Modificar o actualizar registros existentes en la base de datos.
4. **Eliminar (Delete)**: Eliminar registros o elementos de la base de datos.

![[https://github.com/davidbp10/iw2023-2024-TelefonUCA/tree/main/docs/diagrams/img/diagrama_cu.png|alt=Diagrama de casos de uso]]

## Documentación del Diagrama de Casos de Uso del Front Office

### Descripción General
El diagrama de casos de uso del Front Office describe las interacciones del cliente con el sistema Front Office, que forma parte del sistema global de la empresa de telecomunicaciones. El actor principal es el Cliente, quien utiliza el sistema para realizar diversas operaciones relacionadas con su servicio de telecomunicaciones.

### Actores:
#### 1. Cliente
   - **Tipo:** Usuario del sistema

### Casos de uso:
#### 1. Adquirir una Línea
- **Actor Principal:** Cliente
- **Descripción:** Permite al cliente adquirir una nueva línea de telecomunicaciones.

#### 2. Gestionar su Contrato
- **Actor Principal:** Cliente
- **Descripción:** Permite al cliente gestionar las condiciones y términos de su contrato de servicio.

#### 3. Gestionar sus Líneas
- **Actor Principal:** Cliente
- **Descripción:** Permite al cliente gestionar las líneas asociadas a su cuenta, incluyendo la adición y eliminación de líneas.

#### 4. Consultar Volumen Mensual
- **Actor Principal:** Cliente
- **Descripción:** Permite al cliente consultar el volumen de uso mensual de su servicio.

#### 5. Consultar SMS
- **Actor Principal:** Cliente
- **Descripción:** Permite al cliente consultar el historial de mensajes de texto (SMS) enviados y recibidos.

#### 6. Consultar Consumo de Datos
- **Actor Principal:** Cliente
- **Descripción:** Permite al cliente consultar el consumo de datos de su servicio.

#### 7. Consultar y Descargar Facturas en PDF
- **Actor Principal:** Cliente
- **Descripción:** Permite al cliente consultar y descargar sus facturas mensuales en formato PDF.

#### 8. Realizar Consulta
- **Actor Principal:** Cliente
- **Descripción:** Permite al cliente realizar consultas generales sobre su servicio, incluyendo información específica y asistencia.

#### 9. Asignar características adicionales
- **Actor Principal:** Cliente
- **Descripción:** Permite al cliente activar características adicionales como activar las opciones como roaming, compartir datos entre líneas o bloquear números especiales.


### Flujo Principal

1. El Cliente accede al sistema Front Office.
2. El sistema presenta las opciones disponibles para el cliente.
3. El Cliente selecciona una de las siguientes opciones:

   - **Adquirir una Línea:**
     - Permite al cliente adquirir una nueva línea de telecomunicaciones.

   - **Gestionar su Contrato:**
     - Permite al cliente gestionar las condiciones y términos de su contrato de servicio.

   - **Gestionar sus Líneas:**
     - Permite al cliente gestionar las líneas asociadas a su cuenta, incluyendo la adición y eliminación de líneas.

   - **Consultar Volumen Mensual:**
     - Permite al cliente consultar el volumen de uso mensual de su servicio.

   - **Consultar SMS:**
     - Permite al cliente consultar el historial de mensajes de texto (SMS) enviados y recibidos.

   - **Consultar Consumo de Datos:**
     - Permite al cliente consultar el consumo de datos de su servicio.

   - **Consultar y Descargar Facturas en PDF:**
     - Permite al cliente consultar y descargar sus facturas mensuales en formato PDF.

   - **Realizar Consulta:**
     - Permite al cliente realizar consultas generales sobre su servicio, incluyendo información específica y asistencia.

   - **Asignar Características Adicionales:**
     - Permite al cliente activar características adicionales, como opciones de roaming, compartir datos entre líneas o bloquear números especiales.
4. El sistema procesa la opción seleccionada por el cliente y realiza las acciones correspondientes.
5. El flujo principal concluye y el sistema muestra la interfaz correspondiente al resultado de la acción realizada por el cliente. 
### Extensiones
- Los casos de uso (Gestionar su Contrato, Gestionar sus Líneas, Consultar Volumen Mensual, Consultar SMS, Consultar Consumo de Datos, Consultar y Descargar Facturas en PDF, Realizar Consulta) pueden extenderse desde el caso de uso principal (Adquirir una Línea) para proporcionar funcionalidades adicionales al cliente, según sea necesario.



Incluir la foto del diagrama
![Diagrama de Casos de Uso del Front Office](docs/diagrams/UCDiagramFrontOffice.svg)

## Documentación del Diagrama de Casos de Uso del Back Office

### Descripción General
El diagrama de casos de uso del Back Office describe cómo los empleados interactúan con el sistema Back Office, que forma parte del sistema global de la empresa. Los actores principales son Ventas y Marketing, Atención al Cliente y Finanzas, quienes utilizan el sistema para llevar a cabo tareas específicas.

### Actores:
#### 1. Ventas y Marketing
   - **Tipo:** Empleado
   - **Funciones:** Gestionar contratos

#### 2. Atención al Cliente
   - **Tipo:** Empleado
   - **Funciones:** Gestionar clientes y atender consultas

#### 3. Finanzas
   - **Tipo:** Empleado
   - **Funciones:** Generar facturas y enviar facturas

### Casos de uso:
#### 1. Gestionar Contratos
- **Actor Principal:** Ventas y Marketing
- **Descripción:** Permite a los empleados de Ventas y Marketing gestionar contratos relacionados con los servicios de fibra, móvil, fijo o combinados.

#### 2. Gestionar Clientes
- **Actor Principal:** Atención al Cliente
- **Descripción:** Permite a los empleados de Atención al Cliente administrar la información de los clientes.

#### 3. Atender Consultas
- **Actor Principal:** Atención al Cliente
- **Descripción:** Permite a los empleados de Atención al Cliente atender consultas realizadas por los clientes, ya sea online u offline.

#### 4. Generar Facturas
- **Actor Principal:** Finanzas
- **Descripción:** Permite a los empleados de Finanzas generar facturas para los servicios contratados por los clientes.

#### 5. Enviar Facturas
- **Actor Principal:** Finanzas
- **Descripción:** Permite a los empleados de Finanzas enviar las facturas generadas a los clientes, posiblemente en formato PDF.

### Flujo Principal
1. Los empleados de Ventas y Marketing, Atención al Cliente y Finanzas acceden al sistema Back Office.
2. El sistema presenta las opciones disponibles para cada departamento.
3. **Ventas y Marketing:**
   - Gestionar contratos: Permite al departamento gestionar características y tarifas de servicios prestados.
4. **Atención al Cliente:**
   - Gestionar clientes: Permite al departamento gestionar la información de los clientes.
   - Atender consultas: Permite al departamento atender consultas y reclamaciones enviadas por los clientes.
5. **Finanzas:**
   - Generar facturas: Permite al departamento generar facturas para los servicios contratados.
   - Enviar facturas: Permite al departamento enviar las facturas generadas a los clientes.

### Extensiones
- Si algún departamento decide no realizar ninguna acción específica, el caso de uso finaliza para ese departamento sin cambios en la información.


Incluir la foto del diagrama
![Diagrama de Casos de Uso del Back Office](docs/diagrams/UCDiagramBackOffice.svg)


## Modelo Conceptual de Datos

## Modelo Conceptual de Datos

### Descripción del Modelo Conceptual de Datos

Este modelo conceptual de datos representa las entidades clave y sus relaciones en el sistema de telecomunicaciones. A continuación, se detalla cada entidad y su significado, así como las relaciones entre ellas.

### Entidades

#### Usuario
- **ID de usuario (PK):** Identificador único del usuario.
- **Nombre de usuario:** Nombre de acceso del usuario al sistema.
- **Nombre:** Nombre del usuario.
- **Apellido:** Apellido del usuario.
- **Email:** Dirección de correo electrónico del usuario.
- **Rol:** Rol que desempeña el usuario en el sistema.
- **Relaciones:**
  - Tiene una relación "1 a muchos" con la entidad Rol.
  - Tiene una relación "1 a muchos" con la entidad Contrato.

#### Rol
- **Valor (PK):** Valor que identifica de manera única el rol.

#### Contrato
- **ID de contrato (PK):** Identificador único del contrato.
- **ID de usuario (FK):** Clave foránea que referencia al Usuario asociado al contrato.
- **Duración del contrato:** Duración en meses del contrato.
- **Fecha de inicio:** Fecha de inicio del contrato.
- **Fecha de fin:** Fecha de finalización del contrato.
- **Datos compartidos:** Indica si el contrato tiene datos compartidos.
- **Relaciones:**
  - Compuesto por una relación "1 a muchos" con la entidad Línea de Cliente.
  - Tiene una relación "1 a muchos" con la entidad Factura.

#### Factura
- **ID de factura (PK):** Identificador único de la factura.
- **Relaciones:**
  - A una relación "1 a muchos" con la entidad Contrato.

#### Línea
- **ID de línea (PK):** Identificador único de la línea.
- **Nombre de línea:** Nombre descriptivo de la línea.
- **Descripción:** Información adicional sobre la línea.
- **Precio por minuto:** Precio por minuto de llamadas.
- **Precio por Megabyte:** Precio por Megabyte de datos.
- **Duración mínima:** Duración mínima del contrato asociado a la línea.
- **Minutos gratis:** Minutos gratuitos incluidos en la línea.
- **Megabytes gratis:** Megabytes gratuitos incluidos en la línea.
- **Relaciones:**
  - Tipo una relación "1 a muchos" con la entidad Línea de Cliente.

#### Línea de Cliente
- **ID de línea de cliente (PK):** Identificador único de la línea de cliente.
- **ID de contrato (FK):** Clave foránea que referencia al Contrato asociado a la línea de cliente.
- **ID de línea (FK):** Clave foránea que referencia a la Línea asociada a la línea de cliente.
- **Número de teléfono:** Número de teléfono asociado a la línea de cliente.
- **Roaming:** Indica si la línea de cliente tiene habilitado el roaming.
- **Precio por minuto:** Precio por minuto de llamadas asociado a la línea de cliente.
- **Precio por Megabyte:** Precio por Megabyte de datos asociado a la línea de cliente.
- **Minutos gratis:** Minutos gratuitos incluidos en la línea de cliente.
- **Megabytes gratis:** Megabytes gratuitos incluidos en la línea de cliente.
- **Relaciones:**
  - Tiene una relación "1 a muchos" con la entidad Llamada.
  - Tiene una relación "1 a muchos" con la entidad Consumo de Datos.
  - Tiene una relación "1 a muchos" con la entidad Bloqueo de Número.
  - Tiene una relación "1 a muchos" con la entidad Reclamación.

#### Llamada
- **ID de llamada (PK):** Identificador único de la llamada.
- **Número de teléfono de origen (FK):** Clave foránea que referencia al número de teléfono de origen.
- **Número de teléfono de destino (FK):** Clave foránea que referencia al número de teléfono de destino.
- **Fecha:** Fecha de la llamada.
- **Duración:** Duración de la llamada.
- **Relaciones:**
  - Tiene una relación "1 a muchos" con la entidad Línea de Cliente.

#### Consumo de Datos
- **ID de consumo de datos (PK):** Identificador único del consumo de datos.
- **Número de teléfono (FK):** Clave foránea que referencia al número de teléfono asociado al consumo de datos.
- **Megabytes:** Megabytes consumidos.
- **Fecha:** Fecha del consumo de datos.
- **Relaciones:**
  - Pertenece a una relación "1 a muchos" con la entidad Línea de Cliente.

#### Reclamación
- **ID de reclamación (PK):** Identificador único de la reclamación.
- **ID de línea de cliente (FK):** Clave foránea que referencia a la línea de cliente asociada a la reclamación.
- **Estado (FK):** Clave foránea que referencia al estado actual de la reclamación.
- **Asunto:** Asunto de la reclamación.
- **Fecha:** Fecha de la reclamación.
- **Relaciones:**
  - Adquiere una relación "1 a muchos" con la entidad Mensaje de Reclamación.
  - Sobre una relación "1 a muchos" con la entidad Estado de Reclamación.
  - Tiene una relación "1 a muchos" con la entidad Línea de Cliente.

#### Mensaje de Reclamación
- **ID de mensaje (PK):** Identificador único del mensaje.
- **ID de reclamación (FK):** Clave foránea que referencia a la reclamación asociada al mensaje.
- **ID de mensaje padre (FK):** Clave foránea que referencia al mensaje padre (si existe).
- **Contenido:** Contenido del mensaje.
- **Fecha y hora:** Fecha y hora del mensaje.
- **Relaciones:**
  - Tiene una relación "1 a muchos" con la entidad Mensaje de Reclamación (Mensaje Padre).
  - Tiene una relación "1 a muchos" con la entidad Línea de Cliente.

#### Estado de Reclamación
- **Valor (PK):** Valor que identifica de manera única el estado de la reclamación.

#### Bloqueo de Número
- **ID de bloqueo (PK):** Identificador único del bloqueo de número.
- **Número de teléfono del bloqueador (FK):** Clave foránea que referencia al número de teléfono que realiza el bloqueo.
- **Número de teléfono del bloqueado (FK):** Clave foránea que referencia al número de teléfono que es bloqueado.
- **Relaciones:**
  - Tiene una relación "1 a muchos" con la entidad Línea de Cliente.




![Modelo Conceptual de Datos](https://raw.githubusercontent.com/davidbp10/iw2023-2024-TelefonUCA/78322904002e07f91b6151c4809d6cd7a3165aca/docs/diagrams/ConceptualDataModel.svg?token=AX4QDMKU2F4XRD6D6TY6O3TFTKCW4)


![Modelo Conceptual de Datos](docs/diagrams/ConceptualDataModel.svg)



## Modelo de interfaz de usuario y navegación
ToDo