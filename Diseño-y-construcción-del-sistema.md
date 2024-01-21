## Diagrama de contexto C4

Nuestro sistema esta formado por el sistema TelefonUCA el cual se comunica con un sistema externo, la API (operador móvil de red), la cual nos permite gestionar líneas móviles y la consulta de consumos.

![Diagrama de contexto C4](https://github.com/davidbp10/iw2023-2024-TelefonUCA/blob/50905a00669fe92b435d6a65c7fc151ff8480ed2/docs/diagrams/ContextDiagramC4.svg)

## Diagrama de contenedores C4
Este diagrama refleja la composición de TelefonUCA, como podemos ver, este está compuesto de un Sitio Web (donde los usuarios van a poder contratar sus líneas...) , de un Backend (el cual va a manejar la lógica de negocio, la autenticación...) y de la base de datos (donde se van a almacenar los contratos, las facturas y las configuraciones).

![Diagrama de contenedores C4](https://github.com/davidbp10/iw2023-2024-TelefonUCA/blob/50905a00669fe92b435d6a65c7fc151ff8480ed2/docs/diagrams/ContainerDiagramC4.svg)


## Diagrama de componentes C4

### Diagramas de componentes del contenedor Sitio Web
Este diagrama refleja que el sitio web , se encuentra compuesto de la interfaz de usuario , donde el cliente puede interactuar con el sistema, la lógica de vistas, la cual contiene la lógica de presentación y el manejo de eventos de la interfaz de usuario, el enlace de datos , el cual sincroniza la interfaz de usuario con el modelo de datos, y la navegación, la cual gestiona la navegación entre las distintas vistas del sistema. 

![Diagrama de componentes del sitio web](https://github.com/davidbp10/iw2023-2024-TelefonUCA/blob/50905a00669fe92b435d6a65c7fc151ff8480ed2/docs/diagrams/WebComponentDiagramC4.svg)

#### Diagrama de componentes del contenedor Backend
Como podemos ver el backend se encuentra compuesto por los siguientes componentes: API Gateway, el cual provee un punto de entrada para las llamadas backend, el servicio de soporte, el cual maneja las consultas y las reclamaciones con los usuarios,  el servicio de autenticación, el cual maneja la autenticación y la autorización de los usuarios, el servicio de usuario, el cual gestiona la información de los usuarios y sus contratos y el servicio de facturación, el cual genera y administra las facturas y los pagos.

![Diagrama de componentes del de backend](https://github.com/davidbp10/iw2023-2024-TelefonUCA/blob/50905a00669fe92b435d6a65c7fc151ff8480ed2/docs/diagrams/BackendComponentDiagramC4.svg)


## Diagrama de clases de UML
Nuestro sistema posee 5 diagramas de clases UML, uno por cada clase (Bill, Contract, Line, Ticket, User) y en cada uno de ellos se representan las relaciones de las clases con sus vistas, servicios y repositorios.

Estos diagramas se pueden encontrar en la carpeta /docs/diagrams de nuestro proyecto.

### Diagrama UML de la clase Bill
![Diagrama UML de la clase Bill](https://github.com/davidbp10/iw2023-2024-TelefonUCA/blob/f2b05c0af25186ab0e3c8289ca66cf817c5a3c07/docs/diagrams/BillUMLDiagram.svg)

### Diagrama UML de la clase Contract
![Diagrama UML de la clase Contract](https://github.com/davidbp10/iw2023-2024-TelefonUCA/blob/f2b05c0af25186ab0e3c8289ca66cf817c5a3c07/docs/diagrams/ContractUMLDiagram.svg)

### Diagrama UML de la clase Line
![Diagrama UML de la clase Line](https://github.com/davidbp10/iw2023-2024-TelefonUCA/blob/f2b05c0af25186ab0e3c8289ca66cf817c5a3c07/docs/diagrams/LineUMLDiagram.svg)

### Diagrama UML de la clase Ticket
![Diagrama UML de la clase Ticket](https://github.com/davidbp10/iw2023-2024-TelefonUCA/blob/f2b05c0af25186ab0e3c8289ca66cf817c5a3c07/docs/diagrams/TicketUMLDiagram.svg)

### Diagrama UML de la clase User
![Diagrama UML de la clase User](https://github.com/davidbp10/iw2023-2024-TelefonUCA/blob/f2b05c0af25186ab0e3c8289ca66cf817c5a3c07/docs/diagrams/UserUMLDiagram.svg)
