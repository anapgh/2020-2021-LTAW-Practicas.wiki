![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P2/wiki/portada.JPG)

## Índice de contenidos
* [Documentación técnica](#Documentación-técnica)
* [Manual de usuario](#Manual-del-usuario)

## Documentación técnica
### ¡Bienvenido!
Si estás aquí... es que has decidido dar un pasito más en las páginas web, ¡esta vez de forma dinámica!

Lo primero que te vas a encontrar es una carpeta llena de archivos:
![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P2/wiki/archivos.JPG)

Omitimos Ejemplos, L5, S5, S6 y S7(son de ejercicios de aprendizaje) y wiki (que trae imágenes para crear el manual). Por lo que nos quedamos con lo demás:
* Carpeta Imágenes: con las imágenes a utilizar en el proyecto.
* Diferentes archivos:
  * Varios archivos **HTML**. El principal *main.html*, uno por cada producto y los demás de login, carrito, etc.
  * Icono **Favicon**.
  * 2 archivos **CSS**. Para el estilo en general y otro especializado para los productos.
  * 2 archivos **Js**. Para el servidor, *form-server2.js* y otro para el cliente, *cliente.js*.

Nuestro proyecto consiste en una tienda de productos artesanos de lanas, la cual tiene una parte Front end (lo que ve el cliente) y una parte Back end (el servidor).

### Front end
El diseño de software del front end es la parte del software que interactúa con los usuarios.

En nuestro caso, esta compuesta por varios documentos de HTML, hojas de estilo CSS y un archivo JavaScript. Concretamente:
* La página principal, llamada *main.html* y tiene su propia hoja de estilo llamada *main.css*. En esta página podemos encontrar:
  1. En la cabecera *Head*:
     * El formato de texto, en este caso *UTF-8*.
     * La compatibilidad con diferentes dispositivos.
     * El título de la página.
     * El link con su hoja de estilo CSS.
     * Y su icono de favicon (propio) creado en la siguiente página: [favicon](https://www.favicon.cc/)
     * Fichero JavaScript correspondiente al cliente, *cliente.js*.
  2. En el cuerpo *Body* tenemos:
     * Imagen del logo
     * Barra con los siguientes botones:
       * Botón **login** para loguearte, que hace referencia a los archivos *form-user-login.html* siendo un formulario (_**recurso /login**_), y *form-user-res.html* y *form-user-res-error.html* siendo las respuestas (_**recurso /procesar**_).
       * Botón **Finalizar compra** donde te muestra tu cesta y un formulario, hace referencia a los archivos *form-comprar.html* siendo el formulario (_**recurso /comprar**_), y *form-comprar-res.html* siendo la respuesta (**_recurso /finalizar_**). Este boton solo aparece si estas logueado.
       * **Caja de búsquedas de productos**, el cual hace referencia al _**recurso /buscar**_.
       * **5 productos** (bufandas, gorros, monederos, jerséis y bolsos), y que cada imagen nos vincula a un documento HTML personalizado (*product1.html*, *product2.html*, *product3.html*, *product4.html* y *product5.html*) con un archivo css en común, *product1.css*. Además, estos documentos comparten la misma estética, el mismo logo y la misma barra **añadir carrito**, haciendo referencia al _** recurso producto/carrito**_  y al html *carrito.html* y **acceso a pagina principal** haciendo referencia al _**recurso /**_ y al html *main.html*.

     ![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P2/wiki/html.JPG)

### Back end 


## Manual del usuario
### ¡Bienvenido a *Modas Ángela*! 

Esta tienda esta fundada por una abuela con mucho amor a sus nietos, ¡espero que os guste!

A continuación, puedes seguir los siguientes pasos:
1. Abre un terminal, como puede ser el intregrado de *VSCode* y escribe lo siguiente:
    * **_node form-user2.js_**
2. Tras esto, se te iniciará el servidor de nuestra tienda.
3. Después, abre un navegador como puede ser *Firefox*, e introduce la dirección IP de *localhost* (127.0.0.1) y el puerto donde escucha el servidor (9000), de la siguiente manera como URL:
    * _**127.0.0.1:9000**_
4. ¡Ya podrás visualizar la tienda!
 ![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P2/wiki/Paginaweb.JPG)
5. Puedes elegir comprar entre nuestros 5 tipos de productos:
    * Bufandas
    * Gorros
    * Monederos
    * Jerséis
    * Bolsos
6. Puedes comprobar que te sale una opción de _login_, en el cual te logueas con tu nombre de usuario y contraseña. 

![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P2/wiki/login.JPG)

Este nombre de usuario, debe estar guardado en la base de datos de json, sino te saldrá un error de usuario desconocido.

![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P2/wiki/login-error.JPG)

7. Tras loguearte, aparecerá tu nombre de usuario en la página. Y además, se habrá añadido a la _cookie_ *user* el nombre de usuario.
![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P2/wiki/cookie-user.JPG)

8. Además, aparecerá la opción de _finalizar compra_ (solo aparece si estas logueado).
![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P2/wiki/opcion-finalizar.JPG)

Al darle *click* te mostrará un listado con los productos metidos en la cesta y un formulario para rellenar, con dirección y numero de tarjeta. 
![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P2/wiki/finalizar.JPG)

Después, recibirás un mensaje de confirmación. 
![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P2/wiki/finalizar-ok.JPG)

Y tu pedido se habrá guardado en la base de datos de json.
![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P2/wiki/json.JPG)

9. Por otro lado, en la página de inicio también puedes encontrar una _barra de búsqueda_, la cual al introducir un producto te mostrará que productos coinciden con el introducido. Además, en esta barra de búsqueda te aparecerá un menú desplegable con los productos que has buscado anteriormente. Cualquier producto que elijas, deberás dar al botón *Buscar*.

   ![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P2/wiki/busqueda.JPG)

10. Centrándonos en los productos, si le hacemos *click* a cada uno, veremos los diferentes tipos con sus respectivos precios y descripciones, leídos del json.
![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P2/wiki/producto.JPG)

Además, en estas páginas, podremos volver al inicio dándole al botón *Acceso a pagina principal* o, podremos añadir productos con el botón *Añadir al carrito*. 
Con este botón último, podremos visualizar los productos que vayamos añadiendo,

![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P2/wiki/carrito.JPG)

los cuales también se añadirán a la _cookie__ *carrito* con los productos añadido y las cantidades, con el formato *carrito=producto:cantidad*.
![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P2/wiki/cookie-carrito.JPG)

11. Para finalizar, si metes un recurso que no existe, te aparecerá la página de _**404 NOT FOUND**_.
![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P2/wiki/404.JPG)

12. Ah, se nos olvidaba! Todos los productos son 100% hechos a mano, ¡esperamos tu pedido!

   **ESPERO VEROS MUY PRONTO :)** 
