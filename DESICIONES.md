**23ABR19**
* Debido a la solicitud de leer las primeras 8 mallas con el campo de signo empaquetado, hubo que modificar manualmente los cpy de todas las tablas y cambiar los campos numericos con signo. La definicion correspondiente en el cpy es PIC 9(n)Vn. Por el cambio del signo hubo que cambiarlas a caracter.. PIC X(n). 

**29MAR19**
* Para la malla 09-LIQUIDACION DE PUNTOS-SFC-B7540412, el tipo de dato del campo TIPODATO se cambia de alfanumerico a numerico en el archivo cpy unicamente.
  Al grabar en la tabla se vuelve a regresar a alfanumerico y se antepone el caracter '0' en el stage

**13FEB19**
* Si una malla queda como iniciada debido a algún error y luego se vuelve a reprocesar, solamente es necesario cambiar el valor a 1 en parámetros, colocar el archivo corregido o el mismo archivo dependiente sea el caso y volver a ejecutarlo??
   En caso de quedar iniciado (es decir no finalizo, por cualquier razón, no necesariamente error) se debe cambiar el 
   estado = "CARGADO" y setear la bandera de re proceso = 1, es de mencionar que no es necesario cambiar el parámetro 
   global en la tabla de parámetros.

* El mismo caso que el ítem anterior, pero la malla no se corrige el mismo día, llega el siguiente día y se vuelve a ejecutar la carga con el JOB_FILESNAME_SAT, se llena tabla mallas_ejecucion nuevamente. Dentro de la tabla mallas_ejecucion existirá el anterior con estado iniciado(que fue el que dio error) y hay un nuevo estado con el nuevo archivo del día actual con estado “Cargado”,  que fichero tomara para la ejecución de ese dia??
   En caso de que no se atienda la malla iniciada, y se vuelva a cargar un nuevo set de archivos, en efecto el etl del día 
   2, ejecutara únicamente los cargados.
   En el caso de existir mas de 1 archivo a procesar del día 1, digamos un re proceso y un archivo correcto del día 2, se 
   procesara primero el máximo de los identificadores de ejecución, por lo que podría ser necesario ejecutar el job N 
   veces según archivos existen.

**06FEB19**
* Todas las tablas relacionadas a SAT/Tarjetas deberán de crearse como **STG_SAT** y **SAT**

**04FEB19**
* A las nuevas tablas de alcance adicinal (13) se agrega el MIS_DATE y este se tomará del nombre del archivo
* Todas las mallas que no tengan encabezado deberan tomar el MIS_DATE del nombre del archivo. Se realiza el cambio inicial para Autorizaciones, Titulares y Contabilidad. 

**31ENE19**
* Se agrega control de version de objetos creados en la BD en tabla CNF.VERSION_OBJETOS
**29ENE19**
* Se decide que las fechas (mis_date) para ODS serán tomadas de los nombres de los archivos

**15ENE19**
* Las tablas stage serán creadas bajo el esquema **STG_SAT**

