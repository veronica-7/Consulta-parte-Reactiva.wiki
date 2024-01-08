# Ventajas y Desventajas
La programación Reactiva se centra en un paradigma de programación el cual se centra en la propagación automática de cambios de estado. Un enfoque común en la programación reactiva es el uso de observables, donde los cambios en los datos se transmiten automáticamente a través de observadores. 

## Ventajas de la Programación Reactiva
### ▸ Uso eficiente de recursos
En la programación asíncrona clásica, un hilo que se ejecuta pasa la mayor parte de su tiempo esperando una respuesta. Este hilo se ejecuta y envía una petición a la base de datos, luego espera la respuesta con los datos, y cuando finalmente obtiene una respuesta, continúa trabajando y al terminar vuelve a estar disponible para otra ejecución. Esto hace que este recurso sea ineficiente.
Con la programación reactiva cada hilo se centra en enviar la solicitud y luego vuelve a estar disponible para una siguiente ejecución. Cuando la respuesta llega, este hilo u otro, puede recoger y procesar la respuesta. En pocas palabras: trata de asegurarse de que todos los hilos estén siempre trabajando en algo, y no esperando.

### ▸ Mantenibilidad
La combinación de flujos con potentes operadores resuelve problemas complejos de una manera muy declarativa. El código parecerá breve y directo; en lugar de ramificaciones verbales y lógica imperativa, se tienen combinaciones de operadores que facilitan hacerse una imagen mental del funcionamiento. Lo cuál, hace más sencillo que cualquier persona diferente al desarrollador original, pueda modificar o mejorar algún aspecto en el código más rápido.

### ▸ Legibilidad y Claridad del Código
El uso de conceptos como observables, observadores y operadores reactivos pueden hacer que el código sea más legible y claro. La programación reactiva permite expresar de manera concisa operaciones complejas sobre flujos de datos facilitando la comprensión del código. Esto contribuye a una mayor mantenibilidad, ya que un código más claro es más fácil de entender y modificar haciendo posible que otros desarrolladores que no sean el original comprendan fácilmente el código. 

### ▸ Escalabilidad
Usando programación reactiva se obtiene una implementación débilmente acoplada, que tiende a aislar los fallos y que tiene la capacidad de escalar horizontalmente y de forma rápida, permitiendo el manejo de grandes cantidades de eventos sin sacrificar el rendimiento y la capacidad de respuesta. En otras palabras, un sistema reactivo escalable es capaz de adaptarse y gestionar eficientemente un aumento en la demanda sin una caída significativa en su rendimiento.

### ▸ Composición de Operadores:
Permite la composición de operadores reactivos, lo que facilita la creación de flujos de datos más complejos a partir de operaciones más simples. Esto puede mejorar la modularidad y la reutilización del código.

### ▸ Resiliencia y Tolerancia a Fallos:
La programación reactiva también se preocupa por la resiliencia y tolerancia a fallos. Al implementar estrategias como la gestión de errores y la recuperación ante fallos, los sistemas reactivos pueden mantener su rendimiento incluso cuando ocurren problemas inesperados. Esto es crucial para la escalabilidad, ya que ayuda a prevenir caídas completas del sistema debido a eventos inesperados.

## Desventajas de la Programación Reactiva
### ▸ Mayor costo en memoria
Este paradigma es más costoso al momento de utilizar memoria, ya que requiere de mayor espacio en memoria para almacenar los flujos de datos debido a que se basa en flujos a lo largo del tiempo.

### ▸ Curva de aprendizaje
La curva de aprendizaje es demasiado extensa para dominar la programación reactiva. No sólo se debe aprender un ecosistema completamente nuevo con nuevas APIs, sino que también se necesita tiempo para procesar este paradigma diferente de programación con streams, que puede ser bastante diferente de un estilo de código de escritura tradicional como el imperativo. También puede que se necesite aprender de nuevas herramientas para las pruebas unitarias y dominar conceptos adicionales como los diagramas de mármol, que ayudan a modelar adecuadamente los flujos de datos. Además, hay una falta de recursos buenos y sencillos para aprender.

### ▸ Depurar no es más fácil
Así mismo como en la programación clásica nos encontramos con carias funciones. En la programación reactiva también podemos encontrar un montón de flujos y no saber qué camino tomar. Con las funciones simples suele ser más sencillo hacer una depuración del código, dado que se componen secuencialmente. Con los flujos, puede que no sea tan sencillo porque no existe tal cosa como un flujo que invoca a otro flujo. En su lugar, se tiene un flujo que se conecta con otros flujos de maneras mixtas dependiendo de los operadores que los unen.

### ▸ Acumulación de delay
Los sistemas reactivos pueden acumular fácilmente retrasos debido a un número excesivo de procesos vinculados al flujo.

### ▸ Complejidad: 
En algunas situaciones, el uso excesivo de la programación reactiva puede introducir complejidad innecesaria en el código, haciendo que sea más difícil de entender y depurar.


