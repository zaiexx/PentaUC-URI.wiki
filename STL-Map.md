## MAP

Maps son parte de la Standard Template Library STL. La principal característica que tiene un Map es que permite almacenar elementos en el formato clave-valor, esto quiere decir, relacionar dos elementos de distintos tipos. Con un map podremos asignarle a un elemento específico un valor que nosotros queramos. Por ejemplo, si queremos asociar la información personal de una persona, con un map podríamos relacionar el rut de la persona con su nombre, de esa forma cuando queramos conocer el nombre de una persona, solo bastará con conocer el rut. El rut vendría a ser la clave (o llave) mientras que el nombre de la persona el valor. Las llaves de un map deben ser únicas y estas serán ordenadas de menor a mayor, independiente del orden en que sean agregadas. Otro ejemplo típico podría ser para contar la frecuencia de aparición de un número u letra dentro de un texto. Mediante un map podríamos asociarle a cada letra la cantidad de veces que aparece en el texto. A continuación están las funciones más comunes realizadas sobre maps.

* Librería  
`#include <map> // Librería para trabajar con maps`

* Declaración  
`map<string, int> dicc; // Crea un _map_ con clave tipo string y valor tipo int. Podemos crear maps con distintos tipos `

* Tamaño  
`int tam = dicc.size(); // Devuelve el total de elementos dentro del _map_ dicc`

* Asignación
`dicc["palabra1"] = 10 // Asigna en el _map_ dicc, la clave _palabra1_ _(string)_ con un valor de _10_ _(int)_`

* Borrar  
`dicc.erase(val); // Borra el elemento cuya clave es _val_ del _map_ dicc`

* Recorrer  
 `map<int>::iterator it; // Debemos crear un iterador para recorrer el map desde principio a fin`  
 `for (it = dicc.begin(); it != dicc.end(); it++) {`  
 `    cout << "El elemento: " << (*it).first << " tiene un valor de: " << (*it).second << endl;`  
 `}`  

* Acceder a un valor  
`cout << dicc["palabra1"] << endl; // Accede a la clave _palabra1_ y devuelve su valor (10 en este caso)`
