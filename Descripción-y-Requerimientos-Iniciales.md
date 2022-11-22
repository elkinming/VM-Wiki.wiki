## Descripción Inicial

La idea del proyecto es llevar un registro de las personas que ingresan a un edificio en calidad de "Visitantes". Cada visitante se debe registrar su información personal, su identificación, su momento de entrada y su momento de salida.

Este registro se debe hacer de forma manual, de manera que en la entrada del edificio se requiere una persona que administre el sistema de registro.

## Requisitos Funcionales

* Sistema de manejo de visitantes con envío de invitaciones. En el caso del guardia contará con una tableta que permita la lectura de la invitación y que el guardia de seguridad termine el proceso editando la información del visitantes y tome foto de la identificación del visitante. Al hacer el proceso se imprime un pase con una impresora portátil que se conecta por Bluetooth a la tableta
* Las invitaciones tienen que generar reporte de entrada y salida que este guardado por lo menos 1 año. Incluye fotos, hora de entrada, salida y a la persona que visita.
* La administración del proyecto tendrá acceso a enviar invitaciones, 
* Se requiere que hallan distintos tipos de visitantes. Regular, contratista t empleado de otras facultades. En el caso de los contratistas se requiere que de forma automática se detenga la entrada si alguno de los entrenamientos de seguridad del contratista está vencido, no se puede dejar entrar hasta remremover la restricción del sistema. 
* El sistema requiere un backup que puede ser en PDF para respaldo de la Data
* Debe funcionar en la nube y los usuarios (administración y seguridad) tenfmdra acceso por medio de aplicación o portal