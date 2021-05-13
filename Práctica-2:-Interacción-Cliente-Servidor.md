![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P2/wiki/portada.JPG)

## Índice de contenidos
* [Documentación técnica](#Documentación-técnica)
* [Manual de usuario](#Manual-del-usuario)
* [Mejoras](#Mejoras)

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
En diseño de software el *front end* es la parte del software que interactúa con los usuarios.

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
       * **5 productos** (bufandas, gorros, monederos, jerséis y bolsos), y que cada imagen nos vincula a un documento HTML personalizado (*product1.html*, *product2.html*, *product3.html*, *product4.html* y *product5.html*) con un archivo css en común, *product1.css*. Además, estos documentos comparten la misma estética, el mismo logo y la misma barra **añadir carrito**, haciendo referencia al _**recurso producto/carrito**_  y al html *carrito.html* y **acceso a pagina principal** haciendo referencia al _**recurso /**_ y al html *main.html*.
     ```html
     <html lang="en">
        <head>
          <meta charset="UTF-8">
          <meta http-equiv="X-UA-Compatible" content="IE=edge">
          <meta name="viewport" content="width=device-width, initial-scale=1.0">
          <title>Pagina principal</title>
          <link rel="stylesheet" href="main.css">
          <link rel="icon" href="favicon.ico">
          <script src="cliente.js" defer></script>
        </head>
        <body>
            <h1><img src="imagenes/logo-tienda3.jpg" id='logo'></h1>
            <h3></h3>
            <div id='barra'>
                <a class= "elemen" href="/login">Login</a>
                <b></b>
                <input type="text" placeholder="Buscar..." id="caja" autocomplete="on">
                <a href="/buscar"><button class='button'>Buscar</button></a>
                <p id="display1"></p>
            </div>
            <h2>Productos</h2>
            <div id='productos'>
                <a href="/producto1"><img src="imagenes/bufanda-logo.JPG" class='logo'></a>
                <a href="/producto2"><img src="imagenes/gorro-logo.JPG" class='logo'></a>
                <a href="/producto3"><img src="imagenes/monedero-logo.JPG" class='logo'></a>
                <a href="/producto4"><img src="imagenes/jersey-logo.JPG" class='logo'></a>
                <a href="/producto5"><img src="imagenes/bolso-logo.JPG" class='logo'></a>
           </div>
         </body>
      </html>
     ```

### Back end 
En diseño de software el *back end* es la parte que procesa la entrada desde el *front end*.

En nuestro caso, esta compuesta por un único archivo de JavaScript llamado *form-user2.js* , que lo ejecutaremos con *node.js*.

En este archivo nos encontraremos lo siguiente:

1. Importación de los **módulos** a utilizar, *http*, *fs* y *url*.
   ```javascript
   //-- Importación de módulos
   const http = require('http');
   const fs = require('fs');
   ```
2. El **puerto** donde escucha el servidor, en este caso, el puerto **9000**.
   ```javascript
   const PUERTO = 9000;
   ```
3. Leer los ficheros que contienen las páginas web con el módulo *fs* y el método **readFileSync('fichero', 'utf-8)**:
    * **Formulario**: *form-user.html*, que contiene el formulario para loguearse.
    * **Main**: *main.html*, que contiene la página principal.
    * **Error**: *error_page.html*, que contiene la página de 404 NOT FOUND.
    * **Producto1-5**: páginas a cada producto.
    * **Carro**: *carrito.html*, contiene la página de añadir al carrito.
    * **Respuestaok**: *form-user-res.html*, que contiene la respuesta a un usuario conrrecto.
    * **Respuestaerror**: *form-user-res-error.html*, que contiene la respuesta a un usuario desconocido.
    * **Login**: *form-user-login.html*, que contiene la respuesta a que el usuario ya esta logueado.
    * **Comprar**: *form-comprar.html*, que contiene el formulario con dirección y tarjeta además de la cesta del pedido para finalizar la compra.
    * **Respuestacomp**: *form-comprar-res.html*, que contiene la respuesta al finalizar la compra.
4. Leer el fichero **json** con el método **readFileSync()** y **parseárlo**:

   ```javascript
   //-- Nombre del fichero JSON a leer
   const FICHERO_JSON = ("tienda.json");

   //-- Leer el fichero JSON
   //-- de esta forma lo hacemos sincrona
   const  tienda_json = fs.readFileSync(FICHERO_JSON);

   //-- Crear la estructura tienda a partir del contenido del fichero
   //-- nos devuelve la estructura del json
   const tienda = JSON.parse(tienda_json);
   ```

5. Creamos variables globales que nos van a ser de ayuda, como **busqueda** para que sea utilizado para el recurso */buscar*, **main_pag** para no perder el contenido de la pagina principal, **content** donde guardaremos el contenido a devolver.
6. Creamos un array de nombres registrados y productos registrados que se encuentran en nuestra base de datos para luego poder comparar.
      ```javascript
      //-- Defino arrays
      let nombre_reg = [];
      let password_reg = [];

      //-- Imprimir usuarios  registrados
      //-- Recorrer el json para buscar los clientes registrados
      let usuarios_reg = tienda[1]["usuarios"];
      for (i = 0; i < usuarios_reg.length; i++){
          nombre_reg.push(usuarios_reg[i]["usuario"]);
          password_reg.push(usuarios_reg[i]["password"]);
      };
      ```

7. Creamos array de los productos que contiene el json, extraemos su **nombre**, su **precio** y su **descripción** ya que luego se utilizará para mostrar esos valores en cada página correspondiente.
      ```javascript
      // Obtenemos los productos del json
      prod = tienda[0]["productos"]
      //-- Array de productos del json
      let productos_json = []
      //-- Array de descripciones
      let descripcion = [];
      //-- Array de precios
      let precio = [];
      for (i=0; i<prod.length; i++){
          key = Object.keys(prod[i])[0]
          producto = prod[i]
          list = producto[key]
          descripcion[key] = [];
          precio[key] = [];
          for (j=0; j<list.length; j++){
             nombre = list[j]["nombre"]
             descrip = list[j]["descripcion"]
             prec = list[j]["precio"]
             productos_json.push(nombre);
             descripcion[key].push(descrip);
             precio[key].push(prec)
         }
      }
      console.log(productos_json)
      ```           
8. Definimos los tipos de **mime** que vamos a utilizar:

      ```javascript
      //-- Definir los tipos de mime
      const mime_type = {
        "html" : "text/html",
        "css"  : "text/css",
        "js"   : "application/javascript",
        "jpg"  : "image/jpg",
        "JPG"  : "image/jpg",
        "jpeg" : "image/jpeg",
        "png"  : "image/png",
        "gif"  : "image/gif",
        "ico"  : "image/x-icon",
        "json" : "application/json",
        "ttf"  : "font/ttf"
      };
      ```

9. **Creación del servidor** utilizando el módulo *http*, con el método **createServer** con una **función de retrollamada**, siendo *req* la **solicitud** y *res* la **respuesta**:
    * _**const server = http.createServer(function(req, res){}**_

10. Dentro de la función de retrollamada, extraemos el **recurso solicitado** de la petición *(req)* con el **método url**, **parseándolo** y **creando un objeto de url**.
      ```javascript
      //-- Construir el objeto url con la url de la solicitud
      //-- De aqui leo los metodo de la URL
      const myURL = new URL(req.url, 'http://' + req.headers['host']);  
      console.log("");
      console.log("Método: " + req.method); //-- metodo
      console.log("Recurso: " + req.url); //-- recurso
      console.log("Ruta: " + myURL.pathname); //-- ruta sin parametros
      console.log("Parametros: " + myURL.searchParams); //-- parametos separados
      ```
11. Comprobamos si hay **cookies**, y si es así extraemos las que se llamen **user** o **carrito**.
    ```javascript
    //-- Comprobamos si hay cookies
    if (cookie) {
        console.log("Cookie: " + cookie);

        //-- Obtener un array con todos los pares nombre-valor
        let pares = cookie.split(";");

        //-- Recorrer todos los pares nombre-valor
        pares.forEach((element, index) => {

            //-- Obtener los nombres y valores por separado
            let [nombre, valor] = element.split('=');

            //-- Leer nombres
            //-- Solo si el nombre es 'user'
            if (nombre.trim() === 'user') {
               user = valor;
               //-- Si el nombre es 'carrito'
            }else if (nombre.trim() === 'carrito') {
               carrito = valor;
            }
        });
    }else{
        console.log("Petición sin cookie");
    } 
    ```

12. Leemos los **parámetros** correspondientes a los formularios de **login** y **finalizar compra**, que son *nombre*, *password*, *direccion* y *tarjeta*.
13. Hacemos una comprobación de si los parámetros *direccion* y *tarjeta* son distintos de **null**, si es así significará que se ha realizado una compra y se tiene que guardar el pedido en la base de datos (en nuestro caso un json distinto para no modificar el original).
    ```javascript
    //-- Comprobamos si la direccion y tarjeta es distinto de null
    if ((direccion != null) && (tarjeta != null)){
        //-- Añadirlos al pedido
        let pedido = {"usuario" : user,
                    "tarjeta" : tarjeta,
                    "direccion" : direccion,
                    "productos": list_productos}

        //-- Añadir el pedido a la tienda
        tienda[2]["pedidos"].push(pedido)
    
        //-- Convertir la variable a cadena JSON
        let mytienda = JSON.stringify(tienda, null, 4);

        //-- Guardarla en el fichero destino
        fs.writeFileSync(FICHERO_JSON_OUT, mytienda);
    };
    ```

14. Comprobamos los **recursos solicitados**, con *myURL.pathname*:
    * **recurso '/'**: Se solicita el recurso raíz, se comprobará si el usuario esta logueado o no para mostrar una página principal con el nombre de usuario y la opción de realizar la compra, o sin él usuario y sin poder realizar una compra. Todo el contenido, se guardará en nuestra variable global **content** al igual que se devolverá el **content_type** determinado, por defecto el mime *text/html*.
       ```javascript
       //-- Comprobamos las rutas solicitadas
       //-- Acceder al recurso raiz
       if(myURL.pathname == '/'){
           //-- Comprobar si hay cookie de ese usuario
               if(user){
                   //-- Introducir su nombre en la pagina principal
                   content = MAIN.replace('<h3></h3>', '<h3> Usuario: ' + user + '</h3>');
                   content = content.replace('<b></b>', '<a  class= "elemen" href="/comprar">Finalizar Comprar</a>');
                   main_pag = content;
               }else{
                   //-- Pagina principal con el login
                   content = MAIN; 
                   main_pag = content;
               }
       ```

    * **recurso '/login'**: Se comprueba si hay **cookie de user**, si es así se muestra una respuesta de que ya estas logueado, sino te muestra un **formulario para loguearte**.     
       ```javascript
        //-- Acceder al recurso login
        }else if (myURL.pathname == '/login'){
            //-- Comprobamos si hay cookie de ese usuario
            if(user){
                //-- No le mandamos el formulario
                //-- Le decimos que ya esta logeado
                console.log('Hay cookie guardada, ya estas logeado');
                content = LOGIN.replace("USUARIO", user );

            }else{
                console.log('No hay cookie, hay que logearse');
                //-- Le mandamos el formulario para que se registre
                content = FORMULARIO;
            }
            ext = "html";    
      ```             
    * **recurso '/procesar'**: Tras el recurso anterior, si le das a enviar al formulario se llamará a este recurso, que solo podrás ser aceptado como usuario si estas **registrado** en la base de datos con tu **nombre de usuario y contraseña**, sino error de **usuario desconocido**.
        ```javascript
        //-- Acceder al recurso procesar
        }else if (myURL.pathname == '/procesar'){
            //-- Comprobamos si el usuario esta registrado en JSON, si es asi OK
            if ((nombre_reg.includes(nombre)) && password_reg.includes(password))){

                console.log('User: ' + nombre);

                //-- Asignar la cookie del usuario registrado
                res.setHeader('Set-Cookie', "user=" + nombre );

                //-- Mostramos la pagina OK
                console.log('Usuario registrado');
                content = RESPUESTAOK;
                html_extra = nombre;
                content = content.replace("HTML_EXTRA", html_extra);

            }else{
                content = RESPUESTAERROR;
            }
        ```
    * **recurso '/comprar'**: Te mostrará un formulario para que finalices tu compra con **direccion** de envio y **tarjeta**, además de que te indicará los productos que tienes en tu cesta.                                               
        ```javascript
        }else if (myURL.pathname == '/comprar'){
           content = COMPRAR.replace('PRODUCTOS', productos_carrito)
        ```   

    * **recurso '/finalizar'**: Te mostrará un mensaje de confirmación del pedido.
       ```javascript
       }else if (myURL.pathname == '/finalizar'){
           content = RESPUESTACOMP;
        ```               

    * **recursos '/producto1', '/producto2', '/producto3', '/producto4'y  '/producto5'**: Te mostrará el contenido de la página de cada producto, añadiendole el **precio** y **descripción** de cada producto extrayéndolo de los arrays creados anteriormente del fichero *json*.
        ```javascript
        //-- Acceder al recurso producto 1
        }else if(myURL.pathname == '/producto1'){
            content = PRODUCTO1;
            //-- Obtengo las descripciones y precios de cada producto
            for (i=0; i<6; i++){
                content = content.replace('DESCRIPCION' + (i+1), descripcion["Bufanda"][i])
                content = content.replace('PRECIO' + (i+1), precio["Bufanda"][i])
            }

        //-- Acceder al recurso producto 2
        }else if(myURL.pathname == '/producto2'){
            content = PRODUCTO2;
            //-- Obtengo las descripciones y precios de cada producto
            for (i=0; i<4; i++){
                content = content.replace('DESCRIPCION' + (i+1), descripcion["Gorro"][i])
                content = content.replace('PRECIO' + (i+1), precio["Gorro"][i])
            }
        //-- Acceder al recurso producto 3
        }else if(myURL.pathname == '/producto3'){
            content = PRODUCTO3;
            //-- Obtengo las descripciones y precios de cada producto
            for (i=0; i<4; i++){
                content = content.replace('DESCRIPCION' + (i+1), descripcion["Monedero"][i])
                content = content.replace('PRECIO' + (i+1), precio["Monedero"][i])
            }
        
        //-- Acceder al recurso producto 4  
        }else if(myURL.pathname == '/producto4'){
            content = PRODUCTO4;
            //-- Obtengo las descripciones y precios de cada producto
            for (i=0; i<2; i++){
                content = content.replace('DESCRIPCION' + (i+1), descripcion["Jersey"][i])
                content = content.replace('PRECIO' + (i+1), precio["Jersey"][i])
            }
        //-- Acceder al recurso producto 5
        }else if(myURL.pathname == '/producto5'){
            content = PRODUCTO5;
            //-- Obtengo las descripciones y precios de cada producto
            content = content.replace('DESCRIPCION1' , descripcion["Bolso"][0])
            content = content.replace('PRECIO1', precio["Bolso"][0])
        ``` 

    * **recurso 'producto/carrito'**: Al solicitar este recurso, añadirá al carrito de la compra el producto donde lo haya solicitado. Sumará la cantidad de cada producto:
        ```javascript
        //-- Acceder a recurso carrito
        }else if(myURL.pathname == '/producto1/carrito' || myURL.pathname == '/producto2/carrito' ||
                myURL.pathname == '/producto3/carrito' || myURL.pathname == '/producto4/carrito' ||
                myURL.pathname == '/producto5/carrito' ){
            //-- Extraigo el producto
            producto_path = myURL.pathname.split('/')[1];
            //-- Establecer el nombre del producto
            if (producto_path =='producto1'){
                producto = 'Bufanda';
            }else if( producto_path == 'producto2'){
                producto = 'Gorro';
            }else if( producto_path == 'producto3'){
                producto = 'Monedero';
            }else if( producto_path == 'producto4'){
                producto = 'Jersey';
            }else{
                producto = 'Bolso';
            }
            //-- Añado el producto al array de productos
            productos.push(producto);
            //-- Contar la cantidad de cada producto
            let productos_sum = {};
            productos.forEach(function(numero){
                productos_sum[numero] = (productos_sum[numero] || 0) + 1;
            });
        ```           

       Añadirá los productos a la página de *carrito.html*, añadirá la **cookie** *carrito* con los 
       correspodientes productos con la sintaxis _**carrito= producto:cantidad**_ y además añadirá esos 
       productos a pedido: 
       ```javascript
        //-- Variables para devolver al html
        let total = '';
        let total_cookie = '';
        let list_prod = [];
        //-- Pasar los productos sumados a string
        for (i=0; i<Object.keys(productos_sum).length; i++){
            prod = Object.keys(productos_sum)
            cant = Object.values(productos_sum)
            total += ('<h4>' + prod[i] + ': ' + cant[i] + '</h4>')
            total_cookie += (prod[i] + ': ' + cant[i] + ', ')
            pedido = {"producto": prod[i],
                    "unidades": cant[i]}
            list_prod.push(pedido)
        }
        //-- Lista de productos, para el json
        list_productos = list_prod;
        console.log('PEDIDO:')
        console.log(list_productos)
        //-- Lista de productos para mostrar en la compra
        productos_carrito = total;
    
        //-- Asignar la cookie del pedido
        res.setHeader('Set-Cookie', "carrito=" + total_cookie);
        content = CARRO.replace('NINGUNO', total );
        content = content.replace('VOLVER', "<a class='button' href='/" + producto_path + "'>Volver atras</a>");
       ```                        

    * **recurso '/productos'**: Al solicitar este recurso, tenemos en cuenta la **barra de búsquedas** y nos mostrará por consola los productos que coinciden con esa búsqueda. Además, guardaremos en la variable global **busqueda** el resultado, para usarlo en el siguiente recurso.
        ```javascript
        //-- Recurso productos
        //-- Ahora vamos a tener en cuenta las busquedas
        }else if(myURL.pathname =='/productos'){
            console.log("Peticion de Productos!")
            content_type = mime_type["json"];

            //-- Leer los parámetros
            let param1 = myURL.searchParams.get('param1');

            //-- Convertimos los caracteres alphanumericos en string
            param1 = param1.toUpperCase();

            console.log("  Param: " +  param1);

            //-- Se construye nuevo Array de resultado de busquedas
            let result = [];

            //-- Para ello
            //-- Recorremos todos los productos de la base de datos
            //-- Y los que cuadren, se añaden al array
            for (let prod of productos_json) {
                //-- Pasar a mayúsculas
                prodU = prod.toUpperCase();

                //-- Si el producto comienza por lo indicado en el parametro
                //-- meter este producto en el array de resultados
                if (prodU.startsWith(param1)) {
                    result.push(prod);
                }
            }
            //-- Imprimimos el aray de resultado de busquedas
            console.log(result);
            busqueda = result;
            //-- Pasamos el resultado a formato JSON con stringify
            content = JSON.stringify(result);
        ```   
       Este recurso, va a estar enlazado con el fichero *cliente.js*, el cual va a devolver por pantalla en el 
       **display** correspondiente los productos que coincidan con estas búsqueda cuando la búsqueda sea mayor 
       o igual a 3 caracteres. Esto va a ser nuestra **petición AJAX**, que se realizará con el método 
       **XMLHttpRequest()**.

    * **recurso '/buscar'**: Este recurso se solicita cuando das al **botón 'buscar** de la página principal al realizar una **búsqueda**, de esta manera, comprobará que producto se ha buscado y te devolverá la página del producto correspondiente, y sino te mantendrá en la página principal.

    * **recurso distinto a los demás**: Si se solicita un recurso que no es ninguno de los anteriores, extraerá el **nombre del recurso** (*path*), comprobará sus carpetas y establecerá un fichero de busqueda **filename**. De esta manera, cogerá la **extensión** del fichero pedido para poder obtener su **mime**. Luego se leerá el recurso solicitado con el modulo *fs* y su método **readFile()**. En el caso de que no sea un recurso que tenga, se obtendrá una página de **404 NOT FOUND**.
        ```javascript
        }else{
            path = myURL.pathname.split('/');
            ext = '';
            if (path.length > 2){
                file = path[path.length-1]
                ext = file.split('.')[1]
                if(path.length == 3){
                    if (path[1].startsWith('producto')){
                        filename = file
                    }else{
                        filename = path[1] + '/' + file
                    }
                }else{
                    filename = path[2] + '/' + file
                }
            }else{
                filename = myURL.pathname.split('/')[1];
                ext = filename.split('.')[1]
            }
            fs.readFile(filename, (err, data) => {
                //-- Controlar si la pagina es no encontrada.
                //-- Devolver pagina de error personalizada, 404 NOT FOUND
                if (err){
                    res.writeHead(404, {'Content-Type': content_type});
                    res.write(ERROR);
                    res.end();
                }else{
                    //-- Todo correcto
                    //-- Devolvemos segun el tipo de mime
                    content_type = mime_type[ext];
                    res.setHeader('Content-Type', content_type);
                    res.write(data);
                    res.end();
                } 
            });
            return;
        }
        ```

15. En cada solicitud de recurso, se hará con el método GET estableciendo los campos de cabecera **Content-Type** con el valor del **mime**, y un **mensaje de 200 OK**, o si da error, **mensaje de 404 NOT FOUND** usando *res.writeHead()* o *res.setHeader()*. Además, se va a ir escribiendo los datos con *res.write()* y terminando con *res.end()*.
16. **Activar el servidor creado**, para que escuche en el **puerto** definido.
     * _**server.listen(PUERTO);**_
17. Además, te irás encontrando **comentarios en la consola**, para guiarte un poco el camino.
18. **¡SUERTE!**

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

   Este nombre de usuario, debe estar guardado en la base de datos de json, sino te saldrá un error de usuario 
   desconocido.

   ![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P2/wiki/login-error.JPG)

7. Tras loguearte, aparecerá tu nombre de usuario en la página. Y además, se habrá añadido a la _cookie_ *user* el nombre de usuario.
![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P2/wiki/cookie-user.JPG)

8. Además, aparecerá la opción de _finalizar compra_ (solo aparece si estas logueado).
![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P2/wiki/opcion-finalizar.JPG)

   Al darle *click* te mostrará un listado con los productos metidos en la cesta y un formulario para 
   rellenar, con dirección y numero de tarjeta. 
   ![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P2/wiki/finalizar.JPG)

   Después, recibirás un mensaje de confirmación. 
   ![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P2/wiki/finalizar-ok.JPG)

   Y tu pedido se habrá guardado en la base de datos de json.
   ![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P2/wiki/json.JPG)

9. Por otro lado, en la página de inicio también puedes encontrar una _barra de búsqueda_, la cual al introducir un producto te mostrará que productos coinciden con el introducido. Además, en esta barra de búsqueda te aparecerá un menú desplegable con los productos que has buscado anteriormente. Cualquier producto que elijas, deberás dar al botón *Buscar*.

   ![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P2/wiki/busqueda.JPG)

10. Centrándonos en los productos, si le hacemos *click* a cada uno, veremos los diferentes tipos con sus respectivos precios y descripciones, leídos del json.
![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P2/wiki/producto.JPG)
   Además, en estas páginas, podremos volver al inicio dándole al botón *Acceso a pagina principal* o, 
   podremos añadir productos con el botón *Añadir al carrito*. 
   Con este botón último, podremos visualizar los productos que vayamos añadiendo,
   ![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P2/wiki/carrito.JPG)
   los cuales también se añadirán a la _cookie__ *carrito* con los productos añadido y las cantidades, con el 
   formato *carrito=producto:cantidad*.
   ![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P2/wiki/cookie-carrito.JPG)

11. Para finalizar, si metes un recurso que no existe, te aparecerá la página de _**404 NOT FOUND**_.
![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P2/wiki/404.JPG)

12. Ah, se nos olvidaba! Todos los productos son 100% hechos a mano, ¡esperamos tu pedido!

   **ESPERO VEROS MUY PRONTO :)** 

## Mejoras
Las mejoras realizadas han sido:
  * **Autentificación con usuario y password**.
  * En el registro de los pedidos realizados, se ha tenido en cuenta la **cantidad de cada producto** (más de 1)

***
## Autor
>[Ana Poveda Garcia Herrero](https://github.com/anapgh) 

## Licencia
![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P0/wiki/licencia.PNG)