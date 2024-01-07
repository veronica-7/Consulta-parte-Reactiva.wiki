# Patrón Observer
Son varios los aspectos a considerar al momento de programar software. Por ejemplo, el producto final no solamente debe incluir las funciones deseadas, también se requiere que el código fuente sea claro y comprensible. Los patrones de diseño GoF (Gang of Four) se centran especialmente en el desarrollo de programas que poseen funciones o elementos recurrentes, estos patrones proporcionan soluciones predefinidas para diversos problemas típicos en el diseño de software. Existen varios patrones, los más conocidos como son el patrón Visitor y el patrón Singleton, el patrón Observer también se encuentra dentro de esta colección de útiles patrones de diseño que simplifican la vida cotidiana de los programadores. [(IONOS, 2020)](https://www.ionos.es/digitalguide/paginas-web/desarrollo-web/que-es-el-patron-observer/)

## ¿Qué es el Patrón Observer?
El Patrón Observer es un diseño de software utilizado para definir una relación de dependencia uno a muchos entre objetos, esto con la finalidad de que cuando un objeto cambie su estado, todos sus dependientes sean notificados y actualizados automáticamente con la nueva información.

En la Programación Reactiva, el Patrón Observer es utilizado para construir sistemas que reaccionen automáticamente a los cambios de estado. En lugar de escribir código imperativo para gestionar eventos y actualizaciones, se utiliza el Patrón Observer para establecer una relación de observador-sujeto. Con el uso de bibliotecas y marcos de trabajo reactivos, como RxJS en JavaScript, el Patrón Observer se implementa mediante observables y observadores. 
Un observable es el objeto que emite eventos o notificaciones cuando ocurren cambios, y los observadores son aquellos objetos que desean ser informados sobre esos cambios, cuando un observable cambia su estado, notificará a todos los observadores registrados.


### Ejemplo:
**Sistema de Notificaciones**
Supongamos que estás construyendo una aplicación con un sistema de notificaciones. Este sistema de notificaciones actuará como un **"observable"** mientras que los diferentes componentes de tu aplicación son serán los **"observadores"**, estos "observadores" desean ser informados cuando existan nuevas notificaciones. En lugar de que cada componente esté directamente conectado al sistema de notificaciones, se utiliza el Patrón Observer para que cada componente interesado se registre como un "observador" del sistema de notificaciones. Cuando llega una nueva notificación, el sistema notifica a todos los observadores, permitiendo que cada componente maneje la notificación según sus necesidades.


***

![image](https://github.com/veronica-7/Consulta-parte-Reactiva/assets/130590540/81463d57-dad0-4666-875f-55ad61396967)

