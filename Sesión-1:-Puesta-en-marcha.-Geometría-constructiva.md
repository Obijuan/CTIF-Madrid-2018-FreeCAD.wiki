# Presentación

* [Obijuan](https://github.com/Obijuan)(En Github)
* [FreeCAD](http://www.freecadweb.org/?lang=es_ES)
  * Versión estable actual: 0.16
  * En Febrero/Marzo 2018 se libera la 0.17
* Mostrar diseño complejo: Prusa i3
* FreeCAD y Patrimonio tecnológico de la humanidad
  * Biblioteca de conocimiento
  * Formatos abiertos: Nunca perderás información
* [Github FreeCAD](https://github.com/FreeCAD)
  * FreeCAD/src/Base/Axis.cpp
  * Personas que aportan
  * Ver los últimos commits

## Tutoriales FreeCAD

Puedes aprender sobre FreeCAD con estos **Videotutoriales**:

* **FreeCAD. Temporada I** ([Wiki](http://www.iearobotics.com/wiki/index.php?title=Dise%C3%B1o_de_piezas_con_Freecad)) ([Vídeos](https://www.youtube.com/watch?v=2_DbFzFV9D4&list=PLmnz0JqIMEzWQV-3ce9tVB_LFH9a91YHf))

* **FreeCAD. Temporada II** ([Wiki](http://www.iearobotics.com/wiki/index.php?title=Tutorial_Freecad._Temporada_2)) ([Vídeos](https://www.youtube.com/playlist?list=PLmnz0JqIMEzUqEM-nxqhZoDaqszVXijOb))

**NOTA**: En estos tutoriales se usa la versión **0.13**. Las ideas de cómo diseñar son las mismas, pero las opciones concretas de cómo hacer las cosas tiene ligeros cambios con respecto a la versión 0.17

# Instalación de FreeCAD

* Desde su página. Nos vamos a la [zona de Descargas](https://www.freecadweb.org/wiki/Download)
* Sin embargo, [instalaremos la 0.17](https://github.com/FreeCAD/FreeCAD/releases/tag/0.17_pre)

# Descarga de ejemplos

* [Sesion-1-freecad-ejemplos.zip](https://github.com/Obijuan/CTIF-Madrid-2018-FreeCAD/raw/master/Sesion-1/Sesion-1-freecad-ejemplos.zip)

# Navegación básica

¡Empezamos con FreeCAD! Vamos a navegar por algunos **proyectos ya hechos**, para familiarizarnos con la interfaz gráfica y la navegación en 3D

#### Ejemplo 1: Escenario con botella, lata y moneda

* Abrir el ejemplo 01-bottle-can-euro.fcstd

#### Notas
* Configuración del Idioma

* Enseñar a cambiar el estilo de la navegación  
* Configurar para navegación Blender  
* Zoom in/out: Con rueda del ratón
* Rotación de la cámara: Apretar botón central + mover ratón
* Desplazamiento de la cámara: Apretar botón central + mover ratón + shift
* Ajustar el modelo 3D a la pantalla
* Ajustar el modelo 3D seleccionado a la pantalla 
* Vista ortográfica / perspectiva
* Botón de vistas: axonometrica, frontal, lateral, superior
* Botón de estilo
* crear una vista nueva
* Organizar las ventanas en mosaico
* Acoplar/desacoplar ventanas
* Quitar y poner panel (vista combinada)
* Desacoplar panel
* Ocultar/ver piezas (espacio)
* Arbol de piezas
* Vistas: Congelacion y almacenamiento

* **Ejercicio 1**: Crear 4 vistas diferentes: una de la botella, otra de la lata de coca-coca, otra del euro y otra del conjunto

* **Ejercicio 2**: Guardar las vistas en un fichero. Cerrar Freecad. Abrir Freecad. Restaurar las vistas

* **Ejercicio 3**: Colocar 4 ventanas diferentes. En cada una pondremos una de las vistas que hemos creado anteriormente

### Ejemplo 2: Cúpula geodésica (domo)

En este ejemplo vemos una **cúpula geodésica**, formada por varillas de madera y piezas impresas, de 4m de diámetro y 2m de alto

![](https://github.com/Obijuan/mycourses/raw/master/2017-04-21-UHU-Huelva-FreeCAD/wiki/Freecad-Intro-04-domo.png)

* Abrir el fichero: [02-domo-3D.fcstd](https://github.com/Obijuan/mycourses/raw/master/2017-04-21-UHU-Huelva-FreeCAD/01-intro/02-domo-3D.fcstd)

* [Aquí puedes encontrar más información sobre el domo y su montaje](https://github.com/TecnoLab/domocraft/wiki)

#### Notas
* Ver las diferentes carpetas del domo
* Ver las piezas impresas de cerca
* Ver la lista de materiales
* Ocultar /  Mostrar piezas (espacio)

* **Ejercicio 4**: Crear las siguientes vistas: una con el domo sólo con las varillas azules y sus piezas. Otra sólo con las varillas blancas y sus piezas. Otra con la lista de materiales vista desde arriba. Y una cuarta con el detallde del ensamblaje de los tetones

#### Ejemplo 3: Prusa i3

Vamos a ver el **modelo 3D** de la impresora 3D **Prusa i3**. Abrimos el fichero 03-prusa-hephestos-assembly.fcstd

![](https://github.com/Obijuan/mycourses/raw/master/2017-04-21-UHU-Huelva-FreeCAD/wiki/Freecad-Intro-02-Prusa.png)

El fichero pesa bastante, por lo que FreeCAD **tardará unos minutos en abrirlo**. Este modelo contiene sólo el **ensamblaje de la Impresora**. Para ver cómo están modelados los diferentes elementos consultar:

* [Pieza de la impresora Prusa Hephestos en Github](https://github.com/bq/prusa-i3-hephestos)
* [Vitaminas y electrónica: En la biblioteca de piezas de FreeCAD](https://github.com/FreeCAD/FreeCAD-library)

# Geometría Constructiva

Hay varias técnicas de modelado en 3D. Una muy sencilla es la **Geometría constructiva**. Los **objetos primitivos**, como cubos, esferas, cilindros, etc se **combinan** entre sí aplicando las **operaciones booleanas**: uniones, diferencias e intersecciones. Primero se colocan los objetos primitivos (traslaciones, rotaciones) y luego se aplican estas operaciones

### Traslaciones

* Abrimos el fichero con los objetos de referencia: [bottle-can-euro.fcstd](https://github.com/Obijuan/mycourses/raw/master/2017-04-21-UHU-Huelva-FreeCAD/01-intro/bottle-can-euro.fcstd)

* Seleccionamos el **Escenario de trabajo Parts**

* **Ejemplo 1**: Mover la moneda de Euro
* **Ejercicio 1**: Colocar los objetos de referencia como se muestra en esta imagen:

![](https://github.com/Obijuan/mycourses/raw/master/2017-04-21-UHU-Huelva-FreeCAD/wiki/gc-tras-01.png)

#### Nota Avanzada

En realidad, para colocar los objetos se usan las herramientas disponibles en el **escenario Draft**, que nos permiten colocar objetos exactamente donde queremos: en el extremo de una línea, en su punto medio, en el centro de una circunferencia, etc.

Sin embargo, para aprender a modelar con la técnica de geometría descriptiva empezaremos haciendo **traslaciones simples**

### Objeto primitivo "Hola mundo": un cubo

* Activar el sistema de referencia origen (cruz de los ejes)
* Colocar un cubo

Vemos que el cubo que sale por defecto es **muy pequeño**. Lo sabemos porque tenemos los otros objetos de referencia para comparar

![](https://github.com/Obijuan/mycourses/raw/master/2017-04-21-UHU-Huelva-FreeCAD/wiki/gc-02-cubo.png)

* Ver las propiedades del Cubo
* Cambiar sus dimensiones
* Ejemplo: Dejar las dimensiones 10x10x3mm

### Objeto primitivo: cilindro

* Colocamos un cilindro
* Lo seleccionamos y lo visualizamos para que ocupe toda la pantalla (u ocultamos los objetos de referencia)
* Vemos sus propiedades
* Cambiamos el radio a 1.6mm
* Ejemplo: Lo situamos en el centro de la caja, en la posicion x=5, y=5, z=0

![](https://github.com/Obijuan/mycourses/raw/master/2017-04-21-UHU-Huelva-FreeCAD/wiki/gc-03-cilindro.png)

### Operanción de Diferencia

Realizaremos un **taladro** en la caja. Usaremos el cilindro como **broca de la taladradora** y la **operación de diferencia** para restárselo a la caja

* **Desplazamos** el cilindro en el **eje z** para que **atraviese** la caja por completo

![](https://github.com/Obijuan/mycourses/raw/master/2017-04-21-UHU-Huelva-FreeCAD/wiki/gc-04-taladro-1.png)

* Relizamos la diferencia

![](https://github.com/Obijuan/mycourses/raw/master/2017-04-21-UHU-Huelva-FreeCAD/wiki/gc-05-taladro-2.png)

Al hacer la operación de diferencia, **aparece un nuevo objeto** resultado de la restar al primer objeto el segundo. En total tendremos 3 objetos. Los objetos originales están ocultos

Esto nos permite poder **modificar la pieza sin tener que volver a hacer la operación**. Si modificamos el radio del cilindro, automáticamente se **recalculará** la pieza. Lo mismo con las dimensiones de la caja

Al ir creando el **árbol de operaciones**, es imporante **nombrar** los diferentes objetos (documentar) para poder encontrarlos más fácilmente cuando el diseño crezca

Para **eliminar el corte**, simplemente borramos el nuevo objeto creado. Los objetos originales no se borrarán

### Operación de Unión

Usaremos la operacion de unión para fusionar dos cubos por sus esquinas

Cada vez que se hace una operación, queremos que automáticamente **se refine el nuevo objeto creado**, para **eliminar las aristas sobrantes**. Esto hay que configurarlos en **Preferencias/Diseño** de Piezas en la pestaña de **General** hay que activar **las tres primeras opciones que aparecen**

![](https://github.com/Obijuan/mycourses/raw/master/2017-04-21-UHU-Huelva-FreeCAD/wiki/gc-06-union-cubos.png)

La operación de unión se puede usar también con **objetos que no se tocan**. Esto nos resultará muy útil para agrupar objetos, y poder restarlos todos de una vez

### Ejercicio: Pieza de mecano

Diseñar una pieza de mecano con 5 taladros. Usar **copy&paste** para duplicar los cilindros de los taladros

![](https://github.com/Obijuan/mycourses/raw/master/2017-04-21-UHU-Huelva-FreeCAD/wiki/gc-07-pieza-mecano.png)






* Monolito: 10:40:90
  * Escenario: Parts. Geometría constructiva
  * Ajuste preferencias: Visualizacion/Vista 3D/Navegacion 3D
  * Cambio de color
  * Material: Oro
  * Vista perspectiva
  * Sobreado
  * Meter decimales

* Geometría constructiva: Uniones
  * Ejemplo 3:unión de 2 cubos
  * Comprobar las propiedades: Editar/Preferencias/Diseño Piezas
  * Cambiar tamaño cubo dentro de la fusion
  * Ejemplo 4: piezas tetris

* Geometría constructiva: Diferencias: Taladros
  * Ejemplo 5: Taladro cilíndrico
  * Ejercicio: Modificar taladro a 3mm

# Geometría constructiva


