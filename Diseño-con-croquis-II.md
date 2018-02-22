

# Elementos básicos y restricciones

* Nota para el profesor: **Activar Keymon!**
* Creamos un croquis nuevo: Part Design --> Body --> crear croquis
* Deshabilitar las **restricciones automáticas** 

## Puntos

* Colocar un **punto**. Salimos del modo "Puntos" con el botón derecho del ratón o la tecla ESC
* Observamos que hay un "punto" rojo en pantalla. También en la parte izquierda
* Ponemos más puntos
* Los seleccionamos directamente con el botón izquierdo del ratón. Las selecciones se acumulan 
* Con **SUPR** los borramos
* Con botón izquierdo podemos sacar una ventana para **selección múltiple**
* Dejamos sólo 1 punto
* **Grados de libertad**: 2
* Borramos

## Líneas

* Entramos en modo lína
* Colocamos una
* Terminamos dando al botón derecho o con ESC
* Movemos un punto de la línea
* Movemos el otro
* Movemos los dos puntos (movimiento de líne)
* Líneas: Son objetos propios (incluyen los puntos extremos)
* Con 1 línea: Tenemos **4 grados de libertad**
* Borrar línea: Seleccionamos y le damos a SUPR


## Restricción de coincidencia

* Ponemos dos líneas
* Hay 8 grados de libertad
* Seleccionamos 2 puntos, uno de cada línea
* Aplicamos **restricción de coincidencia** --> Bajamos 6 grados de libertad
* **¡OJO!** No confundir con el botón de punto
* Restricción aparece en la parte izquierda
* La podemos eliminar: bien pinchando en la restricción izquierda y dándole a SUPR. O Bien en el punto y pulsado SUPR
* El **origen** es un punto fijo sobre el que podemos aplicar esta restricciones
* La aplicamos y la eliminamoms
* Ponemos 2 líneas más
* Aplicamos las restricciones de coincidencia para crear un **polígono de 4 lados**
* **Grados de libertad: 8**
* Lo convertiremos en un rectángulo aplicando más restricciones

## Restricción de horizontalidad

* La aplicamos a la linea inferior. Queda paralela al eje x (rojo)
* Aparece en la izquierda, y también sobre la línea
* **Grados de libertad: 7**
* La eliminamos para ver cómo se hace
* La volvemos a poner
* Ponemos restricción de horizontalidad a la linea superior
* **Grados de libertad: 6**

## Restricción de verticalidad
* Hacemos lo mismo pero con la arista derecha y la restriccion de verticalidad
* **Grados de libertad: 5**
* La linea derecha forma un ángulo recto con la inferior y con la superior
* Ponemos la restricción de verticalidad a la arista izquierda
* **Grados de libertad: 4**: Altura, anchura y posición de un vértice

## Restricciones: Distancia horizontal y vertical

* Fijamos la distancia de la arista inferior: 100mm
* Nos aparece en la izquierda
* Podemos mover la cota, para colocarla donde queramos
* Podemos ocultarla
* Podemos borrarla (SUPR)
* Podemos modificar su valor con doble click
* Fijar la distancia de alguna de las aristas verticales: 60mm
* Podemos ver sólo las cotas (Filtro de la parte izquierda: Datos de referencia)
* **Grados de libertad: 2**
* El objeto ahora se puede mover y no cambia su forma
* Para posicionarlo: Elegimos un vértice y lo fijamos al origen con una restricción de coincidencia
* Ahora El rectángulo se pone verde: TODOS los grados de libertad están fijados!
* Eliminamos esta última restricción
* Fijamos las distancias horizontales y verticales para que el vértice de la esquina inferior izquierda se sitúe en la posición 20, 30 por ejemplo
* Tendremos una cosa como esta:

