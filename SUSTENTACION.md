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

entonces, primero empezamos con un nested loop (for adentro de un for) de dos loops for que va de 0 hasta 



