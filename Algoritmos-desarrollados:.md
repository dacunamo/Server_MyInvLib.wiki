## Calcular paridad:
Este algoritmo se basa en la teoria de la operacion binaria **XOR** el cual evalua los bits de una cadena, retorna 1 si los bits son distintos y 0 si son iguales, por lo cual es necesario tener archivos en su forma base **binaria** para poder aplicar dicho operador, entonces lo que se hace es, abrir los "Chunks" de la imagen, ya cuando se tienen dichos chunks, se procede a aplicar el operador _xor_ ,bit por bit, y esto se va guardando en un array, para luego guardarse como un archivo.

## Recuperar un archivo:
Cuando uno de 3 archivos se pierde, y se posee la paridad de esos 3 archivos, es posible, mediante el operador _xor_, recuperar dicho archivo perdido, basicamente lo que hace es abrirr los archivos que existen y la paridad, luego se le aplica el operador _xor_ a dichos archivos, generando asi casi por arte de magia el archivo que se había perdido anteriormente.


