
# Descripción del Proyecto

Usted ha sido contratado para crear un sistema gestor de base de datos, 
llamado MiNoSQL. Con la posibilidad de ejecutar cualquier sentencia SQL que 
permita hacer operaciones sobre los datos.

Los sistemas Gestores de Base de Datos (SGBD) o Data Base Management 
System (DBMS) son un conjunto de programas que administran y gestionan la 
información que contiene una base de datos. Utiliza un lenguaje de definición de 
datos, un lenguaje de manipulación y de consulta, el cual, puede trabajar a distintos 
niveles.

Por este motivo, se busca crear un sistema que permita generar consultas para 
realizar distintas operaciones dentro de la base de datos.


# Instrucciones de ejecución

Descomprimir el archivo .zip, dentro encontrará el código fuente
dentro de la carpeta "dist" se encuentra el ejecutable así como las librerías usadas (carpeta "lib").


# Manual de Usuario

Al iniciar el programa, encontrará una interfaz con los siguientes elementos: 9 botones, 4 espacios para 
escribir, 3 listas expandibles y por último, la tabla donde verá los datos que guarde, la funcionalidad y
el correcto uso de cada uno de estos elementos será explicado a continuación:
1. Agregar esquema: Este botón tiene la funcionalidad de agregar el esquema con el nombre indicado en el
   campo de texto encontrado a la izquierda del botón a la lista expandible encontrado a la izquierda de 
   este campo de texto, esto nos permitirá crear tablas con contenido en las mismas.

2. Borrar esquema: Este botón nos permitirá eliminar el esquema que está seleccionado actualmente en la 
   lista expandible donde fueron creados estos esquemas, al presionar el botón, el programa nos indicará 
   si en realidad queremos borrar el esquema seleccionado, esto para evitar clicks indeseados, al borrar 
   un esquema, se eliminarán también las tablas que éste contenga.

3. Agregar tabla: Este botón tiene la funcionalidad de agregar una tabla con el nombre indicado en el
   campo de texto encontrado a la izquierda del botón a la lista expandible encontrado a la izquierda de 
   este campo de texto, las tablas creadas serán guardadas en el esquema que esté seleccionado en ese momento.

4. Borrar tabla: Este botón nos permitirá eliminar la tabla que está seleccionado actualmente en la 
   lista expandible donde fueron creados estas tablas, al presionar el botón, el programa nos indicará 
   si en realidad queremos borrar la tabla seleccionado, esto para evitar clicks indeseados.

5. Agregar columna: Este botón nos permite la adición de una columna a la tabla seleccionada, al presionarlo
   nos muestra un pequeño cuadro en el que debemos escribir el nombre deseado para la columna en cuestión.

6. Agregar contenido: Este botón tiene la funcionalidad de agregar contenido a la tabla mediante cuadros pequeños
   en los que se debe insertar ese contenido, debido a un problema, la cantidad de contenido que se puede agregar
   está limitado a la cantidad total de columnas de esa tabla en cuestión.

7. Actualizar contenido: Al agregar contenido a la tabla, éste no se mostrará inmediatamente, debe presionar el botón
   de actualizar contenido para poder visualizar el mismo, este botón también servirá al querer volver al estado inicial
   de la tabla después de una búsqueda en la misma.

8. Botón buscar 1: Este botón nos servirá para poder hacer búsquedas en la tabla, para su correcto funcionamiento deberá
   seleccionar la columna en la que desea hacer la búsqueda y debe ingresar lo que desea buscar en el campo de texto encontrado
   a la izquierda de este botón, en caso de querer a volver mostrar todo el contenido y no solo el buscado, debe presionar el botón
   "Actualizar contenido".

9. Botón buscar 2: Este botón nos permite la búsqueda por comando, de momento, creamos un solo comando, el cual nos permite mostrar 
   todo el contenido de una sola columna en particular, para su correcto funcionamiento, inserte el nombre de la columna en la que
   desea buscar junto con la linea de código ".show", esto le mostrará todo el contenido de esa columna, en caso de querer volver a 
   visualizar toda la tabla nuevamente, debe seleccionar otra tabla en la lista expandible de las mismas y volver a la cual quiere visualizar 
   su contenido.