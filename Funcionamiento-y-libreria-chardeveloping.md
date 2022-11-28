# Libreria charDeveloping

La libreria **charDeveloping** se esta corrigiendo errores, la libreria se puede utilizar como libreria normal o con el programa **charDeveloping**, la libreria es para intentar minimizar y ayudar a crear estos juegos de caracteres o strings de manera sencilla y poder ayudar a apreder el lenguaje C. Actuacmente se desea poder implentar funciones con agregar audio y imagenes a formato ascii y crearlas.

# Funcionamiento

## Menus

**Archivos**: los archivos tene las opciones de: **Eliminar archivos**, **crear archivo**, **salir**.
Para eliminar un archivo se escribe la ruta del archivo o el archivo si esta en la misma carpeta que el programa, en el primer input y para crear es lo mismo se escribe la ruta o el archivo que se desea arbrir en el input 1. Pero primero se escribe el nombre o ruta del archivo y despues se da click en el menu archivos > eliminar o para crearlo de igual manera, archivos > crear archivos y en el input 2 su contenido(sino le funciona solo realize lo anterior y en la terminal le aparece lo necesario o pasos a seguir). La opcion salir es para salir del programa.

**Structs**: en este menu hay lo siguente: **crear archivo texture**, **crear archivo Cpng**, **crear archivo asset**, **crear archivo objects**, **crear archivo newObject**, **crear CPNG type file**, **crear Scene**

Antes cada uno de estos archivos son estructuras que **charDeveloping** crear para usted o simplemente le ayuda creando algunas structs y archivos.

**Crear archivo texture**: Esta opcion ayuda a crear un archivo donde se guardaran las funciones que optendran o las textures(tipo de asset tipo archivo o funcion)que se crean apartir de la **struct texture Texture;** para ayudar a ordenar y facilitar ese proceso existe esta opcion. ¿Como la uso? O ¿Como funciona? Su funcionamiento es sencillo en el primer input se escribe el nombre la la texture(Primero se ecribe el nombre de la texture y despues se presiona: structs > crear archivo texture) y el archivo que se crea por defecto es: "textures.h".

**Crear archivo cpng**: Esta opcion ayuda a crear un archivo donde se guardaran las funciones que optendran o se guardan como un tipo de "png" pero es cpng(tipo de asset tipo archivo o funcion)que se crean apartir de la **struct cpng cpng;** para ayudar a ordenar y facilitar ese proceso existe esta opcion. ¿Como la uso? O ¿Como funciona? Su funcionamiento es sencillo en el primer input se escribe el nombre del cpng (Primero se ecribe el nombre del cpng y despues se presiona: structs > crear archivo cpng) y el archivo que se crea por defecto es: "cpngs.h".

**Crear archivo asset**: Esta opcion ayuda a crear un archivo donde se guardaran las funciones que optendran o los assets (tipo de asset tipo archivo o funcion)que se crean apartir de la **struct asset Asset;** para ayudar a ordenar y facilitar ese proceso existe esta opcion. ¿Como la uso? O ¿Como funciona? Su funcionamiento es sencillo en el primer input se escribe el nombre del asset(Primero se ecribe el nombre del asset y despues se presiona: structs > crear archivo asset) y el archivo que se crea por defecto es: "assets.h".

**Crear archivo object**: al igual que los anteriores acá es lo mismo pero con la diferencia de que acá los objects son un tipo de objecto que nos ayudaria a crear a nuestro jugador, facilitar el movimiento y sus posiciones y unas otras cosas por ahí. La struct cpng ayuda a esto tambien.

**Crear archivo newObject**: Es lo mismo que: **object** pero con la diferencia que este esta pensado que se a para enemigos o segundo jugador: pero mas para otro tipo de objectos que no sea el jugador para ello se utiliza una struct object o un cpng.

**Crear archivo type cpng**: Esto es un asset o cpng o un contenido guardado en un archivo con la extension *.cpng, para crearlo es igual o similar a crear un archivo normal: primero se escribe el nombre del archivo en el primer input sin la extension *.cpng y despues en el segundo input su contenido aunque tambien se puede escribir el contenido del archivo en la cmd o terminal.

**Crear Scene**: Este crear un archivo con la extensión *.scene o *.sce. Una vez escrito el nombre de la Scene en el primer input y despues dar click en: struct > crear Scene y aparece un edito basico con algunos caracteres para ayudar o facilita crearlos.(Una vez terminado para salir escribe 33)

**Projects** Aqui se encontraran todas la opciones de creación de proyectos.
La que actualmente funciona es la de **Iniciar proyecto** la cual crea una carpeta con un archivo principal 
y para crear un proyecto solo se necesita: escribir el nombre del proyecto con una / el final como por ejemplo: nameProject/
Y listo.