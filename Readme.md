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
db.Hosteleria.count()
```

   * b. Mostrar los datos de todos los restaurantes de cocina española (valor “Spanish”). ¿Cuántos restaurantes de este tipo de cocina hay en la colección? ¿Cuántos restaurantes sobre el total suponen los restaurantes de cocina española?

```
db.Hosteleria.find({ cuisine: "Spanish" })
```
```
db.Hosteleria,find({ cuisine: "Spanish" }).count()
```
let total = db.Hosteleria.count(); 
let spanish = db.Hosteleria.find({ cuisine: "Spanish"}).count(); 
let porcentaje = (spanish/total) * 100; 
print(`Restaurantes de cocina española: ${spanish} (${porcentaje.toFixed(2)}%) del total.`);

   * c. Mostrar los nombres de todos los restaurantes de cocina portuguesa (valor “Portuguese”) que se encuentren en el barrio de “Queens”.

```
db.Hosteleria.find({cuisine: "Portuguese", borough: "Queens"},{_id: 0, name: 1})

```

   * d. Mostrar el nombre y la dirección de los restaurantes que tengan una valoración mayor de 90 puntos.

```
db.Hosteleria.find({"grades.score": { $gt: 90 }},{_id: 0,name: 1,"address.street": 1,"address.building": 1,"address.zipcode": 1})
```

   * e. ¿Cuántos restaurantes de cocina española tienen una puntuación menor a 50 puntos?

```
db.Hosteleria.find({cuisine: "Spanish","grades.score": { $lt: 50 }})
```

   * f. Mostrar el nombre y el tipo de cocina de los cinco restaurantes con mayor puntuación.

```
db.Hosteleria.find({}, { name:1, cuisine:1, _id:0} ).sort({ "grades.score": -1 }).limit(5)
```

   * g. Mostrar el nombre y el tipo de cocina de los cinco restaurantes con menor puntuación

```
db.Hosteleria.find({}, { name:1, cuisine:1, _id:0} ).sort({ "grades.score": 1 }).limit(5)
```

