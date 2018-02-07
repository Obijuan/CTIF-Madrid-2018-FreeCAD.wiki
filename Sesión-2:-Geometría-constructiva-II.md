# ¿Qué hay de nuevo en FreeCAD 0.17?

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
* **Ejercicio**: Ficha de casino: Cilincro con Radio:20, Altura: 3. ¡Pieza de referencia!
* **Ejercicio**: Exportar la ficha de casino a formato STL, para imprimir en 3D

# Laminando con Repetier

# Imprimiendo en 3D

* **Ejercicio: Imprimir ficha de casino**

Mientras se imprime la ficha o fichas, en paralelo se propone este ejercicio:

* **Ejercicio**: Diseñar un soporte de móvil usando Cubos, traslaciones y Uniones

# Copia de Objetos

* **Ejercicio**: Pieza de Lego, con copias simples de cilindros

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

### Ejercicio: Pieza de mecano

Diseñar una pieza de mecano con 5 taladros. Usar **copy&paste** para duplicar los cilindros de los taladros

![](https://github.com/Obijuan/mycourses/raw/master/2017-04-21-UHU-Huelva-FreeCAD/wiki/gc-07-pieza-mecano.png)

### Ejercicio: Porta-Pendrives

### Ejercicio Porta-pendrive redondeado

### Ejercicio soporte móviles usando diferencias

# Repeticiones





