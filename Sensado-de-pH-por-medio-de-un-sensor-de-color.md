[←Volver a la especificaciones del prototipo](https://github.com/leoperezlievano/Modulo-PH-LCD/wiki/Zona-Geek-Monitoreo-de-PH-AUTOACUARIUM)

Haciendo uso del sensor de color TCS3472 el cual va a detectar cual color tiene el sensor de PH, pHAlert de la empresa **Seachem  ®**, se obtiene el rango de PH en el que está la pecera,  este entregará el valor aproximado de pH en el agua, además de dar una alerta en caso de que el valor de pH se salga que unos valores preestablecidos.

# Funcionalidad
* Actualización periódica o manual del nivel de pH al interior del acuario.
* Sensor de PH automático con reconocimiento de color.
* Opción de alerta predefinida por el usuario, en caso de valor critico de pH.

#Especificaciones técnicas

##Sensor de color (TCS3472)

![Sensor color](https://bitbucket-assetroot.s3.amazonaws.com/repository/gkbknX5/232852692-tcs34725-800x800.jpg?Signature=kGVhlVNvqfCSnYsDyLzxiJXL07U%3D&Expires=1489196329&AWSAccessKeyId=AKIAIVFPT2YJYYZY3H4A&versionId=uhb29GTjhDVMAlr4tm32aybnO8hetAUb)

El sensor tiene un rango de operación optimo con una corriente de 2.5 uA para el estado de reposo, y para el modo de operación necesita una corriente de 65uA. Tiene un protocolo de comunicación por I²C el cual nos permite recibir los datos de salida de la lectura. Los datos que se obtienen del sensor son 4, cada uno con 16 bits los cuales nos indican la intensidad del color, cada 16 bits nos indica un color de la gama en RGB, con un cuarto dato que es para el color blanco. 

##Medidor continuo de pH (pHAlert)

![Medidor continuo de pH](http://www.tiendanimal.es/images/descimages/pH_alert_abierto.jpg)

Gracias al sensor de color y a un algoritmo de reconocimiento de imagen, es posible el continuo reporte del valor de acidez en el agua; para mayor economía se opta por la utilización de un pequeño módulo de monitoreo de pH conocido como pHAlert de la empresa **Seachem  ®** que tiene una vida útil de entre 3 a 6 meses y una sensibilidad para valores de pH entre 5.4 y 8.0, que reporta una medida con un rango de error aceptable bajo las condiciones en que será usado. 

#Diagrama de flujo del módulo sensor de pH


![Diagrama flujo Ph.png](https://bitbucket.org/repo/K8okjo/images/3226554534-Diagrama%20flujo%20Ph.png)

##¿Qué es el pH?

* **pH** = El pH o potencial de hidrogeniones se puede definir a grandes rasgos como la concentración de iones dentro de una sustancia. Los aniones (HO-) como los cationes (H+) suelen estar presentes en sustancias como el agua en el que conformas moléculas (H20); sin embargo, en una muestra de agua siempre existen iones de los dos tipos que no forman moléculas por lo que pueden afectan el estado de la solución, pudiendo llegar a formas otro tipo de moléculas como un ión hidronio (H3O+), a la concentración de iones (H+) se le llama acidez que depende de su nivel puede llegar a dotar al agua de propiedades nocivas para la salud de los seres vivos. A la hora de pensar en un proyecto como un acuario, es muy importante que el pH sea tomado en cuenta, pues juega un papel fundamental en el medio en el que un ser acuático como un pez habita. 

![Rango de Ph Según especies de pez. fuente: http://acuariored.com](http://acuariored.com/wp-content/uploads/2011/01/ph-03.png)

[←Volver a la especificaciones del prototipo](https://github.com/leoperezlievano/Modulo-PH-LCD/wiki/Zona-Geek-Monitoreo-de-PH-AUTOACUARIUM)