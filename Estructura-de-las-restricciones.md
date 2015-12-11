### Diccionario de la estructura de las restricciones

**Este es el diccionario de la estructura que tendrán las restricciones de integridad en las tablas de la base de datos**

**Para las restricciones de la propia tabla**

* `[NOMBRE DE TABLA]\_[NOMBRE DE COLUMNA]\_[TIPO DE RESTRICCIÓN]

***


**Para las restricciones de la propia tabla compuestas.**

* [NOMBRE DE TABLA]\_[NOMBRE DE COLUMNA]·n\*\_[TIPO DE RESTRICCIÓN]

**Sea n el número de columnas a la que se referencia. Es decir, si se quiere referenciar a id de pedido y fecha en la tabla pedido: PEDIDO_ID_FECHA_PK (No)*


***


__****Para las restricciones de la tabla que referencian a otras****__

* [NOMBRE DE TABLA]\_[NOMBRE DE COLUMNA]\_[NOMBRE DE TABLA A LA QUE REFERENCIA]\_[NOMBRE DE COLUMNA A LA QUE REFERENCIA]\_[TIPO DE RESTRICCION]


***


**Para las restricciones de tipo CHECK se hacen de una manera distinta.**

* [NOMBRE DE TABLA]\_[NOMBRE DE COLUMNA]\_CK\_[TIPO DE CHECK]\*

**Por tipo de check nos referimos por ejemplo CANTIDAD\_MAYOR\_QUE\_CERO (pero acortado)*