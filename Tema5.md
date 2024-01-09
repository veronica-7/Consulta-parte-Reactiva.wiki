# Operadores
## Qué son los operadores?
En la programación reactiva, los operadores son funciones que se utilizan para manipular y transformar secuencias de datos asincrónicos, como flujos de eventos o streams. Estos operadores permiten realizar diversas operaciones en los datos que fluyen a través de los flujos de eventos, como filtrar, mapear, combinar, agrupar, etc.

Estos operadores se pueden clasificar en dos categorías principales: operadores de transformación y operadores de combinación.

## Operadores de Transformación
### map:
Transforma cada elemento de un flujo de datos según una función dada.

### filter:
Filtra los elementos de un flujo de datos basándose en una condición especificada.

### mergeMap (o flatMap): 
Transforma cada elemento de un flujo en otro flujo y luego combina los flujos resultantes en uno solo.

### scan: 
Realiza una acumulación secuencial de los elementos de un flujo, aplicando una función acumulativa.

## Operadores de Combinación:
### combineLatest: 
Combina los elementos más recientes de varios flujos en un nuevo elemento cada vez que cualquiera de los flujos emite un elemento.

### merge: 
Combina varios flujos en un solo flujo, emitiendo los elementos en el orden en que se reciben.

### concat: 
Concatena varios flujos, emitiendo los elementos de un flujo antes de pasar al siguiente.

Estos son solo algunos ejemplos de operadores en programación reactiva. La biblioteca RxJS, por ejemplo, proporciona una amplia gama de operadores para trabajar con programación reactiva en JavaScript. Otros lenguajes y bibliotecas también tienen sus propias implementaciones de operadores para programación reactiva. Estos operadores ayudan a manejar flujos de eventos de manera más eficiente y expresiva.