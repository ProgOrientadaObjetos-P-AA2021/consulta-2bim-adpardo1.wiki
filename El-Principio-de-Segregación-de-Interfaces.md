El Principio de Segregación de Interfaces - Java

* S — Single responsibility principle (Principio de responsabilidad única)
* O — Open/closed principle (Principio abierto/cerrado)
* L — Liskov substitution principle (Principio de sustitución de Liskov)
* I — Interface segregation principle (Principio de segregación de interfaces)
* D - Dependency inversion principle (Principio de inversión de dependencias)

![](http://tech.tribalyte.eu/wp-content/uploads/2018/11/SOLID_I2.jpg)

El inicio de Segregación de Interfaces ha sido usado por primera ocasión por Robert C. Martin a lo largo de unas sesiones de consultoría en Xerox. Por aquella etapa, Xerox estaba diseñando una impresora multifuncional. El programa elaborado para la impresora funcionaba y se adaptaba perfectamente a las necesidades iniciales de la impresora; no obstante, acorde ha sido evolucionando, y por consiguiente cambiando, se logró cada vez más complejo de conservar. Cualquier modificación poseía un gran efecto universal sobre el sistema. La implementación de ISP permitió minimizar los peligros de las modificaciones y otorgó una más grande facilidad al mantenimiento. El ISP muestra que:
Los consumidores no tienen que ser forzosamente dependientes de las interfaces que no usan. 

Problemas de no respetar el Principio de Segregación de Interfaces

Una vez que «contaminas» una interfaz o protocolo con varios procedimientos, que realizan diferentes cosas, acabas teniendo los próximos inconvenientes:

Fat interfaces (interfaces gordas): interfaces o protocolos gigantes, con gran proporción de procedimientos y/o cambiantes que dificultan la legibilidad y mantenibilidad de tu código. Es como estar violando el Single Responsibility Principle, empero con las interfaces.

Fuerzas a los objetos que se componen al protocolo a llevar a cabo procedimientos que no poseen sentido para ellos, tales como, el procedimiento correr run() para los peces 

Si al implementar una interfaz ves que uno o varios de los métodos no tienen sentido y te hace falta dejarlos vacíos o lanzar excepciones, es muy probable que estés violando este principio.

Si la interfaz forma parte de tu código, divídela en varias interfaces que definan comportamientos más específicos.

Un ejemplo de mala implementeacion seria 
(imagen 3)

Y su buena implementacion vendria a ser la siguiente 
(imagen 4)

