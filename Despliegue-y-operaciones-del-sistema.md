## Diagrama de arquitectura física:

![Diagrama de arquitectura física](https://github.com/candelao/iw2023-2024-TelefonUCA/blob/60f4ec8eab7c0709db6bd6136a2d116e7363a11b/docs/diagrams/img/ArquitecturaFisica.png)

La arquitectura física de nuestra web desplegada en AWS utilizando AWS Elastic Beanstalk y una base de datos RDS, está compuesta de los siguientes elementos:

1. **Users:** Los usuarios interactúan con telefonUCA a través de un navegador en sus dispositivos.

2. **Internet:** Los usuarios acceden a tu aplicación a través de Internet, que actúa como el medio de comunicación entre ellos y telefonUCA.

3. **Amazon Route 53:** Amazon Route 53 es el servicio DNS de AWS que gestiona el dominio de telefonUCA. Cuando los usuarios intentan acceder a la web, Route 53 redirige el tráfico a Elastic Beanstalk.

4. **AWS Elastic Beanstalk:** Elastic Beanstalk se encarga de provisionar y administrar los recursos de AWS necesarios para ejecutar la aplicación, incluyendo las instancias EC2 y el balanceador de carga.

5. **Load Balancer (ELB):** El Load Balancer distribuye el tráfico de entrada a las instancias EC2 que forman parte del grupo de Auto Scaling. Esto ayuda a mantener la aplicación en línea y manejar las solicitudes de manera eficiente.

6. **EC2 Instances:** Las instancias EC2 son los servidores virtuales que ejecutan telefonUCA. Cuando los usuarios interactúan con la web, estas instancias procesan las solicitudes y devuelven los resultados.

7. **Amazon RDS:** Es el servicio de base de datos relacional que maneja la persistencia de datos de la web. Cuando telefonUCA necesita leer o escribir datos, interactúa con la base de datos RDS.

8. **Amazon S3:** Este es un servicio de almacenamiento que se utiliza para almacenar archivos estáticos o backups.

9. **Amazon CloudWatch:** Amazon CloudWatch es un servicio de monitoreo que proporciona métricas y alarmas para asegurar la operación eficiente y segura de la web y de la base de datos.

En resumen, los usuarios acceden a telefonUCA a través de Internet, que utiliza Amazon Route 53 para dirigir el tráfico a la web en AWS Elastic Beanstalk. Elastic Beanstalk utiliza un Load Balancer para distribuir el tráfico a las instancias EC2 que ejecutan la web. TelefonUCA interactúa con la base de datos en Amazon RDS para leer y escribir datos. Además, se utiliza Amazon S3 para almacenar archivos estáticos o backups, y Amazon CloudWatch para monitorear el rendimiento de la web y base de datos.

## Integración y despliegue continuo mediante AWS y GitHub Actions

Hemos desplegado nuestro proyecto en AWS utilizando los servicios mencionados en la arquitectura física y además hemos realizado el despliegue continuo de nuestro proyecto utilizando GitHub Actions.
De manera resumida, lo que hemos realizado ha sido:
- Crear un runner en GitHub Actions.
- Hemos creado un workflow donde hemos escrito los tokens y los códigos necesarios.
- Hemos añadido las credenciales de AWS a los GitHub Secrets
- Hemos analizado nuestro software con Sonar Cloud además de añadir toda la configuración necesaria.
- Hemos liberado software en GitHub Packages configurando todos los datos necesarios.
- Hemos monitoreado los despliegues para comprobar el funcionamiento.
- Y al final de todo, desplegamos en AWS.


