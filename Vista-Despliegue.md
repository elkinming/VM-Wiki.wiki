# Vista de Despliegue
La vista de despliegue nos muestra la manera como se va a desplegar los componentes de nuestro sistema. Indica la infraestructura a utilizar y los tipos de comunicacion entre los elementos.

## Version 1.0.1

![Despliegue 1 0 1](https://user-images.githubusercontent.com/48721616/204295440-27d639ca-08ed-4009-a410-055f16d3fad2.png)

* Se utilizaran servicios en la nube de AWS
* Se utilizará AWS EKS para el manejo de los microservicios
* Se utilizara AWS API Gateway para comunicar nuestra infraestructura con los navegadores de los usuarios
* Se utilizará AWS RDS para la administración de las bases de datos
* Se utilizará AWS S3 para el almacenamiento de archivos e imagenes

## Version 1.0.2

![Despliegue 1 0 2](https://user-images.githubusercontent.com/48721616/207847924-783b2bf6-60b0-4dfc-84ce-1c93961e99f3.png)

* Se utilizaran servicios en la nube de AWS
* Se cambia la infraestructura de los Microservicios. Se propone usar instancias EC2 (Servidores Virtuales) para reducir los costos ya que las instancias autogestionadas EKS son mucho mas costosas. Esto reduce los costos pero introduce complejidad en los despliegues de microservicios, ya que esto se debe hacer de forma manual en las instancias EC2.
* Se utilizara AWS API Gateway para comunicar nuestra infraestructura con los navegadores de los usuarios
* Se utilizará AWS RDS para la administración de las bases de datos
* Se utilizará AWS S3 para el almacenamiento de archivos e imagenes
