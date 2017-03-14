[←Volver a la presentación del prototipo](https://github.com/leoperezlievano/Modulo-PH-LCD/wiki/Control--PH-AUTOACUARIUM)

#Prototipo

![Prototipo del módulo](https://archive.org/download/producto_201702/producto.png)

# Diagrama de caja negra

![Diagrama inicial de caja negra](https://bitbucket.org/repo/K8okjo/images/2536042174-Diagrama%20inicial%20de%20caja%20negra.png)

Como lo muestra el diagrama el funcionamiento básico consiste en censar el ph por medio de un [sensor de color](https://github.com/leoperezlievano/Modulo-PH-LCD/wiki/Sensado-de-pH-por-medio-de-un-sensor-de-color) ubicado en frente de una pegatina especializada en censado de ph mostrando diferentes tonalidades dependiendo el rango en el que se encuentre. Este sensor se comunicará con el módulo de comunicaciones y seguido este se comunicará con la [pantalla] (https://github.com/leoperezlievano/Modulo-PH-LCD/wiki/Subm%C3%B3dulo-Pantalla), la cuál será la encargada de mostrar toda la información necesaria del proyecto para que el usuario pueda estar informado sin tener que revisar su celular.

#Submódulos planteados

##*  [Sensor de color](https://github.com/leoperezlievano/Modulo-PH-LCD/wiki/Sensor-de-pH,-usando-un-sensor-de-color)
##*  [Pantalla LCD](https://github.com/leoperezlievano/Modulo-PH-LCD/wiki/Subm%C3%B3dulo-Pantalla)

#Protocolo de comunicación (I²C)

Se empleará un único protocolo de comunicación para los dos módulos que se realizarán gracias a que tanto el sensor de color como la pantalla tienen protocolo de comunicación I²C. El protocolo tiene una comunicación que se basa en dos señales una señal de reloj y una señal de datos,  en la imagen podemos ver las dos señales y las dos condiciones para que la comunicación funcione, La condición de inicio y de parada.

![Comunicacion](https://bitbucket-assetroot.s3.amazonaws.com/repository/gkbknX5/3069288782-i2c.gif?Signature=8U8X9WluZvInEFemTPABbM88fVg%3D&Expires=1489194655&AWSAccessKeyId=AKIAIVFPT2YJYYZY3H4A&versionId=fVrtw0gRvsPtcfsSXWYQraWQ3KyKYwVI)

Está comunicación permite que un maestro controle a diferentes esclavos por medio de sus dos lineas de comunicación colocando en impedancia alta a los módulos mientras se comunica con un periférico.

#Mapa de memoria

En la siguiente imagen se puede ver el mapa de memoria a ser implementado en el puente Whisbone. Los resaltados en rojo indican la dirección interna para cada uno de los submódulos, de igual forma, las resaltadas en amarillo indican registros de escritura y las resaltadas en azul registros de lectura.

![Mapa de memoria](https://bitbucket.org/repo/K8okjo/images/2807225883-mapa-memoria.png)

[←Volver a la presentación del prototipo](https://github.com/leoperezlievano/Modulo-PH-LCD/wiki/Control--PH-AUTOACUARIUM)