# Sensor de PH por medio de sensor de color

Haciendo uso del sensor de color APDS-9960 el cual va a detectar cual color tiene el sensor de PH, pHAlert de la empresa **Seachem  ®**, se obtiene el rango de PH en el que está la pecera,  este entregará el valor aproximado de pH en el agua, además de dar una alerta en caso de que el valor de pH se salga que unos valores preestablecidos.

## Funcionalidad
* Actualización periódica o manual del nivel de pH al interior del acuario.
* Sensor de PH automático con reconocimiento de color.
* Opción de alerta predefinida por el usuario, en caso de valor critico de pH.

## Sensor de color (APDS-9960)

# Especificaciones técnicas

El sensor tiene un rango de operación óptimo con una corriente de 2.5 uA para el estado de reposo, y para el modo de operación necesita una corriente de 65uA, en los buses de comunicación. Tiene un protocolo de comunicación por I²C el cual nos permite recibir los datos de salida de la lectura. Los datos que se obtienen del sensor son 4, cada uno con 16 bits los cuales nos indican la intensidad del color, cada 16 bits nos indica un color de la gama en RGB, con un cuarto dato que es para el color blanco. 

## Medidor continuo de pH (pHAlert)

![Medidor continuo de pH](http://www.tiendanimal.es/images/descimages/pH_alert_abierto.jpg)

Gracias al sensor de color y a un algoritmo de reconocimiento de imagen, es posible el continuo reporte del valor de acidez en el agua; para mayor economía se opta por la utilización de un pequeño módulo de monitoreo de pH conocido como pHAlert de la empresa **Seachem  ®** que tiene una vida útil de entre 3 a 6 meses y una sensibilidad para valores de pH entre 5.4 y 8.0, que reporta una medida con un rango de error aceptable bajo las condiciones en que será usado. 

## Diagrama de caja módulo de sensor pH

![cajar pH.jpg](https://bitbucket.org/repo/K8okjo/images/3403176740-cajar%20pH.jpg)

## Diagrama de flujo del módulo sensor de pH

![Diagrama flujo Ph.png](https://bitbucket.org/repo/K8okjo/images/3756210373-Diagrama%20flujo%20Ph.png)

# Diagrama de flujo de las funciones del SOC SENSOR PH

![Screenshot_1.jpg](https://bitbucket.org/repo/goGz9j/images/494390671-Screenshot_1.jpg)

# Simulaciones

A continuación se presenta la smiluación hecha en GTKwave, del periférico Wishbone de memoria ROM con las señales correspondientes.

![Simulación fuente](https://bitbucket.org/repo/da6nGnx/images/4122375784-Captura%20de%20pantalla%20de%202017-06-07%2014:31:38.png)