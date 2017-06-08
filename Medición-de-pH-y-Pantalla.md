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
iones periódicas del PH del agua de la pecera, mostrarlo en la pantalla propia del acuario y también enviar la información a su dispositivo móvil, graciasa la implementación del módulo de [comunicaciones.](https://github.com/chacal1231/autoquarium/wiki)


![](https://bitbucket.org/repo/gkbknX5/images/2246100752-Prototipo.png)

## ¿Qué es el pH?

El pH o potencial de hidrogeniones se puede definir a grandes rasgos como la concentración de iones dentro de una sustancia. Los aniones (HO-) como los cationes (H+) suelen estar presentes en sustancias como el agua en el que conformas moléculas (H20); sin embargo, en una muestra de agua siempre existen iones de los dos tipos que no forman moléculas por lo que pueden afectan el estado de la solución, pudiendo llegar a formas otro tipo de moléculas como un ión hidronio (H3O+), a la concentración de iones (H+) se le llama acidez que depende de su nivel puede llegar a dotar al agua de propiedades nocivas para la salud de los seres vivos. A la hora de pensar en un proyecto como un acuario, es muy importante que el pH sea tomado en cuenta, pues juega un papel fundamental en el medio en el que un ser acuático como un pez habita. 

![Rango de Ph Según especies de pez. fuente: http://acuariored.com](http://acuariored.com/wp-content/uploads/2011/01/ph-03.png)

## **Funcionamiento**

Haciendo uso de un sensor de PH de color y un sensor de color se extrae la información y se envía al usuario y la pantalla del acuario, para tenerla en todo momento y usarla principalmente en caso de estar lejos del acuario. 








![](https://bitbucket.org/repo/goGz9j/images/1652295991-flujo%20de.jpg)

## Escala PH sensor Seachem
![](https://bitbucket.org/repo/goGz9j/images/2174940678-phacme.png)


## Demostración de funcionamiento
![](http://fotos.subefotos.com/a19fa1c9fd65a994a934c5dfbaafe36fo.gif)
## Demostración de funcionamiento zoom


![](https://bitbucket.org/repo/goGz9j/images/2955876402-pruebagif1.gif)



## **Diagramas de flujo general y caja negra**
![](https://bitbucket.org/repo/goGz9j/images/3105538170-Diagrama%20de%20caja%20negra.png)
![](https://bitbucket.org/repo/goGz9j/images/1445679322-Diagrama%20de%20flujo%20general.png)

## Modelo 3D
![](https://bitbucket.org/repo/gkbknX5/images/4077451029-Collage%202017-06-07%2022_02_44.jpg)

Se realizó un prototipo 3D para implementar dentro del acuario, donde se pretende dejar el sensor de color y la pantalla juntos, sin embargo por comodidad la pantalla se puede sacar del módulo y simplemente quedaría el sensor de color. De la estructura sobresale el sensor (únicamente el receptor de luz) y los dos LEDs para poder iluminar la papeleta del medidor de [pH Alert®](http://www.seachem.com/ph-alert.php).

![](https://bitbucket.org/repo/gkbknX5/images/924101476-modelo3D3.png)

## Diagrama de caja negra

![Diagrama inicial de caja negra](https://bitbucket.org/repo/K8okjo/images/2536042174-Diagrama%20inicial%20de%20caja%20negra.png)

Como lo muestra el diagrama el funcionamiento básico consiste en censar el ph por medio de un sensor de color ubicado en frente de una pegatina especializada en censado de ph mostrando diferentes tonalidades dependiendo el rango en el que se encuentre. Este sensor se comunicará con el módulo de comunicaciones y seguido este se comunicará con la pantalla, la cuál será la encargada de mostrar toda la información necesaria del proyecto para que el usuario pueda estar informado sin tener que revisar su celular.

# Submódulos planteados

## [Pantalla LCD](https://github.com/leoperezlievano/Modulo-PH-LCD/wiki/Subm%C3%B3dulo-Pantalla)
## [I²C](https://github.com/leoperezlievano/Modulo-PH-LCD/wiki/Perif%C3%A9rico-I2C)
## [PH](https://github.com/leoperezlievano/Modulo-PH-LCD/wiki/M%C3%B3dulo-PH)

# Mapa de memoria

En la siguiente imagen se puede ver el mapa de memoria a ser implementado en el puente Whisbone. Los resaltados en rojo indican la dirección interna para cada uno de los submódulos, de igual forma, las resaltadas en amarillo indican registros de escritura y las resaltadas en azul registros de lectura.

![Mapa de memoria](https://bitbucket.org/repo/K8okjo/images/2807225883-mapa-memoria.png)




[←Volver a la Wiki general](https://bitbucket.org/lookingyou/autoquarium/wiki/Home)