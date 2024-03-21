## Mapeo de relaciones 1:1

### Relación total solo de un lado

* Se puede poner la llave Foránea de lado que tiene la relación total, ya que eso indica que ese parámetro no aceptará nulos
 (FK permite nulos si la relación no es total)

* Referencia cruzada
### Relación total en ambos lados
 * Mezclar ambas tablas **No recomendado** 

## Mapeo de 1:N

* El lado que es 1 es el Primary Key

* El lado N llevará el FK

## Relaciones N:M

* Estas relaciones requiren la creación de una nueva relación intermedia, la llave primaria de la nueva relación se compone de la llave primaria de ambas relaciones asociadas.

## Atributos multivaluados

* Crear una nueva relación para cada atributo