# Vista Funcional
Describe los componentes internos del sistema y la interaccion de dichos componentes entre ellos.
![Funcional 1 0 4](https://user-images.githubusercontent.com/48721616/204248928-5009adf3-3eb8-49ef-a59b-27230d2f0e35.png)

* **Componente de Interfaz de Frontend**. Es el componente que contendra el desarrollo de las vistas e interfaces de usuario con las que los usuarios interactuarán
* **Componente de API Gateway**. Es el componente que expone la interfaz de comunicación entre los componentes de procesamiento internos y el componente de Interfaz Frontend. Su función es servir como punto de unica entrada a la infraestructura del sistema brindando seguridad
* **Componente de Gestion de Usuarios Sistema**. Es el componente encargado de procesar todas las tareas relacionadas con los usuarios del sistema como por ejemplo los usuarios que registran a los visitantes (Operativos), los usuarios que realizan las invitaciones por adelantando (Invitantes) y los usuarios que realizan las tareas de gestion y control del proceso (Admin).
* **Componente de Gestion de Visitantes**. Este componente se encarga de procesar todas las tareas relacionadas con el registro, las actualizaciones de estado, y la gestion de archivos de los visitantes.
* **Componente de Gestion de Reportes**. Este componente se encarga de realizar las tareas de generacion de reportes para los usuarios que realizan control sobre el proceso (Admin)
* **DB Usuarios Sistema**. Esta base de datos es en la que se almacenará la información relacionada con los usuarios que usarán el website de la solución (Vigilantes y Administrativos)
* **DB Visitantes**. Esta base de datos es en la que se almacenará la información relacionada con los visitantes que ingresan a la compañía.
* **Bucket S3 Imagenes**. Este es un servicio de almacenamiento de AWS para almacenamiento de archivos. Lo usaremos para el almacenamiento de archivos e imágenes.