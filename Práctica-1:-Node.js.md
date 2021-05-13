![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P1/wiki/portada.JPG)

## Índice de contenidos
* [Documentación técnica](#Documentación-técnica)
* [Manual de usuario](#Manual-del-usuario)
* [Mejoras](#Mejoras)

## Documentación técnica
### ¡Bienvenido!
Si estás aquí... es porque eres un ingeniero con muchas ganas de aprender!

Lo primero que te vas a encontrar es esta carpeta llena de archivos:

![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P1/wiki/archivos.JPG)

Omitimos S2, S3 y S4 (son de ejercicios de aprendizaje) y wiki (que trae imágenes para crear el manual). Por lo que nos quedamos con lo demás:
 * Carpeta Imágenes: con las imágenes a utilizar en el proyecto.
 * Diferentes archivos:
   * Varios archivos HTML
   * Varios archivos CSS
   * 1 único archivo Js 

Nuestro proyecto consiste en una tienda de repostería, el cual tiene una parte *Front end* (lo que ve el cliente) y una parte *Back end* (el servidor). 

### Front end
En diseño de software el *front end* es la parte del software que interactúa con los usuarios.

En nuestro caso, esta compuesta por varios documentos de HTML y hojas de estilo CSS. Concretamente:
* La página principal, llamada *tienda.html* y tiene su propia hoja de estilo llamada *style.css*.
* En *tienda.html*, podemos ver que:
  1. En la cabecera *Head*:
     * El formato de texto, en este caso *UTF-8*.
     * El título de la página.
     * La compatibilidad con diferentes dispositivos.
     * El link con su hoja de estilo CSS.
     * Y su icono de favicon (propio) creado en la siguiente página: [favicon](https://www.favicon.cc/)

  2. En el cuerpo *Body* tenemos:
     * Imagen del logo
     * Barra para ir al inicio, contacto, acerca de, y el carrito de la compra, los cuales nos vinculan a sus documentos html personalizados. *tienda.html*, *contacto.html*, *acercade.html* y *error.html*, teniendo cada uno su css propio.
     * 4 productos (tartas, galletas, donuts y magdalenas), y que cada imagen nos vincula a un documento HTML personalizado con su respectivo CSS. *tartas.html*, *galletas.html*, *donuts.html* y *magdalenas.html*. Además, estos documentos comparten la misma estética, el mismo logo y la misma barra a inicio, contacto, acerca de y carrito.


### Back end 
En diseño de software el *back end* es la parte que procesa la entrada desde el *front end*.

En nuestro caso, esta compuesta por un único archivo de JavaScript llamado *tienda.js* , que lo ejecutaremos con *node.js*.

En este archivo nos encontraremos lo siguiente:
1. Importación de los **módulos** a utilizar, *http*, *fs* y *url*.
2. El **puerto** donde escucha el servidor, en este caso, el puerto **9000**.
3. **Creación del servidor** utilizando el módulo *http*, con el método **createServer** con una **función de retrollamada**, siendo *req* la **solicitud** y *res* la **respuesta**:
   * _**const server = http.createServer(function(req, res){}**_
4. Dentro de la función de retrollamada, extraemos el **recurso solicitado** de la petición *(req)* con el **método url**, **parseándolo** y **creando un objeto de url**.
5. Creamos una variable *filename*, que será nuestro **fichero a devolver**, y comprobamos si la ruta del recurso solicitado es el **elemento raíz**, si lo es, le asignamos al fichero la **página principal** *tienda.html*, sino, le añadimos **la ruta**.
6. Del fichero a devolver, extraemos su **extensión**, par comprobar que tipo de dato es, y asignarle un **tipo de mime**.
7. Tras esto, haciendo uso del **modulo fs** y de su **método** *readFyle* con una función de retrollamada, hacemos **control** de si la página es encontrada, **mensaje de 200 OK**, o si no lo es, **mensaje de 404 NOT FOUND** en la **cabecera**, usando *res.writeHead()*.
8. Además, nos va a ir devolviendo el tipo de recurso solicitado en función de su **mime**, en el campo **Content-Type** de la cabecera, y escribiendo los datos con *res.write()* y terminando con *res.end()*
9. **Activar el servidor** creado, para que escuche en el **puerto** definido
   * _**server.listen(PUERTO);**_
10. Además, te irás encontrando **comentarios en la consola**, para guiarte un poco el camino.
11. **¡SUERTE!**

## Manual del usuario
### ¡Bienvenidos a la repostería de Ana Pi!
Lo primero de todo, desayuna bien bien antes de entrar aquí sino... ¡se te va a caer la baba!
A continuación, puedes seguir los siguientes pasos:
1. Abre un terminal, como puede ser el intregrado de *VSCode* y escribe lo siguiente:
    * **_node tienda.js_**
2. Tras esto, se te iniciará el servidor de nuestra tienda.
3. Después, abre un navegador como puede ser *Firefox*, e introduce la dirección IP de *localhost* (127.0.0.1) y el puerto donde escucha el servidor (9000), de la siguiente manera como URL:
    * _**127.0.0.1:9000**_
4. ¡Ya podrás visualizar la tienda!


    ![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P1/wiki/Paginaweb.JPG)
5. Puedes elegir comprar entre nuestros 4 tipos de productos:
    * Tartas
    * Galletas
    * Donuts
    * Magdalenas
6. En cada producto, si le hacemos *click* veremos los diferentes tipos con sus respectivos precios, y podemos volver a la página principal con el botón **inicio**.
7. Además, podrás hacer tambien *click* a los botones de **contacto** y **acerca de** para saber más sobre nosotros!
8. Y para terminar, podrás hacer *click* al carrito para comprar, pero... _**404 NOT FOUND**_. **¡SEGUIREMOS TRABAJANDO!**

   **ESPERO VEROS MUY PRONTO :)** 

## Mejoras
* Se ha añadido estilo con css a cada página.


## Autor
>[Ana Poveda Garcia Herrero](https://github.com/anapgh) 

## Licencia
![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P0/wiki/licencia.PNG)
