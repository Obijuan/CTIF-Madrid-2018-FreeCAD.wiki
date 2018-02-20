# Qué se ha cocido en FreeCAD desde la última sesión
* [Repo de FreeCAD en Github](https://github.com/FreeCAD/FreeCAD)

# Diseño a partir de ficheros SVG

Continuamos donde lo dejamos el día pasado: vamos a seguir practicando con la extrusión de diseños hechos en formato SVG, con Inkscape

## Calcando dibujos a mano

* Una forma muy divertida de hacer diseños es "calcando" imágenes. Y sobre todo es muy útil para los que no sabemos dibujar bien. La técnica es la siguiente: bajamos una imagen de internet, con el logo o imagen que queremos sacar. La importamos en el programa Inkscape. Colocamos una "capa" encima. Y calcamos digitalmente

### Ejercicio 1: Calcando una llave a mano

* Usaremos esta imagen de prueba

![](https://github.com/Obijuan/CTIF-Madrid-2018-FreeCAD/raw/master/Sesion-4/01-1-llave-basica.png)

* Abrimos Inkscape
* Añadimos la imagen
* Bloqueamos la capa
* Creamos una capa nueva encima
* Empezamos a "calcar", tirando rectas
* Guardamos en un fichero nuevo (llave2.svg) solo el dibujo (sin imagen)
* Creamos un rectángulo de 30x60mm
* Escalamos la llave y lo metemos dentro del rectángulo "más o menos"
* Guardamos el fichero svg
* Lo importamos en Inkscape
* Extruimos sus partes
* Realizamos operaciones booleanas para crear la llave final

### Ejercicio 2: Moneda con nuestro perfil

![](https://github.com/Obijuan/CTIF-Madrid-2018-FreeCAD/raw/master/Sesion-4/03-5-perfil-mejorado.png)

* Nos hacemos una foto con el móvil
* La importamos con el inkscape
* La calcamos
* La guardamos en otro fichero, sin la foto
* La reducimos de tamaño
* Importamos en Freecad
* Extruimos
* Puede ocurrir que nos de un error y no sepa extruir
* Desde Draft: Descomponemos la figura (flecha abajo)
* Desde Draft: La volvemos a componer (flecha arriba)
* Extruimos
* Construimos la moneda

* **Ejemplo**: Moneda con perfil mejorado

## Vectorizando imágenes

* Con Inkscape podemos vectorizar imágenes automáticamente, sin tener que calcarlas a mano
* Esto lo hacemos con la opción path/trace bitmap

### Ejemplo 1: Like!

![](https://github.com/Obijuan/CTIF-Madrid-2018-FreeCAD/raw/master/Sesion-4/04-2-like.jpg)

### Ejemplo 2: Mapa de españa

* Para simplificar, nos quedaremos sólo con el contorno de la península

![](https://github.com/Obijuan/CTIF-Madrid-2018-FreeCAD/raw/master/Sesion-4/05-1-mapa-espana.jpg)

# Diseño con Croquis

## Un paseo rápido por los croquis

* NO activar la cruz de los ejes
* Nos vamos al módulo part design
* Creamos un cuerpo
* Seleccionamos el plano base (xy)
* Importante: con la lupa volvemos a la vista vertical croquis
* Hacemos una polilínea (sin restricciones)
* Cerramos croquis
* Vemos los planos de referencia
* Se pueden ocultar partes, como cualquier otro objeto
* Pinchando en el croquis volvemos al modo edición
* Podemos mover los puntos
* Cerramos
* operación de extrusión

* Croquis en el plano xz
* Extrusión
* Croquis en el plano zy
* Extruión

* Vaciados
* Colocando un plano de referencia
* vaciado y extrusion en ese plano
* Edición de los bocetos del croquis
* Idea de cuepo: un objeto solido formado por la unión de cosas hechas con croquis

## Aplicando restricciones. Rectángulo extruido

* IMPORTANTE: quitar las RESTRICCIONES AUTOMATICAS
* 4 lineas separadas
* Tota 8 puntos. Cada punto 2 coordenadas 8x2 = 16. Tenemos que establecer
*  16 valores para dejar fijada nuestro objeto
*  Partimos de lo más general: Cualquier cosa con 4 líneas
* Restriccion 1: Coincidencia de puntos
* Quitar restricción y volver a poner
* Contorno cerrado de 4 lados: Genérico: incluye todos las posibles figuras
*  con 4 lados.  4x2 = 8 grados de libertad
* Restricción 2: Horizontalidad
* Quitar y volver a poner
* Ahora tenemos todas las figuras de 4 lados con dos lados paralelos
* 6 grados de libertad
* Restricción 3: Verticalidad
* Quitar y volver a poner
* Ya tenemos todos los posibles rectángulos 4 grados de libertad. Todavía
* hay infinitos
* Restricción 4: Cota horizontal
* Quitar y volver a poner: 3 grados libertad
* Restricción 5: Cota vertical
* Quitar y volver a poner: 2 grados libertad: posicion
* Restricción 6: Fijar coordenadas de un vértice. Verde. Listo!
* CUIDADO: Restricciones redundantes!!!!!!!!!!!!

* **Ejercicio**: Hacer el rectángulo de 40 x 30 DESDE 0, a partir de líneas

## Aplicando restricciones II
* Repetimos el mismo rectángulo, pero con MULTILINEA: Normalmente los contornos cerrados siempre los hacemos con multilinea
* Hacemos una multilinea cerrada
* Observamos que han aparecido restricciones de coincidencia en los puntos
* En cualquier momento las podemos quitar
* Añadimos las restricciones de verticalidad y horizontalidad
* Añadimos las cotas verticales y horizontales
* Fijamos la posición de un vértice

* **Ejercicio**: Hacer el mismo rectángulo anterior, desde 0 pero usando la multilinea

## Aplicando restriciones: III

* Haremos un cuadrado, pero usando la herramienta de rectángulos
* Fijarse en que ya aparecen las restricciones
* Quitar una arista
* Volver a añadirla
* Añadimos las cotas verticales y horizontales
* Quitar una cota
* RESTRICCION DE IGUALDAD!!!! ---> Cuadrados!!!
* Añadimos la posición de un vértice, pero MEDIANTE COTAS

* **Ejercicio**: Hacer el cuadrado, a partir de la herramienta de rectángulos

## Ejemplo: Viga en H
* Idea: Filosofia de diseño. Como vamos de lo general a lo detallado, añadiendo restricciones
* RESTRICCIONES AUTOMATICAS ACTIVADAS

![](https://github.com/Obijuan/mycourses/raw/master/2017-01-10-CTIF-Madrid-FreeCAD/sesion-4/08-02-viga-H.png)

## Ejercicio: Soporte del móvil usando croquis



