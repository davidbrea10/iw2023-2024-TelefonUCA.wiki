## Diagrama de contexto C4

Nuestro sistema esta formado por 3 componentes, el Portal de inicio del sistema, donde los usuarios van a acceder para registrarse, loggearse o para activar su cuenta mediante un código de activación el cual será enviado a su correo electrónico tras el registro, el Back Office System , donde los empleados de la web van a poder realizar sus actividades laborales además de poder consultar los datos de su perfil de usuario, y el Front Office System, donde los clientes van a poder adquirir una nueva línea, consultar sus datos, llamadas... Estos tres componentes se conectan a dos sistemas externos, una api y la base de datos donde se almacena toda la información necesaria para el funcionamiento de nuestro sistema.

![Diagrama de contexto C4](https://github.com/davidbp10/iw2023-2024-TelefonUCA/blob/37ba240c2fac3b6a3ef8c288c65fba4d0e57d780/docs/diagrams/Context%20Diagram.svg)

## Diagrama de contenedores C4

En nuestra aplicación tenemos tres diagramas de contenedores:

### Diagrama de contenedores C4 del portal de inicio del sistema

Este diagrama de contenedores refleja la composición del portal de inicio del sistema, este esta compuesto de 3 páginas: La pagina de inicio de sesión del usuario, donde el usuario va a poder acceder al sistema tras haber introducido sus credenciales, la pagina de registro del usuario, donde el usuario puede registrase en el sistema y la pagina de activación mediante código, donde los usuarios van a poder activar su cuenta introduciendo el código que le ha sido enviado a su email.

![Diagrama de contenedores C4 Web](https://github.com/davidbp10/iw2023-2024-TelefonUCA/blob/e6a8d43d6000904cde1da294f50b2a20ffe67dac/docs/diagrams/WebContainerDiagram.svg)

### Diagrama de contendores C4 del Front Office
Este diagrama refleja la composición del Front Office el cual esta formado por varios componentes:
- Portal del cliente: donde el cliente va a poder adquirir una nueva linea, consultar sus datos...
- Perfil de usuario: donde el cliente va a poder consultar sus datos como usuario.

![Diagrama de contenedores C4 Front Office](https://github.com/davidbp10/iw2023-2024-TelefonUCA/blob/e6a8d43d6000904cde1da294f50b2a20ffe67dac/docs/diagrams/FrontOfficeContainerDiagram.svg)

### Diagrama de contenedores C4 del Back Office
Este diagrama refleja la composición del Back Office el cual esta formado por varios componentes:
- Portal de ventas y marketing: aquí los empleados de ventas y marketing van a poder gestionar la información de clientes y contratos.
- Portal de atención al cliente: aquí los empleados de atención al cliente van a poder atender y responder a consultas y reclamaciones.
- Portal de finanzas: aquí los empleados de finanzas van a poder gestionar y enviar facturas.
- Portal de administración: donde los empleados encargados van a poder gestionar la configuración del sistema.
- Perfil de usuario: donde el cliente va a poder consultar sus datos como usuario.
![Diagrama de contenedores C4 Back Office](https://github.com/davidbp10/iw2023-2024-TelefonUCA/blob/37ba240c2fac3b6a3ef8c288c65fba4d0e57d780/docs/diagrams/BackOfficeContainerDiagram.svg)

## Diagrama de componentes C4

### Diagramas de componentes del contenedor Front Office

#### Diagrama de componentes del Portal de Cliente
En el portal cliente podemos encontrar las paginas de:
- Adquirir una nueva línea: donde el usuario va a poder contratar una nueva línea.
- Mi registro de llamadas: donde se pueden consultar las llamadas realizadas y recibidas.
- Mi consumo de datos: donde el usuario puede consultar su consumo.
- Nuevo registro de llamadas: donde se puede añadir un nuevo registro de llamadas.
- Mis facturas: donde el cliente va a poder consultar la información de sus facturas.
- Nuevo mensaje de ticket: donde el cliente va a poder añadir un nuevo mensaje de ticket.
- Mis tickets: donde se pueden consultar los tickets del cliente.
- Nuevo bloqueo de número: donde el cliente va a poder bloquear un nuevo número.
- Lista de números bloqueados: donde el cliente va a poder consultar todos los números que tiene bloqueados.

![Diagrama de componentes del Portal de Cliente](https://github.com/davidbp10/iw2023-2024-TelefonUCA/blob/66521fed3a76db49c764145a0fa018ea92f301b0/docs/diagrams/PClienteComponentDiagram.svg)

#### Diagrama de componentes del Perfil de Usuario
En el perfil de usuario, el cliente va a poder consultar sus datos, cambiar su correo electrónico o su contraseña.
![Diagrama de componentes del Portal de Usuario](https://github.com/davidbp10/iw2023-2024-TelefonUCA/blob/37ba240c2fac3b6a3ef8c288c65fba4d0e57d780/docs/diagrams/PUsuario2ComponentDiagram.svg)

### Diagramas de componentes del contenedor Back Office
#### Diagrama de componentes del Portal de Ventas
En el portal de ventas encontramos las siguientes páginas:
- Página de nueva línea a ofertar: donde el personal de ventas puede añadir una nueva línea para ser ofertada.
![Diagrama de componentes del Portal de Ventas](https://github.com/davidbp10/iw2023-2024-TelefonUCA/blob/66521fed3a76db49c764145a0fa018ea92f301b0/docs/diagrams/PventasComponentDiagram.svg)

#### Diagrama de componentes del Portal de Atención al Cliente
En el portal de atención al cliente encontramos las siguientes páginas:
- Página de usuario: donde los empleados van a poder consultar los usuarios asociados al portal.
- Página de contratos: donde los empleados van a poder consultar los contratos asociados al portal.
- Página de responder tickets: donde los empleados de atención al cliente van a poder responder tickets de clientes.
- Página de nueva línea de cliente: donde se puede registrar una nueva línea para un cliente.
![Diagrama de componentes del Portal de Atención al Cliente](https://github.com/davidbp10/iw2023-2024-TelefonUCA/blob/66521fed3a76db49c764145a0fa018ea92f301b0/docs/diagrams/PAtencionClienteComponentDiagram.svg)

#### Diagrama de componentes del Portal de Finanzas
En el portal de finanzas encontramos las siguientes páginas:
- Página de cuentas: donde se muestran las facturas y se pueden hacer varias operaciones con ellas.
![Diagrama de componentes del Portal de Finanzas](https://github.com/davidbp10/iw2023-2024-TelefonUCA/blob/66521fed3a76db49c764145a0fa018ea92f301b0/docs/diagrams/PFinanzasComponentDiagram.svg)

#### Diagrama de componentes del Portal de Administración
En el portal de administración los empleados van a poder acceder al CRUD y realizar las siguientes acciones:
- Nuevo registro de llamadas: aquí los empleados van a poder añadir un nuevo registro de llamada, con el emisor, receptor, fecha y duración de la llamada.
- Nuevo registro de datos: aquí se puede añadir un nuevo registro de datos, con el numero de teléfono asociado, los megabytes consumidos y la fecha.
- Nueva línea de cliente: aquí los empleados pueden añadir una nueva línea de un cliente, con el número de teléfono, el ID del contrato, el ID de la línea ofertada, el precio por minuto...
- Nueva línea a ofertar: aquí los empleados pueden añadir una nueva línea a ofertar en  el sistema.
- Nuevo ticket: los empleados pueden crear un nuevo ticket con la línea del cliente, el asunto, el estado y la fecha.
- Nuevo mensaje de ticket: aquí los empleados van a poder poner un nuevo mensaje de ticket con la fecha y la hora.

![Diagrama de componentes del Portal de Administrador](https://github.com/davidbp10/iw2023-2024-TelefonUCA/blob/66521fed3a76db49c764145a0fa018ea92f301b0/docs/diagrams/PAdmimComponentDiagram.svg)

#### Diagrama de componentes del Perfil de Usuario
En el perfil de usuario, los empleados van a poder consultar sus datos, cambiar su correo electrónico o su contraseña.
![Diagrama de componentes del Portal de Usuario](https://github.com/davidbp10/iw2023-2024-TelefonUCA/blob/37ba240c2fac3b6a3ef8c288c65fba4d0e57d780/docs/diagrams/PUsuarioComponentDiagram.svg)


## Diagrama de clases de UML
Nuestro sistema posee 5 diagramas de clases UML, uno por cada clase (Bill, Contract, Line, Ticket, User) y en cada uno de ellos se representan las relaciones de las clases con sus vistas, servicios y repositorios.