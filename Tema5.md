# Operadores
## Qué son los operadores?
Los operadores son funciones que se utilizan para manipular y transformar secuencias de datos asincrónicos como flujos de eventos. Estos operadores permiten realizar diversas operaciones en los datos que fluyen a través de los flujos de eventos, como filtrar, mapear, combinar, agrupar, etc.

Existen muchas categorías en las que se clasifican estos operadores, sin embargo, dos de ellas son las que tiene una mayor relevancia: operadores de transformación y operadores de combinación

## Operadores de Transformación
### ▸ map: 
Transforma cada elemento de un flujo según una función dada.

### ▸ filter: 
Filtra los elementos de un flujo basándose en una condición.

### ▸ flatMap (o mergeMap): 
Puede aplanar flujos anidados, si un elemento del flujo original emite un nuevo flujo, este lo maneja y combina los flujos secundarios a un único flujo continuo. Procesa y emite elementos de múltiples flujos continuamente, lo que significa que no espera a que un flujo termine antes de procesar el siguiente.

### ▸ switchMap: 
Transforma y aplana flujos de datos. Procesa y emite elementos de un solo flujo a la vez, si llega un nuevo elemento antes de que se complete el procesamiento del elemento actual, se cambia al nuevo flujo y se cancela el anterior.

### ▸ scan: 
Realiza una acumulación secuencial de los elementos de un flujo aplicando una función acumulativa.

## Operadores de Combinación:
### ▸ merge: 
Combina varios flujos en un solo flujo, emitiendo los elementos en el orden en que se reciben.

### ▸ concat: 
Concatena varios flujos de datos, emitiendo los elementos de un flujo antes de pasar al siguiente.

### ▸ combineLatest: 
Combina los elementos más recientes de varios flujos en un nuevo elemento cada vez que cualquiera de los flujos emite un elemento.

### ▸ zip: 
Combina dos flujos en un solo flujo de pares ordenados.

## Operadores de Tiempo:
### ▸ debounce: 
Filtra los eventos que ocurren demasiado rápido, emitiendo solo el último evento después de un intervalo de tiempo.

### ▸ throttleTime: 
Emite el primer evento de un intervalo de tiempo y luego ignora los eventos subsiguientes hasta que haya pasado ese tiempo.

### ▸ timeout: 
Genera un error si un flujo no emite ningún evento dentro de un intervalo de tiempo específico.

## Operadores de Manejo de Errores:
### ▸ catchError:
Captura errores en un flujo y los maneja de alguna manera (puede retornar un valor predeterminado, lanzar otro observable, etc.).

### ▸ retry: 
Vuelve a intentar la emisión de elementos en caso de que ocurra un error.

## Operadores de Utilidad:
### ▸ tap (o do): 
Ejecuta una acción lateral sin modificar el flujo de datos.

### ▸ finalize (o finally): 
Ejecuta una acción cuando un flujo se completa o se encuentra con un error.

## Operadores de Condición:
### ▸ take/takeUntil: 
Limita el número de elementos emitidos por un flujo o detiene el flujo cuando se cumple una condición.

## Concurrencia:
### ▸ observeOn/subscribeOn: 
Controla en qué hilo se ejecuta el código de observación y suscripción.

