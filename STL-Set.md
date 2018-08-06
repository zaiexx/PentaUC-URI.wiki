## SET

Sets son parte de la Standard Template Library STL. La principal característica que tiene un Set es que cuando uno guarda un elemento en este contenedor, solo se guarda una copia de dicho elemento, aunque estemos agregando varias veces el mismo elemento. Por otro lado, cuando uno guarda elementos en un set. estos quedan ordenados de manera creciente. A continuación están las funciones más comunes realizadas sobre conjuntos.

* Librería  
`#include <set> // Librería para trabajar con sets`

* Declaración  
`set <int> conjunto; // Crea un _set_ de tipo _int_ con nombre conjunto. Podemos crear set de otros tipos de datos`

* Tamaño  
`int tam = conjunto.size(); // Devuelve el total de elementos dentro del _set_ conjunto`

* Insertar  
`conjunto.insert(val); //  Inserta el elemento _val_ al _set_ conjunto`

* Borrar  
`conjunto.erase(val); // Borra el elemento _va_ del _set_ conjunto`

* Recorrer  
 `set <int>::iterator it; // Debemos crear un iterador para recorrer el set desde principio a fin`  
 `for (it = conjunto.begin(); it != conjunto.end(); it++) {`  
 `    cout << "Mostrando el elemento: " << (*it) << endl;`  
 `}`  

* Buscar  
`conjunto.count(val); // devuelve 1 si _val_ está en el conjunto, 0 si no está.`
