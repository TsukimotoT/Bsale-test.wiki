Bsale test tienda online

BACKEND: Para el backend utilizamos node y express. Mediante express con la función express.Router() podemos acceder al contenido de la base de 
         datos y mediante el app.use obtenemos las rutas api/product y api/category con los json de los datos.

FRONTEND: En el index.html ​empleamos boostrap para generar la barra de navegación y luego las tarjetas que obtendrán los atributos de los productos 
          de la base de datos.


En el app.js generamos las tres funciones necesarias para desplegar nuestra aplicación.

La primera loadCharacters en la cual mediante un asycn y await podemos los datos en formato json

La segunda displayItems obtenemos los datos los cual filtramos por categoría para que estén en orden, luego con el map podemos recorrer este objeto e insertar lo obtenido en las tarjetas creadas en el HTML.

Por último generamos el buscador en el cual con el 'keyup' cada vez que escriban una letra podemos filtrar los productos por el valor que se encuentra en product.name, el cual es el nombre del producto.
    