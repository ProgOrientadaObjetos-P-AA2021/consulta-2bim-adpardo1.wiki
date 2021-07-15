Interfaces - Java

![](https://lh3.googleusercontent.com/W849VXHkNiaso88U5Z3RJCFhEB1ZKwpxjVhpfYcWdD3YIVLgQsDJVFwnz9tu9pQlPH6rvHn8V8cASptLC6mXo26gUFPPav2lw1HX_jXA8xH9M6nkDgjNoNyTtwmRQCQ9bNbJ1KphKTIO7SMIgZKWbhnNWTgazKTie0hFGgb3BnxtpQqKyEVrLv5Ho3ucQyj-OkFWBVZ_3-dGRwcKid0LDwtNKOXHJWvn34qECFd4-0sOOTTkDQ4V3DwYwlIvEH8i1g0KoddH8ugqQbDjKc9Z0boPrsL5KI1Uo1Db5gyA2xmTb6gjxmLWwH96WcdSrEhXq925P9ow3N6rBvHW2u9Nn_7FaxT7LgrLQSNKInR1Ov-BogCAdJaDDm-7ci5RKTODyFN8Ikyw_By30sBAihD8aAqEriS1FzJfY4ObmNRRVqESrTfehRpec19Rmn6qydC_CsUcf6Hao9Sh5lYPSzns4OTatmov6XZWSXNLe2c4ZDDKlHoBcaxv3iZfdNx6txr9MaSyLVY0235i6OswtE36pBwNhACmv4SBN4ST4WtKMsFnsus7gLeeftkxScmkRn9u988JNJGgAVjQQw9_JXss1tk48SVkwP5hP6K0GnQ4V5uvZ8fRrAp9=w286-h196-no)

Una interfaz () es sintácticamente similar a una clase abstracta, en la que puede especificar uno o más métodos que no tienen cuerpo ({}).
![](https://jarroba.com/wp-content/uploads/2014/09/interface_default_static_jarroba.png)

Podemos definir métodos que usen como parámetro objetos que implementen la interfaz. Basta unir el nombre de la interfaz como el tipo del parámetro.
Luego, las instancias de una clase que implemente la Interfaz, pueden tomar el lugar del argumento donde se espere alguien que implemente la interfaz.
Hoy, es viable añadir una utilización predeterminada a un procedimiento de interfaz. Además, ahora se aceptan los procedimientos de interfaz estática y, desde JDK 9, una interfaz además puede integrar procedimientos privados. Por consiguiente, ahora es viable que la interfaz especifique cualquier comportamiento

modificador_acceso interface NombreInterfaz {
        ....
    }
modificador_acceso class NombreClase implements NombreInterfaz1 [, NombreInterfaz2]
El uso de las interfaces Java proporciona las siguientes ventajas:

Organizar la programación.
permiten declarar constantes que van a estar disponibles para todas las clases que queramos (implementando esa interfaz)
Obligar a que ciertas clases utilicen los mismos métodos (nombres y parámetros).
Establecer relaciones entre clases que no estén relacionadas.

Ejemplos 
(imagen 1 y 2)
Donde se puede observar el uso de una interfaz en java
