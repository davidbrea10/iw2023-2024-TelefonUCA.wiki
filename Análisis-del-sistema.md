# Documentación de análisis del sistema

## Documentación del Diagrama de Casos de Uso del Front Office

### Descripción General
El diagrama de casos de uso del Front Office representa las interacciones entre el cliente y el sistema Front Office de la empresa de telecomunicaciones. El actor principal es el Cliente, quien utiliza diversas funciones del sistema para gestionar su servicio de telecomunicaciones.

### Actores:
#### 1. Cliente
   - **Tipo:** Usuario del sistema

### Casos de uso:
#### 1. Registro de Usuario
- **Actor Principal:** Cliente
- **Descripción:** Permite al cliente registrarse en el sistema proporcionando la información necesaria.

#### 2. Activación de Usuario
- **Actor Principal:** Cliente
- **Descripción:** Permite al cliente activar su cuenta de usuario después del registro.

#### 3. Adquirir un Nuevo Contrato
- **Actor Principal:** Cliente
- **Descripción:** Permite al cliente adquirir un nuevo contrato.

#### 4. Adquirir una Nueva Línea de Cliente
- **Actor Principal:** Cliente
- **Descripción:** Permite al cliente adquirir una nueva línea.

#### 5. Gestionar mis Contratos
- **Actor Principal:** Cliente
- **Descripción:** Permite al cliente gestionar sus contratos de líneas.

#### 6. Gestionar mis Líneas de Cliente
- **Actor Principal:** Cliente
- **Descripción:** Permite al cliente gestionar las líneas asociadas a su cuenta, incluyendo adición y eliminación.

#### 7. Consultar Volumen Mensual de Llamadas
- **Actor Principal:** Cliente
- **Descripción:** Permite al cliente consultar el volumen de llamadas realizado en un mes específico.

#### 8. Consultar Desglose de Llamadas
- **Actor Principal:** Cliente
- **Descripción:** Permite al cliente revisar detalladamente las llamadas realizadas y recibidas.

#### 9. Consultar Desglose de Consumo de Datos
- **Actor Principal:** Cliente
- **Descripción:** Permite al cliente revisar detalladamente el consumo de datos de su servicio.

#### 10. Consultar Volumen Mensual de Datos
- **Actor Principal:** Cliente
- **Descripción:** Permite al cliente consultar el volumen de datos utilizado en un mes específico.

#### 11. Consultar mis Facturas
- **Actor Principal:** Cliente
- **Descripción:** Permite al cliente revisar sus facturas mensuales.

#### 12. Descargar Factura en PDF
- **Actor Principal:** Cliente
- **Descripción:** Permite al cliente descargar una copia de su factura en formato PDF.

#### 13. Recibir Factura por Email
- **Actor Principal:** Cliente
- **Descripción:** Permite al cliente recibir su factura mensual por correo electrónico.

#### 14. Realizar Reclamación
- **Actor Principal:** Cliente
- **Descripción:** Permite al cliente presentar una reclamación sobre cualquier aspecto de su servicio.

#### 15. Consultar mis Reclamaciones
- **Actor Principal:** Cliente
- **Descripción:** Permite al cliente revisar el estado y la información relacionada con sus reclamaciones.

### Flujo Principal

1. El Cliente accede al sistema.
2. El sistema presenta las opciones disponibles para el cliente.
3. El Cliente selecciona una de las opciones de uso mencionadas anteriormente.
4. El sistema procesa la opción seleccionada y realiza las acciones correspondientes.
5. El flujo principal concluye, y el sistema muestra la interfaz correspondiente al resultado de la acción realizada por el cliente.


