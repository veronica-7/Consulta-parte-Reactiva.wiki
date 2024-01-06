# Patrón Observer
## ¿Qué es el Patrón Observer?
El Patrón Observer es un diseño de software que se utiliza para definir una relación de dependencia uno a muchos entre objetos, de manera que cuando un objeto cambia su estado, todos sus dependientes son notificados y actualizados automáticamente. Este patrón es comúnmente utilizado en programación reactiva para gestionar eventos y cambios de estado.

En el contexto de la programación reactiva, el Patrón Observer se utiliza para construir sistemas que reaccionan de manera automática a los cambios de estado. En lugar de escribir código imperativo para gestionar eventos y actualizaciones, puedes usar el Patrón Observer para establecer una relación de observador-sujeto.

En el contexto de bibliotecas y marcos de trabajo reactivos, como RxJS en JavaScript, el Patrón Observer se implementa a través de observables y observadores. Un observable es el objeto que emite eventos o notificaciones cuando ocurren cambios, y los observadores son aquellos objetos que desean ser informados sobre estos cambios. Cuando un observable cambia su estado, notifica a todos los observadores registrados.

En resumen, el Patrón Observer en programación reactiva proporciona una manera eficiente y desacoplada de manejar eventos y cambios de estado en sistemas donde la reactividad es fundamental. Facilita la construcción de aplicaciones que responden de manera automática a los cambios, sin necesidad de escribir código adicional cada vez que ocurre un evento.

### Ejemplo:
**Sistema de Notificaciones**

Supongamos que estás construyendo una aplicación con un sistema de notificaciones. Este sistema de notificaciones actuará como un "observable" mientras que los diferentes componentes de tu aplicación son los "observadores", estos "observadores" desean ser informados cuando existan nuevas notificaciones. En lugar de que cada componente esté directamente conectado al sistema de notificaciones, se utiliza el Patrón Observer para que cada componente interesado se registre como un observador del sistema de notificaciones. Cuando llega una nueva notificación, el sistema notifica a todos los observadores, permitiendo que cada componente maneje la notificación según sus necesidades.


***

![image](https://github.com/veronica-7/Consulta-parte-Reactiva/assets/130590540/81463d57-dad0-4666-875f-55ad61396967)


El patrón de diseño Observer permite observar los cambios producidos por un objeto, de esta forma, cada cambio que afecte el estado del objeto observado lanzará una notificación a los observadores; a esto se le conoce como Publicador-Suscriptor. Observer es uno de los principales patrones de diseño utilizados en interfaces gráficas de usuario (GUI), ya que permite desacoplar al componente gráfico de la acción a realizar.