# Big Data Aplicado
## UD2 - Procesado y Presentación de Datos Almacenados
### Práctica 1 MongoDB

>   Recuerda que para hacer la prácticas puedes optar por cualquiera de la las 3 opciones.
>   - Instalarla en tu máquina local.
>   - Usar [Atlas MongoDB](https://www.mongodb.com/docs/atlas/getting-started/).
>   - Crear un contenedor docker.

1. Crear una base de datos MongoDB llamada “db_pract1”, así como una colección con nombre "Hosteleria" en la que importes el contenido del archivo dataset_restaurantes.json
  Creo la base de datos en Compass e importo los datos ahi mismo
2. Sobre la base de datos creada anteriormente, realizar las siguientes consultas:
   * a. Obtén el número total de documentos que se han importado a la colección Restaurantes

```
db.Hosteleria.countDocuments({})
```

   * b. Mostrar los datos de todos los restaurantes de cocina española (valor “Spanish”). ¿Cuántos restaurantes de este tipo de cocina hay en la colección? ¿Cuántos restaurantes sobre el total suponen los restaurantes de cocina española?

```
db.Hosteleria.find({ cuisine: "Spanish" })
```
```
db.Hosteleria.countDocuments({ cuisine: "Spanish" })
```
(1707 / 25359) * 100

   * c. Mostrar los nombres de todos los restaurantes de cocina portuguesa (valor “Portuguese”) que se encuentren en el barrio de “Queens”.
   * d. Mostrar el nombre y la dirección de los restaurantes que tengan una valoración mayor de 90 puntos.
   * e. ¿Cuántos restaurantes de cocina española tienen una puntuación menor a 50 puntos?
   * f. Mostrar el nombre y el tipo de cocina de los cinco restaurantes con mayor puntuación.
   * g. Mostrar el nombre y el tipo de cocina de los cinco restaurantes con menor puntuación