![Diagrama de Casos de Uso del Front Office](https://github.com/davidbp10/iw2023-2024-TelefonUCA/blob/8d402eb8a4ef73764d7e809778e91332b850b12f/docs/diagrams/UCDiagramFrontOffice.svg)

## Documentación del Diagrama de Casos de Uso del Back Office

### Descripción General
El diagrama de casos de uso del Back Office describe cómo los empleados interactúan con el sistema Back Office, que forma parte del sistema global de la empresa. Los actores principales son Ventas y Marketing, Atención al Cliente y Finanzas, quienes utilizan el sistema para llevar a cabo tareas específicas.

### Actores:
#### 1. Ventas y Marketing
   - **Tipo:** Empleado
   - **Funciones:** Gestionar líneas a ofertar

#### 2. Atención al Cliente
   - **Tipo:** Empleado
   - **Funciones:** Gestionar contratos, Gestionar líneas de cliente, Responder reclamación, Editar reclamación

#### 3. Finanzas
   - **Tipo:** Empleado
   - **Funciones:** Generar facturas, Enviar facturas

### Casos de Uso:
#### 1. Gestionar líneas a ofertar
- **Actor Principal:** Ventas y Marketing
- **Descripción:** Permite a los empleados de Ventas y Marketing gestionar las líneas ofertadas.

#### 2. Gestionar Contratos
- **Actor Principal:** Atención al Cliente
- **Descripción:** Permite a los empleados de Atención al Cliente gestionar contratos relacionados con los servicios de fibra, móvil o fijo.

#### 3. Gestionar Líneas de Cliente
- **Actor Principal:** Atención al Cliente
- **Descripción:** Permite a los empleados de Atención al Cliente administrar las líneas asociadas a la cuenta de un cliente.

#### 4. Responder Reclamación
- **Actor Principal:** Atención al Cliente
- **Descripción:** Permite a los empleados de Atención al Cliente responder a las reclamaciones realizadas por los clientes.

#### 5. Editar Reclamación
- **Actor Principal:** Atención al Cliente
- **Descripción:** Permite a los empleados de Atención al Cliente realizar ediciones en las reclamaciones existentes.

#### 6. Generar Facturas
- **Actor Principal:** Finanzas
- **Descripción:** Permite a los empleados de Finanzas generar facturas para los servicios contratados por los clientes.

#### 7. Enviar Facturas
- **Actor Principal:** Finanzas
- **Descripción:** Permite a los empleados de Finanzas enviar las facturas generadas a los clientes, posiblemente en formato PDF.

### Flujo Principal:
1. Los empleados de Ventas y Marketing, Atención al Cliente y Finanzas acceden al sistema Back Office.
2. El sistema presenta las opciones disponibles para cada departamento.
   - **Ventas y Marketing:**
     - Gestionar líneas a ofertar: Permite al departamento gestionar características y tarifas de servicios a ser ofertados.
   - **Atención al Cliente:**
     - Gestionar contratos: Permite al departamento gestionar contratos.
     - Gestionar líneas de cliente: Permite al departamento gestionar las líneas asociadas a las cuentas de los clientes.
     - Responder reclamación: Permite al departamento atender y responder a reclamaciones de los clientes.
     - Editar reclamación: Permite al departamento realizar ediciones en las reclamaciones existentes.
   - **Finanzas:**
     - Generar facturas: Permite al departamento generar facturas para los servicios contratados por los clientes.
     - Enviar facturas: Permite al departamento enviar las facturas generadas a los clientes.

### Extensiones:
- Si algún departamento decide no realizar ninguna acción específica, el caso de uso finaliza para ese departamento sin cambios en la información.




![Diagrama de Casos de Uso del Back Office](https://github.com/davidbp10/iw2023-2024-TelefonUCA/blob/8d402eb8a4ef73764d7e809778e91332b850b12f/docs/diagrams/UCDiagramBackOffice.svg)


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




![Modelo Conceptual de Datos](https://github.com/davidbp10/iw2023-2024-TelefonUCA/blob/8d402eb8a4ef73764d7e809778e91332b850b12f/docs/diagrams/ConceptualDataModel.svg)




## Modelo de interfaz de usuario y navegación

Este es un modelo de cómo se vería nuestro sistema.

Primero la navegación por la página inicial, el inicio de sesión, el registro de usuario y la activación mediante código.

![Modelo de interfaz de usuario y navegación1](https://github.com/davidbp10/iw2023-2024-TelefonUCA/blob/336980f9d8ce236237559c7521af404151d7592c/docs/diagrams/img/ModeloInterfazUsuarioNavegacion.png)

Como podemos ver en la siguiente imagen, los empleados de ventas y marketing tendrán una página donde van a poder añadir líneas a ofertar, los empleados de finanzas tienen una página de cuentas y los empleados de atención al cliente tienen las páginas de usuarios, contratos, nueva línea de cliente y responder tickets
![Modelo de interfaz de usuario y navegación2](https://github.com/davidbp10/iw2023-2024-TelefonUCA/blob/3d09ef304eade3117ce6817ef3aa28d0c89b3635/docs/diagrams/img/ModeloInterfazUsuarioNavegacion2.png)

![Modelo de interfaz de usuario y navegación3](https://github.com/davidbp10/iw2023-2024-TelefonUCA/blob/3d09ef304eade3117ce6817ef3aa28d0c89b3635/docs/diagrams/img/ModeloInterfazUsuarioNavegacion9.png)

Estas páginas representan las operaciones del CRUD dentro del perfil de administrador:

![Modelo de interfaz de usuario y navegación4](https://github.com/davidbp10/iw2023-2024-TelefonUCA/blob/3d09ef304eade3117ce6817ef3aa28d0c89b3635/docs/diagrams/img/ModeloInterfazUsuarioNavegacion4.png)
![Modelo de interfaz de usuario y navegación5](https://github.com/davidbp10/iw2023-2024-TelefonUCA/blob/3d09ef304eade3117ce6817ef3aa28d0c89b3635/docs/diagrams/img/ModeloInterfazUsuarioNavegacion5.png)

En la imagen posterior podemos ver la pagina de Perfil de usuario con los datos del usuario y páginas para cambiar email y contraseña.
![Modelo de interfaz de usuario y navegación6](https://github.com/davidbp10/iw2023-2024-TelefonUCA/blob/3d09ef304eade3117ce6817ef3aa28d0c89b3635/docs/diagrams/img/ModeloInterfazUsuarioNavegacion6.png)

Por último tenemos las páginas del portal de cliente, donde el cliente puede consultar sus datos consumidos, su registro de llamadas, añadir un nuevo registro de llamadas, ver sus facturas, escribir un nuevo mensaje de ticket, consultar sus tickets, bloquear un nuevo número y consultar los números bloqueados.
![Modelo de interfaz de usuario y navegación7](https://github.com/davidbp10/iw2023-2024-TelefonUCA/blob/3d09ef304eade3117ce6817ef3aa28d0c89b3635/docs/diagrams/img/ModeloInterfazUsuarioNavegacion7.png)
![Modelo de interfaz de usuario y navegación8](https://github.com/davidbp10/iw2023-2024-TelefonUCA/blob/3d09ef304eade3117ce6817ef3aa28d0c89b3635/docs/diagrams/img/ModeloInterfazUsuarioNavegacion8.png)