![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P2/wiki/portada.JPG)

## Índice de contenidos
* [Documentación técnica](#Documentación-técnica)
* [Manual de usuario](#Manual-del-usuario)

## Documentación técnica
### ¡Bienvenido!

### Front end

### Back end 


## Manual del usuario
¡Bienvenido a *Modas Ángela*! 
Esta tienda esta fundada por una abuela con mucho amor a sus nietos, ¡espero que os guste!
A continuación, puedes seguir los siguientes pasos:
1. Abre un terminal, como puede ser el intregrado de *VSCode* y escribe lo siguiente:
    * **_node form-user2.js_**
2. Tras esto, se te iniciará el servidor de nuestra tienda.
3. Después, abre un navegador como puede ser *Firefox*, e introduce la dirección IP de *localhost* (127.0.0.1) y el puerto donde escucha el servidor (8080), de la siguiente manera como URL:
    * _**127.0.0.1:8080**_
4. ¡Ya podrás visualizar la tienda!
 ![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P2/wiki/Paginaweb.JPG)
5. Puedes elegir comprar entre nuestros 5 tipos de productos:
    * Bufandas
    * Gorros
    * Monederos
    * Jerséis
    * Bolsos
6. Puedes comprobar que te sale una opción de _login_, en e cual te logueas con tu nombre de usuario y contraseña. Este nombre de usuario, debe estar guardado en la base de datos de json, sino te saldrá un error de usuario desconocido.
7. Tras loguearte, aparecerá tu nombre de usuario en la página. Y además, se habrá añadido a la _cookie_ *user* el nombre de usuario.
8. Además, aparecerá la opción de _finalizar compra_ (solo aparece si estas logueado), y al darle *click* te mostrará un listado con los productos metidos en la cesta y un formulario para rellenar, con dirección y numero de tarjeta. Después, recibirás un mensaje de confirmación y tu pedido se habrá guardado en la base de datos de json.
9. Por otro lado, en la página de inicio también puedes encontrar una _barra de búsqueda_, la cual al introducir un producto te mostrará que productos coinciden con el introducido. Además, en esta barra de búsqueda te aparecerá un menú desplegable con los productos que has buscado anteriormente. Cualquier producto que elijas, deberás dar al botón *Buscar*.
10. Centrándonos en los productos, si le hacemos *click* a cada uno, veremos los diferentes tipos con sus respectivos precios y descripciones. Además, en estas páginas, podremos volver al inicio dándole al botón *Acceso a pagina principal* o, podremos añadir productos con el botón *Añadir al carrito*. 
Con este botón último, podremos visualizar los productos que vayamos añadiendo, los cuales también se añadirán a la _cookie__ *carrito* con los productos añadido y las cantidades, con el formato *carrito=producto:cantidad*.
11. Para finalizar, si metes un recurso que no existe, te aparecerá la página de _**404 NOT FOUND**_.
12. Ah, se nos olvidaba! Todos los productos son 100% hechos a mano, ¡esperamos tu pedido!

   **ESPERO VEROS MUY PRONTO :)** 
