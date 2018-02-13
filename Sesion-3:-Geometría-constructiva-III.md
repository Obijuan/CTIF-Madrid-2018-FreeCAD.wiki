# Empezamos

Calentando motores...

## Qué se ha cocido en FreeCAD desde la última sesión
* [Repo de FreeCAD en Github](https://github.com/FreeCAD/FreeCAD)

## Nefertiti

* [La "otra" nefertiti](http://nefertitihack.alloversky.com/)
* [Busto de Nefertiti](https://es.wikipedia.org/wiki/Busto_de_Nefertiti). (wikipedia) En el Museo de Berlín
* [La historia del escaneo 3D del busto de Nefertiti](https://es.gizmodo.com/la-increible-historia-de-los-artistas-que-robaron-el-1763523097)
* [Nefertiti Low Poly](https://www.thingiverse.com/thing:1377571) (thingiverse)

# Cajón de sastre

En la sesión 2 me prengutásteis por mucho temas. No tenemos tiempo para abordarlos todos en profundidad, pero aquí os daré algunas guías para que podáis investigar vosotros

## Importando y manipulando ficheros STL

* Abrir la nefertiti "Low-poly"
* Está en STL. No se puede manipular tal cual. FreeCAD no permite manipular nubes de puntos
* Desde Parts: Seleccionar STL: Pieza/Crear forma de malla
* Pieza/Refinar la forma
* Pieza/convertir a Sólido
* Añadir una peana (200x200x10)
* Hacer un taladro con cilindro en eje x (r=10, h=300)
* Exportar a fichero STL
* Abrir con blender (File/import/stl)
* Manipular con blender

## Formato step

* Formato muy común para intercambio de modelos 3D entre diferentes aplicaciones de modelado 3D industrial
* [Página de Digi-key](https://www.digikey.com/en/resources/3d-models)
* Seleccionar por ejemplo 3M/USB,DVI,HDMI/Part number/mfg-cadmodels
* Bajar fichero en formato step: [3E206-0100KV_step.zip](http://multimedia.3m.com/mws/media/575764O/3e206-0100kv-3d-step-rev-01.zip&fn=3E206-0100KV_step.zip)
* Abrilo en Freecad con Archivo/abrir
* Jugar con él

## Colocando objetos: Introducción al módulo DRAFT

* Desde Part colocamos un Cubo. Cambiamos dimensiones a 50x50x20 por ejemplo
* Nos vamos al escenario Draft
* Nos aparecerá una rejilla (se abre automáticamente)
* Colocar rejilla en xy
* Seleccionar las restricciones: Candado.  Dejar activas: extremos y rejilla
* Tirar líneas en la rejilla
* Tirar líneas a extremos de otras líneas y a los extremos de las líneas del cubo
* Copiar cubo
* Mover cubo a diferentes posiciones
* Restricción de pertenencia a plano
* **Ejercicio**: Hacer nuestras iniciales, con cubos
* Importante: guardar el fichero antes de empezar: Estamos trabajanco con una versión "inestable" de Freecad
* **Ejercicio**: Hacer la torre del juego Qbert, de 3 niveles
* Colocar un cilincro en la parte superior de la torre: Ejemplo de restricción de centro

### Recapitulando: Formas de mover un objeto

* Haciendo doble click en nombre objeto: movemos con las flechas 3D
* En las propiedades del objeto
* Usando el módulo draft (precisión)

### Importando ficheros SVG
* Instalar Inkscape (si no está ya)
* Abrir inkscape
* Hacer un dibujo simple con líneas
* Establecer las dimensiones
* Ajustar tamaño de pagina (File/Document properties (shift+ctrl+D)) (Resize page to drawing or selection)
* Grabar a svg
* Ver SVG en navegador
* SVG vs png (Vectorial vs pixelado)
* Abrir en FreeCAD (SVG as geometry)
* Extruir objeto. ¡Listo!

* Ejemplo 2: Curvas en Inkscape. ¡Practicar!
* Primera forma: puntos y luego suavizar
* Segunda forma: Modo pro
* **Ejercicio 1**: Pétalo flor
* **Ejercicio 2**: Gato/conejo
* **Ejercicio 3**: Corazón san Valentín

* Ejemplo: Vectorización de una imagen. Like!
* **Ejercicio**: Buscar y vectorizar imágenes (mejor en B/N)

## Metiendo Texto!

* Aprender a poner texto
* **Ejercicio**: Corazón de San Valentín personalizado con nombre
* **Ejercicio**: Llavero con nombre

## Calcando

Una técnica muy usada para los que no sabemos dibujar, es calcar, igual que cuando estábamos en el colegio.
Como ejemplo vamos a hacernos una foto de perfil y calcaremos nuestro contorno con Inkscape. Luego lo importamos en Freecad y creamos una moneda con nuestro perfil en relieve :-)

## Ejercicios libres para practicar

* ¿Qué quieres diseñar? (usando lo que hemos visto?)


