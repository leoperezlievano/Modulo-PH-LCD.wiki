
#Prototipo

![Prototipo del módulo](https://archive.org/download/producto_201702/producto.png)

##Submódulos planteados

* [Sensor de color](https://github.com/leoperezlievano/Modulo-PH-LCD/wiki/Sensado-de-pH-por-medio-de-un-sensor-de-color)
* [Medidor continuo de pH](https://github.com/leoperezlievano/Modulo-PH-LCD/wiki/Subm%C3%B3dulo-Medidor-continuo-de-pH)
* [Pantalla LCD](https://github.com/leoperezlievano/Modulo-PH-LCD/wiki/Subm%C3%B3dulo-Pantalla)

## Marco Teórico

* **pH** = El pH o potencial de hidrogeniones se puede definir a grandes rasgos como la concentración de iones dentro de una sustancia. Los aniones (HO-) como los cationes (H+) suelen estar presentes en sustancias como el agua en el que conformas moléculas (H20); sin embargo, en una muestra de agua siempre existen iones de los dos tipos que no forman moléculas por lo que pueden afectan el estado de la solución, pudiendo llegar a formas otro tipo de moléculas como un ión hidronio (H3O+), a la concentración de iones (H+) se le llama acidez que depende de su nivel puede llegar a dotar al agua de propiedades nocivas para la salud de los seres vivos. A la hora de pensar en un proyecto como un acuario, es muy importante que el pH sea tomado en cuenta, pues juega un papel fundamental en el medio en el que un ser acuático como un pez habita. 

![Rango de Ph Según especies de pez. fuente: http://acuariored.com](http://acuariored.com/wp-content/uploads/2011/01/ph-03.png)

## Diagrama de caja negra

![Diagrama inicial de caja negra](https://bitbucket.org/repo/K8okjo/images/2536042174-Diagrama%20inicial%20de%20caja%20negra.png)

Como lo muestra el diagrama el funcionamiento básico consiste en censar el ph por medio de un [sensor de color](https://github.com/leoperezlievano/Modulo-PH-LCD/wiki/Subm%C3%B3dulo-Detector-de-color) ubicado en frente de una pegatina especializada en censado de ph mostrando diferentes tonalidades dependiendo el rango en el que se encuentre. Este sensor se comunicará con el módulo de comunicaciones y seguido este se comunicará con la [pantalla] (https://github.com/leoperezlievano/Modulo-PH-LCD/wiki/Subm%C3%B3dulo-Pantalla), la cuál será la encargada de mostrar toda la información necesaria del proyecto para que el usuario pueda estar informado sin tener que revisar su celular.

#Protocolo de comunicación

Se empleará un único protocolo de comunicación para los dos módulos que se realizarán gracias a que los dos sensores tiene comunicación I²C. El protocolo tiene una comunicación que se basa en dos señales una señal de reloj y una señal de datos,  en la imagen podemos ver las dos señales y las dos condiciones para que la comunicación funcione, La condición de inicio y de parada.

![Comunicacion](https://bitbucket-assetroot.s3.amazonaws.com/repository/gkbknX5/3069288782-i2c.gif?Signature=8U8X9WluZvInEFemTPABbM88fVg%3D&Expires=1489194655&AWSAccessKeyId=AKIAIVFPT2YJYYZY3H4A&versionId=fVrtw0gRvsPtcfsSXWYQraWQ3KyKYwVI)

Está comunicación permite que un maestro controle a diferentes esclavos por medio de sus dos lineas de comunicación colocando en impedancia alta a los módulos mientras se comunica con un periférico.

[←Volver a la Wiki general](https://bitbucket.org/lookingyou/autoquarium/wiki/Home)