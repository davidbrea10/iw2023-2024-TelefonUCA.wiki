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

## Documentación del Diagrama de Casos de Uso del Back Office

Incluir la foto del diagrama


## Modelo conceptual

[[https://github.com/davidbp10/iw2023-2024-TelefonUCA/blob/main/recursos/imagenes/modelo_conceptual.png|alt=Modelo conceptual]]

## Modelo de interfaz de usuario y navegación
ToDo