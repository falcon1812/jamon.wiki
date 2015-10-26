### Espaniol

***
##### Creacion de Crud's, porque todos sabemos que esto lo piden mucho
Jamonjs utiliza sus propias etiquetas dentro del codigo html, para la creacion de formularios ya viene con su propio manejador de datos.

* Formulario de creacion

Crear una etiqueta de formulario y colocarle el atributo `creation='post_or_get'` a cada uno de los input's se le coloca `this='nombre_como_llega_al_servidor'`, boton de submit y listo jamon se encarga del resto, lo envia de manera predeterminada a metodo create pero lo puedes cambiar sin problema solo busca la funcion `thiscreate()`.

* Eliminar 

Para eliminar colocamos el elemento de `delete='id_a_eliminar'` el deberia hacer su enrutamiento y lo envia por metodo POST al servidor al metodo destroy por defecto, si lo quieres cambiar ve a la funcion `thisdelete()`

* Edicion

Jamon tiene tres funciones para la edicion pero si no usas ninguna herramienta de terceros solo vas a necesitar una, `thisupdate` en el caso de que quieras convertir los `<p>, <span>, <td>` o cualquier otro elemento usa la funcion `getupdate()`

### English

documentation