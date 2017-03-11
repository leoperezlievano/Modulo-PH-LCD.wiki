[←Volver a la página inicial](https://github.com/leoperezlievano/Modulo-PH-LCD/wiki)

Haciendo uso del sensor de color TCS3472 el cual va a detectar cual color tiene el sensor de PH, pHAlert de la empresa **Seachem  ®**, se obtiene el rango de PH en el que está la pecera,  este entregará el valor aproximado de pH en el agua,además de dar una alerta en caso de que el valor de pH se salga que unos valores preestablecidos.

# Funcionalidad
* Actualización periódica o manual del nivel de pH al interior del acuario.
* Sensor de PH automático con reconocimiento de color.
* Opción de alerta predefinida por el usuario, en caso de valor critico de pH.

#Especificaciones técnicas

![Sensor color](https://bitbucket-assetroot.s3.amazonaws.com/repository/gkbknX5/232852692-tcs34725-800x800.jpg?Signature=kGVhlVNvqfCSnYsDyLzxiJXL07U%3D&Expires=1489196329&AWSAccessKeyId=AKIAIVFPT2YJYYZY3H4A&versionId=uhb29GTjhDVMAlr4tm32aybnO8hetAUb)

El sensor tiene un rango de operación optimo con una corriente de 2.5 uA para el estado de reposo, y para el modo de operación necesita una corriente de 65uA. Tiene un protocolo de comunicación por I^2 C el cual nos permite recibir los datos de salida de la lectura. Los datos que se obtienen del sensor son 4, cada uno con 16 bits los cuales nos indican la intensidad del color, cada 16 bits nos indica un color de la gama en RGB, con un cuarto dato que es para el color blanco. 

##Diagrama de flujo del módulo sensor de pH


![Diagrama flujo Ph.png](https://bitbucket.org/repo/K8okjo/images/3226554534-Diagrama%20flujo%20Ph.png)



[←Volver a la página inicial](https://github.com/leoperezlievano/Modulo-PH-LCD/wiki)




