![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P3/wiki/portada.JPG)

## Índice de contenidos
* [Documentación técnica](#Documentación-técnica)
* [Manual de usuario](#Manual-del-usuario)
* [Mejoras](#Mejoras)

## Documentación técnica
### ¡Bienvenido!
Espero que te gusten las aplicaciones web, porque vamos a crear... ¡un *CHAT*!

Lo primero que te vas a encontrar es una carpeta llena de archivos:
![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P3/wiki/archivos.JPG)

Omitimos S8 y S9 (son de ejercicios de aprendizaje) y wiki (que trae imágenes para crear el manual). Por lo que nos quedamos con lo demás:
  * **node_modules**. Se encuentran los módulos instalados en *node*.  
  * **package-lock**. Se encuentran las dependencias del programa.
  * **server.js**. Programa del servidor web.
  * **public**:
     * **imagenes**. Imágenes utilizadas.
     * **letra**. Fuentes de las letras utilizadas.
     * **silbido.mp3**. Sonido.
     * **client.js**. Programa del cliente-navegador.
     * **index.html**. Página principal.
     * **style.css**. Para el estilo de la página web.

Nuestro proyecto consiste en un pequeño chat, el cual tiene una parte Front end (lo que ve el cliente) y una parte Back end (el servidor).

### Front end
En diseño de software el *front end* es la parte del software que interactúa con los usuarios.

En nuestro caso, esta compuesta por:
  * La página principal, llamada *index.html* y tiene su propia hoja de estilo llamada *style.css*.
En esta página podemos encontrar: 
    1. En la cabecera *Head*:
       * El formato de texto, en este caso *UTF-8*.
       * La compatibilidad con diferentes dispositivos.
       * El título de la página.
       * El link con su hoja de estilo CSS.
       * La biblioteca cargada de _*'socket.io'*_, la cual se carga así:
         ```html
         <script src="/socket.io/socket.io.js"></script>
         ```
       * Fichero JavaScript correspondiente al cliente, *cliente.js*.
    2. En el cuerpo *Body* tenemos:
       * Caja de texto para introducir el **nickname**.
       * Caja de texto para mandar **mensajes** junto a un **display** para mostrarlos.


    ```html
    <!DOCTYPE html>
    <html>
        <head>
            <meta charset="UTF-8">
            <meta http-equiv="X-UA-Compatible" content="IE=edge">
            <meta name="viewport" content="width=device-width, initial-scale=1.0">
            <link rel="stylesheet" href="style.css">
            <title>Práctica 3: Chat</title>

            <!-- Cargar la biblioteca Socket.IO. Nos la debe entregar el servidor -->
            <script src="/socket.io/socket.io.js"></script>

            <!-- Cliente que usa los Sockets.io-->
            <script src="client.js" defer></script>
        </head>

        <body>
            <h2>Chat</h2>

            <div id='total'>
                <br>

                <div id='cuadrado-nick'>
                    <h4>Introduce el nick:</h4>
                    <input type="text" id="nick">
                </div>
            
                <div id='chat'>
                    <h3>SALA DE CHAT</h3>
                    <p id="display"></p>

                    <br>

                    <div id='cuadrado-msg'>
                    <input type="text" placeholder="Escribe aquí los mensajes..." autocomplete="off" id="msg_entry">
                    </div>
                
                    <br>
                </div>
                <br>
            </div>
        </body>
    </html>
    ```
  * El programa *client.js*, el cual se encarga del funcionamiento del cliente en el navegador. Va a hacer lo siguiente:
     1. **Crear un _websocket_**.

        ```javascript
        const socket = io();
        ```
     2. Enviar **mensajes en el display**, con cada mensaje recibido suena un **sonido**.
     3. Informar a los usuarios que un **usuario esta escribiendo**.
     4. Leer el **nickname** del usuario.

    ```javascript
    //-- Elementos del interfaz
    const display = document.getElementById("display");
    const msg_entry = document.getElementById("msg_entry");
    const msg_nick = document.getElementById("nick");

    //-- Variable del nickname
    let nickname = 'Desconocido';

    //-- Variable que muestra si se escribe
    let user_write = false;

    //-- Cargar sonido
    let silbido = new Audio('silbido.mp3');

    //-- Crear un websocket. Se establece la conexión con el servidor
    const socket = io();


    //-- Evento message
    socket.on("message", (msg)=>{
        display.innerHTML += '<p style="color:black">' + msg + '</p>';
        if(!msg.includes('esta escribiendo...')){
            //-- Sonar cuando el mensaje sea distinto a estar escribiendo
            silbido.play();
        }
    });

    //-- Al apretar el botón se envía un mensaje al servidor
    msg_entry.onchange = () => {
        //-- Si hay valor en la caja, enviar el valor
        if (msg_entry.value){
            socket.send(nickname + ': ' + msg_entry.value);
            user_write = false;
        }
        //-- Borrar el mensaje actual
        msg_entry.value = "";
    }

    //-- Al estar escribiendo se les manda un mensaje a los usuarios
    msg_entry.oninput = () => {
        //-- Si esta escribiendo
        if(!user_write){
            user_write = true;
            socket.send('El usuario ' + nickname + ' esta escribiendo...');
        };
    };

    console.log(nickname)

    //-- Al introducir el botón del nick se le asigna
    msg_nick.onchange = () => {
        if(msg_nick.value){
            nickname = msg_nick.value;
        }
        console.log(nickname);
    };
    ```   

   

### Back end 
En diseño de software el *back end* es la parte que procesa la entrada desde el *front end*.

## Manual del usuario


## Mejoras
Las mejoras realizadas han sido:
  * Incluir sonidos cuando se reciben mensajes.
  * Permitir que los usuarios tengan nicknames.
  * Añadir la funcionalidad de "El usuario x está escribiendo...".

