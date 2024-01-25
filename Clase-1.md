En una base de datos, los datos estan estructurados, son fiables y homogeneos. La informacion esta estructurada de una manera especifica.

representa algunos aspectos del mundo real.

Esta destinada a un grupo de usuarios concretos.

Existe gestores de bases de datos dbms o sgbd (español). Interfaz que existe entre el sistema y el usuario.

un dbms tiene:
* trabajar con bases de datos a traves de un sgbd
* consultar datos por un lenguaje especifico
* almacenar grandes cantidades de datos por un largo periodo de tiempo
* se debe dar proteccion a la base de datos.

Ejemplos de estructuras para bases de datos

* Data warehouse: consolidar y administrar datos de variadas fuentes. ayuda a toma de desiciones.
* Cubos de OLAP: Su almacenamiento fisico es a partir de vectores multidimensonales.


Objetivos de un sgbd
* Evitar redundancia en la base de datos
* evitar anomalias en acceso concurrente
* restriccion de accesos
* datos integros y claros
* backups

Componentes de un sgbd
* Metadatos o diccionario de datos: esquema de la db - Estructura por la que esta formada la base de datos.
* Optimizador de consultas: plan de ejecucion de operaciones solicitaddas por usuarios. (opciones/interacción)
* Manejador de transacciones: Controla el acceso y la concurrencia de operaciones. (flujo)
Lenguajes de Definición de los datos

* Soporte DDL: (Data definition languaje) Permiten crear nuevos campos... Especifica el esquema de BD, diccionario... estructura de la base de datos. Crear las estructuras que almacccenaran datos, procedimientos y funciones.

* Soporte DML: Lenguaje de manipulación de datos. Recuperar información, aGREGAR INFORMACIÓN, ELIMINAR INGORMACIÓN, MODIFICAR INFORMACIÓN. Permite a los susuarios llevar a cabo las tareas de connsulta o manipulación de datos.

* DCL: Permisos de lectura, edicion, grant, revoke, etc ...

* TCL: Transaccionabilidad, commit, rollback.



![image](https://github.com/MauNav04/BasesdeDatos-fogueo/assets/50973343/281d18ef-60bb-41e1-b3eb-8577cc0b8873)

NOTA: No toca una base de datos si no tenemos un backup de la información.

rEDUNDANCIA(Almacenar los mismos datos varias veces)
REDUCCION DE LA CAPACIDAD DE ALMACENAMIENTO 
DIFICUTAD EN LA BUSQYEDA DE INFOMACION Y MANTEMIENITENDO

Consistencia:
Si se piede la integridad se pieerde al consistencia

UNa base de datos debe ser:
* Segura
* confidencial
* integral
* disponible

INTEGRIDAD: Validez y consistencia de los datos. Expressada mediante estricciones o reglas que no se pueden violar. Restriciones pueden aplicar tanto a DATOS como a RELACIONES. Evita corrupcion en los datos y su estructura.

Clasificaciones de Integridad:
- De entidad: Define una fila con entidad unica. Exige la integridad de las columnas de los identificadores o la clave principal de una tabla, mediante indices y restricciones UNIQUE o tipo PrimaryKey.
- De referencia: Aqui como su nombre lo dice entra en juego una segunda table que contendrá referencias externas (claves externas) que pertenecen a una FILA válida de la tabla a la que haga referencia.

- De dominio: Viene dada por la validez de las entradas para una columna determinada. Se puede restringir mediante tipos de datos, el formato mediante reglas y restricciones CHECK, o el intervalo de valores posibles mediante restricciones FOREIGN KEY, dato no-nulo, entre otros.
- Definida por el usuario

![image](https://github.com/MauNav04/BasesdeDatos-fogueo/assets/50973343/e68f7b99-3726-4a55-8a14-6fa26c18e536)

Ejemplo: Un primary key puede estar referenciado en variass tablas, de modo queal consutaar, obtenemos los datos de ese producto dentro de diferentes contextos.

Propiedades ACID
Es el conjunto de reglas que garantizan que transacciones entre bases se realicen de manera fiable.

TRANSACCIONES ACIDAS

![image](https://github.com/MauNav04/BasesdeDatos-fogueo/assets/50973343/5f2f3f8a-310e-4cb9-8f01-024d88aed606)

Resumen

![image](https://github.com/MauNav04/BasesdeDatos-fogueo/assets/50973343/3a26e102-a41e-4c99-99e8-2f0e47f286ed)

Lenguajes de definicion de los datos:
![image](https://github.com/MauNav04/BasesdeDatos-fogueo/assets/50973343/3eca3aa4-919f-4ea1-a5b2-3501f17c24e3)


