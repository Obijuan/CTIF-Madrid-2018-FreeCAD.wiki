# Empezamos

Vamos a ver qué cosas de impresión 3D hay por ahí...

## Repositorios de piezas en 3D

* [Thinguiverse](https://www.thingiverse.com/) (Makerbot) 
* [Youmagine](https://www.youmagine.com/) (Ultimaker)
* [Piezas de Obijuan en Github](https://github.com/Obijuan/3D-parts/wiki)

## Qué se ha cocido en FreeCAD desde la última sesión
* [Repo de FreeCAD en Github](https://github.com/FreeCAD/FreeCAD)

# Configuración

Arrancar FreeCAD. ¡Nos aseguramos que estamos en **FreeCAD 0.17**! (Ayuda/Acerca Freecad)

* Entrar en **escenario Part**
* Entramos en **Editar/Preferencias**
* **Idioma**: General/General/Idioma
* **Iniciar con Part**: General/General/Iniciar (Escenario Part)
* **Documento nuevo al arrancar**: General/Documento/Crear un documento nuevo al iniciar
* **Navegación Blender**: Visualización/Vista 3D/Navegación 3D = Blender
* **Antialiasing**: Visualización/Vista 3D/Anti-aliasing (MSAA 8x)
* **Fondo**: Visualización/Colores/Color de Fondo
* **Refinado**: Diseño de piezas/General/Configuraciones del modelo: Activar las 3 opciones

* **Cerrar FreeCAD** y volver a entrar para asegurarse que todo está ok

# Objeto primitivo: cilindro

* Colocar cilindro
* Observar la generatriz
* ¡La generatriz NO sale si estamos en modo sombreado!. Probar en diferentes modos: alhambrico, sombreado...
* Propiedades del cilincro: Radio, Altura, Ángulo
## **Ejercicio 1**: Ficha de casino

* Hacer un ficha de casino. Es un cilindro con las siguientes medidas: Radio:20mm (40 diámetro). Altura: 3mm.
* Exportar la ficha de casino a formato STL, para imprimir en 3D

# Imprimiendo en 3D

## Laminando con Repetier

**NOTA**: Repetier Host NO ES SOFTWARE LIBRE. Se incluye en esta documentación porque es el empleado por el fabricante de la máquina del curso. Yo no lo uso, y entra en conflico con mi ética personal. El software de laminado que uso es [Cura](https://ultimaker.com/en/products/ultimaker-cura-software) o [Slic3r](http://slic3r.org/), que sí son software libre, y por tanto, cualquier desarrolladore de la comunidad los puede estudiar, modificar, mejorar o distribuir

* [Descargar e Instalar Repetier Host](https://www.repetier.com/)

* **Abrir la ficha de casino** (fichero STL): Archivo/Archivo o bien arrastrar el fichero

* Para laminar, nos vamos a la pestaña "Slicer" y le damos a la opción "Slice con curaengine" (en mi caso). Esto depende del laminador instalado debajo

* Desde la pestaña "Print Preview" podemos ver los detalles del laminado

* Pinchamos en Mostrar Rango de capas
* Primera capa: 0
* Ultima capa: usamos la barra de desplazamiento (slider) para ver las capas

* Exportamos el fichero GCODE a un fichero, o lo guardamos directamente en una tarjeta SD
* Otra opción: Conectar el ordenador a la impresora y usar la pestaña Control Manual

## Ejercicio 2: Imprimir ficha de casino

Imprimiremos la ficha de casino que hemos creado en el apartado anterior

## Ejercicio 3: Soporte para el móvil

Mientras se imprime la ficha o fichas, en paralelo se propone este ejercicio:

Diseñar un soporte de móvil usando Cubos, traslaciones y Uniones

# Copia de Objetos

* Colocar un cubo
* Copiarlo con Copy & paste
* Los dos cubos son independientes
* Unir los dos cubos formando un objeto compuesto
* Hacer la copia del nuevo objeto con copy & paste (sin copiar dependencias)
* Mostrar que los cubos báscicos son los mismos

* **Ejemplo**: pieza de lego de 4 tetones (copias de cilindros)

## **Ejercicio**: Pieza de Lego

Hacer una pieza de lego de 6 tetones

## **Ejercicio**: Moneda de Space Invaders

Usando cubos de 10mm para representar pixeles, diseñaremos la moneda del mítico juego Space Invaders

![](https://github.com/Obijuan/CTIF-Madrid-2018-FreeCAD/raw/master/Sesion-2/space%20invader%20snip.PNG)

# Operación de Diferencia

Realizaremos un **taladro** en la caja. Usaremos el cilindro como **broca de la taladradora** y la **operación de diferencia** para restárselo a la caja

* Colocar caja de 10,10,2
* Cilindro de radio 1.6mm
* Ejemplo: Lo situamos en el centro de la caja, en la posicion x=5, y=5, z=0

![](https://github.com/Obijuan/mycourses/raw/master/2017-04-21-UHU-Huelva-FreeCAD/wiki/gc-03-cilindro.png)

* **Desplazamos** el cilindro en el **eje z** para que **atraviese** la caja por completo

![](https://github.com/Obijuan/mycourses/raw/master/2017-04-21-UHU-Huelva-FreeCAD/wiki/gc-04-taladro-1.png)

* Relizamos la diferencia

![](https://github.com/Obijuan/mycourses/raw/master/2017-04-21-UHU-Huelva-FreeCAD/wiki/gc-05-taladro-2.png)

Al hacer la operación de diferencia, **aparece un nuevo objeto** resultado de la restar al primer objeto el segundo. En total tendremos 3 objetos. Los objetos originales están ocultos

Esto nos permite poder **modificar la pieza sin tener que volver a hacer la operación**. Si modificamos el radio del cilindro, automáticamente se **recalculará** la pieza. Lo mismo con las dimensiones de la caja

Al ir creando el **árbol de operaciones**, es imporante **nombrar** los diferentes objetos (documentar) para poder encontrarlos más fácilmente cuando el diseño crezca

Para **eliminar el corte**, simplemente borramos el nuevo objeto creado. Los objetos originales no se borrarán

* **Ejemplo**: Pieza con 2 taladros. Antes de hacer la diferencia, unimos los taladros (la diferencia sólo permite 2 elementos)

### Ejercicio: Pieza de mecano

Diseñar una pieza de mecano con 5 taladros. Usar **copy&paste** para duplicar los cilindros de los taladros

![](https://github.com/Obijuan/mycourses/raw/master/2017-04-21-UHU-Huelva-FreeCAD/wiki/gc-07-pieza-mecano.png)

### Ejercicio: Porta-Pendrives

Hacer un porta-pendrives para tres

### Ejercicio Porta-pendrive redondeado

Modificar el portapendrive anterior para que los lados derecho e izquierdo estén redondeados (usandos cilindros)

### Ejercicio: Castillo básico

* Hacer el castillo básico

### Ejercicio: Anillo Osito

* Hacer el anillo osito

### Ejercicio: Anillo Diablillo

* Hacer el anillo de diablillo

# Repeticiones

* Mostrar cómo repetir objetos: Draft/array
* Ejemplo: Pieza de mecano de 10 taladros
* Ejemplo: Pieza de mecano de 2x10 taladros
* Ejercicio: Pieza de Lego de 5x10 tetones




