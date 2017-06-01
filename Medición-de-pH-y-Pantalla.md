[←Volver a la Wiki general](https://bitbucket.org/lookingyou/autoquarium/wiki/Home)
![](https://bitbucket.org/repo/goGz9j/images/3310969281-natural-pH-control.jpg)

# Grupo de trabajo

Bienvenidos a este espacio, en el cual se mostrará el avance correspondiente al módulo de monitoreo de pH y pantalla, parte del proyecto propuesto en el curso Electrónica digital II (2016499 - 4), este módulo es desarrollado por Diana Castaño, Nicolas González, Leonardo Pérez y Roberto Sanchez.

## Contactos:
Diana Patricia Castaño Cortes Código: 25451735 Correo institucional: dpcastanoc@unal.edu.co

Nicolas Eduardo González Padilla Código: 25451730 Correo institucional: negonzalezp@unal.edu.co

Carlos Leonardo Pérez Liévano Código: 25451760 Correo institucional: clperezl@unal.edu.co

Roberto David Sanchez Duarte Código: 25451564 Correo institucional: rodsanchezdu@unal.edu.co

Se aclara que esta NO es una web oficial de la Universidad Nacional de Colombia, somos un grupo de estudiantes que documentan el trabajo desarrollado para el curso de Electrónica digital II.


## Nuestro módulo

A simple vista no se puede tener certeza de si el  medio en el que viven nuestros peces es el idóneo, o si está a punto de convertirse en un lugar peligroso, por eso el cuidado de los peces debe ser una tarea que pueda ser monitoreada en cualquier momento, ejemplo desde el celular. Para ello se pasa de un sensor que depende de la capacidad visual del usuario y de estar en frente del acuario, a poder obtener esta información en cualquier momento en cualquier lugar. La ubicación del sensor va a ser cómoda para los peces y para el acuario sin dañar la estética ni el medio e el que se encuetnran; es necesario qu el acuario se encuentre sobre una base con gabinetes para poder guardar en ellos el correspondiente sistema para procesar la indormación; de igua manera se encontrará una pantalla en las compuertas para poder acceder a la información y a las configuraciones desde ella.

![](https://bitbucket.org/repo/gkbknX5/images/3943759779-Prototipo.png)

## Ventajas

Nuestro AUTOACUARIUM tiene la posibilidad de hacer mediciones periódicas del PH del agua de la pecera, mostrarlo en la pantalla propia del acuario y también enviar la información a su dispositivo móvil, graciasa la implementación del módulo de [comunicaciones.](https://github.com/chacal1231/autoquarium/wiki)

## ¿Qué es el pH?

El pH o potencial de hidrogeniones se puede definir a grandes rasgos como la concentración de iones dentro de una sustancia. Los aniones (HO-) como los cationes (H+) suelen estar presentes en sustancias como el agua en el que conformas moléculas (H20); sin embargo, en una muestra de agua siempre existen iones de los dos tipos que no forman moléculas por lo que pueden afectan el estado de la solución, pudiendo llegar a formas otro tipo de moléculas como un ión hidronio (H3O+), a la concentración de iones (H+) se le llama acidez que depende de su nivel puede llegar a dotar al agua de propiedades nocivas para la salud de los seres vivos. A la hora de pensar en un proyecto como un acuario, es muy importante que el pH sea tomado en cuenta, pues juega un papel fundamental en el medio en el que un ser acuático como un pez habita. 

![Rango de Ph Según especies de pez. fuente: http://acuariored.com](http://acuariored.com/wp-content/uploads/2011/01/ph-03.png)

## **Funcionamiento**

Haciendo uso de un sensor de PH de color y un sensor de color se extrae la información y se envía al usuario y la pantalla del acuario, para tenerla en todo momento y usarla principalmente en caso de estar lejos del acuario. 








![](https://bitbucket.org/repo/goGz9j/images/1652295991-flujo%20de.jpg)

## **Diagramas de flujo general y caja negra**
![](https://bitbucket.org/repo/goGz9j/images/3105538170-Diagrama%20de%20caja%20negra.png)
![](https://bitbucket.org/repo/goGz9j/images/1445679322-Diagrama%20de%20flujo%20general.png)


# Diagrama de caja negra

![Diagrama inicial de caja negra](https://bitbucket.org/repo/K8okjo/images/2536042174-Diagrama%20inicial%20de%20caja%20negra.png)

Como lo muestra el diagrama el funcionamiento básico consiste en censar el ph por medio de un sensor de color ubicado en frente de una pegatina especializada en censado de ph mostrando diferentes tonalidades dependiendo el rango en el que se encuentre. Este sensor se comunicará con el módulo de comunicaciones y seguido este se comunicará con la pantalla, la cuál será la encargada de mostrar toda la información necesaria del proyecto para que el usuario pueda estar informado sin tener que revisar su celular.

# Submódulos planteados

## [Sensor de color](https://github.com/leoperezlievano/Modulo-PH-LCD/wiki/Sensor-de-pH,-usando-un-sensor-de-color)
## [Pantalla LCD](https://github.com/leoperezlievano/Modulo-PH-LCD/wiki/Subm%C3%B3dulo-Pantalla)

# Protocolo de comunicación (I²C)

Se empleará un único protocolo de comunicación para los dos módulos que se realizarán gracias a que tanto el sensor de color como la pantalla tienen protocolo de comunicación I²C. El protocolo tiene una comunicación que se basa en dos señales una señal de reloj y una señal de datos,  en la imagen podemos ver las dos señales y las dos condiciones para que la comunicación funcione, La condición de inicio y de parada.

![Comunicacion](https://bitbucket-assetroot.s3.amazonaws.com/repository/gkbknX5/3069288782-i2c.gif?Signature=8U8X9WluZvInEFemTPABbM88fVg%3D&Expires=1489194655&AWSAccessKeyId=AKIAIVFPT2YJYYZY3H4A&versionId=fVrtw0gRvsPtcfsSXWYQraWQ3KyKYwVI)

Está comunicación permite que un maestro controle a diferentes esclavos por medio de sus dos lineas de comunicación colocando en impedancia alta a los módulos mientras se comunica con un periférico.

# Mapa de memoria

En la siguiente imagen se puede ver el mapa de memoria a ser implementado en el puente Whisbone. Los resaltados en rojo indican la dirección interna para cada uno de los submódulos, de igual forma, las resaltadas en amarillo indican registros de escritura y las resaltadas en azul registros de lectura.

![Mapa de memoria](https://bitbucket.org/repo/K8okjo/images/2807225883-mapa-memoria.png)

# Pantalla

## Funcionalidad

Para la visualización de las variables del AutoAcuarium se hará uso de una pantalla LCD, la cual le permitirá al usuario verificar de forma rápida y sencilla el estado en el cual se encuentra al acuario.

Se usará una pantalla LCD SSD-1306 de 0,96" y resolución de 128x64 píxeles, esta tiene una interfaz I²C la cual permite un fácil manejo y versatilidad debido a que diferentes módulos hacen uso de este protocolo de comunicación. Para el funcionamiento correcto de la pantalla, es necesario usar una alimentación de 7V a 15V con una corriente máxima de salida de 100uA y una corriente máxima de entrada de 15mA. A pesar de ser un pantalla con ua resolución de 128x64 tiene un modo especial de escritura, se tiene la escritura de las 128 columnas sin embargo las 64 filas se llenan de 8 bits en 8 bit, lo cual seria equivalente a decir que consta de 8 filas de bytes. Es necesario emplear una memoria RAM interna para poder modificar los valores de la pantalla se forma secuencial y por bits.

## Diagrama de caja negra del módulo

![Diagrama de caja negra de la pantalla](https://bitbucket.org/repo/K8okjo/images/1631752518-Diagrama%20caja%20negra%20pantalla.png)

## Diagrama de caja módulo pantalla

![Caja entradas pantalla](https://mail.google.com/mail/u/1/?ui=2&ik=ed725b1315&view=fimg&th=15af94573ca732b7&attid=0.1&disp=inline&realattid=f_j0lk5h970&safe=1&attbid=ANGjdJ_RfK-vfOwMRnDlzsh4lPhrVnoZeG05bR5uo4bh3NeJEDGnEp51NpIFKXu1qzqsrtCHoL829YKtSVNTKRAhnjiyDLmFxgHtK0lDNMWO8nAGz-mH9DVPrcD9lag&ats=1490240766987&rm=15af94573ca732b7&zw&sz=w1366-h638)

## Diagrama general Pantalla

![Diagrama_pantalla.jpg](https://bitbucket.org/repo/K8okjo/images/3947653646-Diagrama_pantalla.jpg)

## Diagrama de flujo del módulo

![Diagrama de flujo interno del módulo de pantalla](https://bitbucket.org/repo/K8okjo/images/187994539-Diagrama%20de%20flujo%20pantalla.png)

## Pantalla funcionando![](https://bitbucket.org/repo/goGz9j/images/1220720284-pantalla.gif)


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



## Diagrama del periférico i²C bus Wishbone 

![](https://bitbucket.org/repo/gkbknX5/images/996342933-Diagrama%20wishbone%20i2c.png)

## Diagrama del periférico PH bus Wishbone

![](https://bitbucket.org/repo/gkbknX5/images/3056496467-17668724_10213283926232320_1328570314_o.jpg)

# Diagrama de flujo de las funciones del SOC SENSOR PH


![Screenshot_1.jpg](https://bitbucket.org/repo/goGz9j/images/494390671-Screenshot_1.jpg)
## Diagrama del periférico Pantalla bus Wishbone  

![](https://bitbucket.org/repo/gkbknX5/images/3641367999-Diagrama%20wishbone%20pantalla.png)

[←Volver a la Wiki general](https://bitbucket.org/lookingyou/autoquarium/wiki/Home)