![](https://github.com/Obijuan/CTIF-Madrid-2018-FreeCAD/raw/master/wiki/S5/pant-01.png)

* Por último lo extruimos. Por ejemplo 10mm
* **Ejercicio 1**: Hacer el Monolito de 2001 Odisea del espacio mediante la extrusión de un croquis. USANDO SOLO LÍNEAS y las restricciones que hemos visto hasta ahora. Dimensiones: 10x40x90

## Polilínea

* Creamos un boceto nuevo
* Tiramos una polilínea con 2 líneas
* Le damos al botón derecho para dejar de tirar líneas. PERO seguimos en modo polilínea. Podemos tirar otras polilíneas. Le volvemos a dar al botón derecho para salir del modo polilíneas
* Observamos que se han creado dos líneas y 1 restricción de coincidencia: igual que si lo hubiésemos hecho sólo con líneas
* Tiramos varias polilíneas para practicar
* Borramos todo y hacemos un **contorno cerrado, de 4 lados**
* Aplicamos **restricción de coincidencia** para cerrarlo

## Restricciones automáticas

* Activamos las restricciones automáticas (parte de la izquierda)
* Creamos un croquis nuevo
* Empezamos la polilínea. Vamos a hacer un **rectángulo** en sentido horario
* Tiramos una línea horizontal. La ponemos horizontal "a ojo" hasta que veamos que automáticamente nos aparece la restricción de horizontalidad.
* Tiramos la vertical y hacemos lo mismo: la bajamos a ojo hasta que se active restricción de verticalidad
* Luego a la izquierda y luego arriba
* Cerramos poniendo el punto final sobre el inicial y comprobando que se activa la restricción de coincidencia

* **Ejercicio**: Hacer varios rectángulos con las restricciones automáticas, para practicar. Comprobar que han aparecido todas las restricciones

## Restricción de igualdad

* Creamos un rectángulo con restricciones automáticas
* Añadimos **restriccción de igualdad** entre un vértice horizotal y uno vertical
* **¡Tenemos un cuadrado!**
* Fijar uno de los vértices al origen
* Le damos un tamaño de lado de 50 (bien al vertical o al horizontal)
* Extruimos (100mm)

## Modificación del croquis en 3D

* Abrimos el croquis haciendo doble click sobre él
* Por defecto, todos los objetos que hay se ocultan para que no nos molesten
* Desde la pestaña "Modelo" activamos el objeto que hemos creado (si no le hemos cambiado el nombre será Pad)
* Pasamos a vista modelo de alambres y vemos el objeto en 3D
* Eliminamos la medida de 50mm y la restricción de igualdad
* Movemos uno de los vértices del rectángulo (del croquis) y pnchamos en actualizar
* Nos aparecerá el nuevo objeto modificado
* Activamos la opción "Actualizar automáticmente"
* Ahora al mover el vértice automáticamente se nos recompone la figura
* Ponemos el modo "Como es" para verlo sólido

* **Ejemplo**: Vamos a añadir una arista nueva al croquis, para que sea un pentágono (no regular)
* Ponemos modo de alhambres para ver mejor el croquis
* Eliminamos una de las aristas
* Con la polilínea creamos 2 aristas para cerrar el croquis
* Ponemos el modo "como es" para ver el nuevo objeto
* Quitamos todas las restricciones de verticalidad y horizontalidad
* Y jugamos con el objeto
* Probar a añadir más aristas

## Rectángulo

* Crearemos un croquis rectangular usando la **herramienta del rectángulo**
* Nos aparece un rectángulo con las restricciones que ya conocemos
* **Tiene 4 grados** de libertad: falta por especificar su altura, anchura y posición (x,y)
* Podemos trabajar con él igual que si lo hubiésemos hecho con la polilínea: elimar aristas, restricciones, etc...

* **Ejercicio 2**: Dibujar esta viga en H, Usando una polilínea con restricciones automáticas. Añadir restricciones de igualdad y cotas

* Reforzamos las partes interiores con un **chaflán de 4mm**

![](https://github.com/Obijuan/mycourses/raw/master/2017-01-10-CTIF-Madrid-FreeCAD/sesion-4/08-02-viga-H.png)

## Restricción de pertenencia a línea

* Hacer un rectángulo
* Hacer otro sin una arista
* Hacer que la arista horizontal superior esté alineada con la superior del otro rectángulo

* **Ejercicio 3**: Soporte del móvil usando croquis

![](https://github.com/Obijuan/CTIF-Madrid-2018-FreeCAD/raw/master/wiki/S5/pant-02.png)

* Le damos un **redondeo de 3mm** a las aristas verticales

## Restricción de simetría

* Ejemplo de **simetría en el eye y**: Sección en U
* Ejemplo de **simetría en el eje x**: Pieza en cruz
* Rectángulo con **simetría en origen**
* **Ejercicio 4**: Marco

![](https://github.com/Obijuan/CTIF-Madrid-2018-FreeCAD/raw/master/wiki/S5/pant-03.png)

* Aplicar un **redondeo exterior de 3mm** y uno **interior de 1mm**

## Líneas auxiliares

* Crear un **triángulo isósceles**
* Base con restricción horizontal
* Dibujar la **altura** y convertirla en **línea auxiliar**
* Restricción: **Fijar el angulo** entre base y un lado del triángulo
* Fijar el ángulo entre la altura y uno de los lados

## Rectángulo auxiliar fijado a uno exterior

* Creamos boceto nuevo
* Rectángulo auxiliar, con simetría en el origen
* Rectángulo exterior
* Línea auxiliar entre esquina superior izquierda de los rectángulos, a 45 grados
* Fijar distancia entre rectángulos
* Esto se usa mucho. Nos permite posicionar taladros y rectángulos en las esquinas del rectángulo auxiliar

## Base rectangular con taladros

* Creamos un nuevo objeto: **Circunferencia**
* Lo posicionamos en una esquina del rectángulo auxiliar
* Colocamos tres circunferencias más en los vértices
* Aplicamos **restricción de igualdad** a las circunferencias
* Extruir!
* Los contornos exteriores los extruye. Los interiores los vacía

* **Ejercicio 5**: Base de 60x40mm con 4 taladros en las esquinas. Añadir un taladro central del 20mm de diámetro
 
## Composición de croquis

* **Regla básica**: Siempre tienen que estar sobre un **plano de referencia**. Si no existe, hay que crearlo

* **Ejemplo**: Haremos una mesa simple, con 4 patas cilíndricas. Será de pequeñas dimensiones

* Empezamos haciendo **un tablero** de por ejemplo 60x30, centrado en el origen, en un boceto apoyado en el **plano xy**. Espesor de 3mm
* Seleccionamos la cara inferior y colocamos un **plano de referencia**
* Creamos un croquis nuevo
* Rectángulo auxiliar para colocación de patas, con simétrico respecto al origen
* **Referencia a geomería exterior**: arista superior del tablero
* Diagonal auxiliar a 45 grados
* Colocar las circunferencias
* Radio: 2
* Fijar distancia
* Todos los radios iguales: restricción igualdad
* Extruir!

## Ejercicios:

* **Ejercicio 6**: Pieza de mecano

![](https://github.com/Obijuan/CTIF-Madrid-2018-FreeCAD/raw/master/wiki/S5/pant-04.png)

* **Ejercicio 7**: Pieza de Lego

* **Ejercicio 8**: Portapendrives

## Extrusión por revolución






