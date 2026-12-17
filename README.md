# Aplicación de notificaciones basada en Laravel

Sistema de gestión de tareas y notificaciones desarrollada en Laravel 9

El sistema permite registrar usuarios, asignarle tareas a cada usuario, y crear notificaciones para dichas tareas, que serán hechas mediante correo electrónico (o alternativamente SMS).

Así mismo el sistema cuenta con una vista para generar reportes en PDF para las tareas existentes.

![Portal principal](https://i.imgur.com/KAF4kS3.png)

Este sistema desarrollado en Laravel cuenta con Tests que permiten de manera automatizada hacer pruebas de todas sus rutas (pruebas tipo GET, POST, PUT, DELETE, UPDATE), para que, en caso de que se requieran hacer cambios o ampliar sus funcionalidades, se pueda probar si todo sigue funcionando bien o si algo ha dejado de funcionar.

![Tests automáticos por cónsola](https://i.imgur.com/bjezmKo.png)

## Interfaz de gestión de usuarios

Portal para crear nuevos usuarios en el sistema. A cada usuario se le asigna una empresa de entre una lista de empresas previamente registradas en el sistema.

![Gestión de usuarios](https://i.imgur.com/Kp2CjEo.png)

## Interfáz de gestión de empresas

![Gestión de empresas](https://i.imgur.com/FHrLVTe.png)

Se puede subir el logo en formato de imagen para cada empresa que se registra

![Detalles de empresa](https://i.imgur.com/Svh1vg0.png)

## Gestión de plantillas de notificaciones

En esta sección, se pueden crear plantillas para las notificaciones, las cuales van a ser el cuerpo que tendrá el correo electrónico. También se pueden crear textos para SMS que se pueden usar alternativamente como notificaciones.

![Plantillas de notificaciones](https://i.imgur.com/oEhCda1.png)

Los formularios para la creación de plantillas integran texto enriquecido (gracias a una librería JS llamada TinyMCE).

![Formulario](https://i.imgur.com/Erdsb4O.png)

Así se visualizan las plantillas creadas.

![Plantilla](https://i.imgur.com/TuPRuJN.png)

## Interfaz de gestión de tareas.

Cuando se crean tareas, es opcional la creación de notificaciones. Y en caso tal de que se deseen, se debe elegir de un listado desplegable, una plantilla de entre aquellas creadas previamente.

![Gestión de tareas](https://i.imgur.com/Ax7AUuD.png)

## Reportes

En la sección de reportes, en caso de haber tareas creadas, se podrá filtrar entre intérvalos de tiempo, el cliente y el estado de la tarea, y al generar reporte, se generará la tabla que permitirá exportarse en varios formatos: CSV, Excel, PDF.

![Reportes](https://i.imgur.com/wlhv73v.png)
