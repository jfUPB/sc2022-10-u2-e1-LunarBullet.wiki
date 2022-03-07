## PARTE GetArray
El objetivo es leer el tamano de un array y sus respectivos valores que digita un usuario (esta parte es simulada con los archivos .in).
Yo declare dos variables: int con el tamano del array y un array de caracteres que se llenara mediante los datos de la consola/terminal

Entonces con fgets leo los datos del terminal.
Con strlen encuentro el tamano de dicho array.
Despues con sscanf guardo el tamano del array en un int.
Declaro entonces dicho int como el tamano del array en parr.size.

Continuo entonces con parr.pdata.
A parr.pdata le asigno un tamano en memoria de sizeof equivalente al tamano del array previamente almacenado.

Ahora avanzando en un for loop voy asignandole los respectivos valores a parr.pdata[i].

## PARTE ArrayCommon
Esta parte es bien peculiar y genial, aunque me costo mucho.
El objetivo consiste en encontrar los valores en comun de dos arrays, almacenarlos en un tercer array PERO no repetirlos.
Como base cree 3 contadores extra y 2 variables, arraySize que guarda el tamano del array final no.3 y arrayElements que guarda los elementos en comun entre los dos arrays. Los contadores son ints a, b, c necesarios para que mi codigo que elimina objetos repetidos funcione.

Entonces, primero empezamos con un nested loop (for adentro de un for) de dos loops for que va de 0 hasta el tamano de los arrays 1 y 2.
Despues en un if comparo si la posicion i del primer array contiene algun valor en el array2, de cumplirse, significa que tienen un elemento en comun, por consecuencia se suma al arraySize un +1 y dicho valor se agrega en arrayElements

Una vez este proceso pasa por todos los valores, al final tendre arrayElements con todos los valores en comun, pero repetidos, y el arraySize con el tamano de dicho arrayElements. ESTO ES UN PROBLEMA! Por consecuencia debo eliminar todos los valores repetidos, aca va la utilidad de mis 3 contadores a b c.

en otro nested for loop de dos for loops recorro y verifico mediante un if si hay algun elemento duplicado, de ser asi, elimino la posicion del elemento repetido y reduzco por consecuencia el arraySize--

Una vez estos for loops terminan, tendre mi arrayElements sin valores repetidos y arraySize con el valor del tamano justo y real.

por ultimo asigno a arrayOut.size el valor de arraySize
despues en arrayOut.pdata le asigno un valor en memoria de sizeof arraySize
Y FINALIZANDO! recorro en un for (que va de 0 hasta arraySize) a arrayElements y respectivamente le voy asignando cada valor a arrayOut.pdata[i] sus valores no repetidos en comun de arr1 y arr2 que estan en arrayElements[i].



