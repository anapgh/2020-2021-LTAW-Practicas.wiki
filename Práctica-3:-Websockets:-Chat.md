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

En nuestro caso, esta compuesta por un único archivo de JavaScript llamado *server.js* , que lo ejecutaremos con *node.js*.

En este archivo nos encontraremos lo siguiente:

1. Importación de los **módulos** a utilizar, *socket*, *http*, *express* y *colors*.
   ```javascript
   //-- Cargar las dependencias
   const socket = require('socket.io');
   const express = require('express');
   const colors = require('colors');
   ```
2. El **puerto** donde escucha el servidor, en este caso, el puerto **9000**.
   ```javascript
   const PUERTO = 9000;
   ```
3. Crear las variables de los mensajes de texto necesarias.
4. Crear una **aplicación web** con *'express'*, y asociarla a un **servidor http**. Se crea un **servidor websocket** asociado al **servidor web**.
   ```javascript
   //-- Crear una nueva aplciacion web
   const app = express();

   //-- Crear un servidor, asosiaco a la App de express
   const server = http.Server(app);

   //-- Crear el servidor de websockets, asociado al servidor http
   const io = socket(server);
   ```
5. Definimos los **puntos de entrada** de  nuestra **aplicación web**, este caso solo tenemos una que va a ser la página principal *index.html*. 
6. Hacemos una **gestión de sockets io** utilizando diferentes eventos:
   * Evento de nueva conexión. Informa de una nueva conexión en el chat.
   * Evento de desconexión. Informa de una desconexión del chat.
   * Evento de mensaje. Recibirá los mensajes enviados por los clientes. Hay dos tipos:
      * Mensajes normales. Se reenvían a todos los clientes conectados, utilizando:
        ```javascript
        io.send(msg);
        ```
      * Mensajes con comandos especiales. Se reenvía la respuesta solo al cliente que lo ha solicitado, utilizando: 
        ```javascript
        socket.send(msg);
        ```
        Estos comandos se detectan con el **carácter '/'**, y van a ser los siguientes:
        1. **'/help'**: Mostrar los comandos soportados.
        2. **'/list'**: Mostrar el numero de usuarios conectados. Esto se irá calculando en función de los eventos anteriores.
        3. **'/hello'**: El servidor te devuelve el saludo.
        4. **'/date'**: Mostrar la fecha actual.
```javascript
//-- Cargar las dependencias
const socket = require('socket.io');
const http = require('http');
const express = require('express');
const colors = require('colors');


const PUERTO = 9000;

//-- Creamos la variable de numero de usuarios conectados
let num_user = 0;

//-- Creamos el objeto fecha
const tiempo = Date.now();
const fecha = new Date(tiempo);


//-- Establecemos los mensajes a mostrar en el chat
//-- Para el recurso '/help'
let help_msg = ("Los comandos soportados son los siguientes:<br>" +
                ">>> <b>'/help'</b>: Mostrar los comandos soportados<br>" +
                ">>> <b>'/list'</b>: Mostrar numero de usuarios conectados<br>" +
                ">>> <b>'/hello'</b>: El servidor te saluda<br>" +
                ">>> <b>'/date'</b>: Mostrar la fecha actual<br>");

//-- Para el recurso '/list'
let list_msg = ("Número de usuarios conectados: ");

//-- Para el recurso '/hello'
let hello_msg = ("¡HOLA! Gracias por unirte al chat, espero que disfrutes");

//-- Para el recurso '/date'
let date_msg = ("Fecha actual: <b>" + fecha.toUTCString()+ "</b>");
                    
//-- Para un recurso distinto
let error_msg = ("Comando no reconocido");

//-- Mensaje de Bienvenida
let bienv_msg = ('>>> ¡Bienvenido al chat!');

//-- Mensaje de nueva conexión
let conec_msg = ('>>> Nuevo usuario conectado');

//-- Mensaje fin conexión
let desc_msg = ('>>> Un usuario ha abandonado el chat');

//-- Crear una nueva aplciacion web
const app = express();

//-- Crear un servidor, asosiaco a la App de express
const server = http.Server(app);

//-- Crear el servidor de websockets, asociado al servidor http
const io = socket(server);

//-------- PUNTOS DE ENTRADA DE LA APLICACION WEB
//-- Definir el punto de entrada principal de mi aplicación web
app.get('/', (req, res) => {
  path = __dirname + '/public/index.html';
  res.sendFile(path);
  console.log("Solicitado acceso al chat");
});

//-- Esto es necesario para que el servidor le envíe al cliente la
//-- biblioteca socket.io para el cliente
app.use('/', express.static(__dirname +'/'));

//-- El directorio publico contiene ficheros estáticos
app.use(express.static('public'));

//-- Comprobar los comandos especiales
function check_command(msg){
  let data;
  if(msg == '/help'){
    console.log('>>> Mostrar Comandos soportados');
    data = help_msg;
  }else if(msg == '/list'){
    console.log('>>> Numero de usuarios conectados');
    data = list_msg + num_user;
  }else if(msg == '/hello'){
    console.log('>>> Servidor  devuelve el saludo');
    data = hello_msg;
  }else if(msg == '/date'){
    console.log('>>> Mostrar la fecha');
    data = date_msg;
  }else{
    console.log('>>> Comando no reconocido');
    data = error_msg;
  };
  return(data);
};

//------------------- GESTION SOCKETS IO
//-- Evento: Nueva conexion recibida
io.on('connect', (socket) => {
  
  console.log('** NUEVA CONEXIÓN **'.yellow);
  //-- Incrementamos el numero de usuarios conectados
  num_user += 1;

  //-- Enviar mensaje de bienvenida al usuario
  socket.send(bienv_msg);

  //-- Enviar mensaje de nuevo usuario a todos los usuarios
  io.send(conec_msg);

  //-- Evento de desconexión
  socket.on('disconnect', function(){
    console.log('** CONEXIÓN TERMINADA **'.yellow);
    //-- Decrementamos el numero de usuarios conectados
    num_user -= 1;
    //-- Enviar mensaje de desconexión de usuario a todos los usuarios
    io.send(desc_msg);
  });  

  //-- Mensaje recibido: Reenviarlo a todos los clientes conectados
  socket.on("message", (msg)=> {
    console.log("Mensaje Recibido!: " + msg.blue);
    //-- Descarto el nombre de usuario
    msg_text = msg.split(' ')[1];
    //-- Comprobar si el mensaje es un recurso
    if(msg_text.startsWith('/')){
      console.log("Recurso recibido!: " + msg_text.red);
      //-- Comprobamos el recurso solicitado
      data = check_command(msg_text);
      socket.send(data);
    }else{
      //-- Reenviarlo a todos los clientes conectados
      io.send(msg);
    }
  });
});

//-- Lanzar el servidor HTTP
//-- ¡Que empiecen los juegos de los WebSockets!
server.listen(PUERTO);
console.log("Escuchando en puerto: " + PUERTO);
```
## Manual del usuario
### ¡Bienvenido al **Chat**!

A continuación, puedes seguir los siguientes pasos:
1. Lo primero de todo, debes instalar en tu ordenador los paquetes de *node* de los que depende el funcionamiento del **Chat**. Para ello mete la ruta de la carpeta donde se encuentra tu práctica en la *shell* y ejecuta los siguientes comandos:
   ```
   npm i websocket
   ```
   ```
   npm i socket.io
   ```
   ```
   npm i express
   ```
   ```
   npm i colors
   ```
2. Después de tener los paquetes instalados, abre el terminal como puede ser el integrado de *VSCode* y escribe lo siguiente:
   * **node_ server.js_**
3. Tras esto, se te iniciará el servidor de nuestra aplicación chat.
4. Después, abre un navegador como puede ser *Firefox*, e introduce la dirección IP de *localhost* (127.0.0.1) y el puerto donde escucha el servidor (9000), de la siguiente manera como URL:
    * _**127.0.0.1:9000**_
5. ¡Ya podrás visualizar el chat!.

   ![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P3/wiki/Paginaweb1.JPG)
6. Abre tantos navegadores como clientes/usuarios quieras en tu chat.
7. Podrás elegir tu **nickname**, para ello escríbelo y dale a *ENTER*. Si no eliges ningún nickname, por defecto de llamarás *'desconocido'*.
8. Los **mensajes** escríbelos y dale a *ENTER* para enviar. Todos los mensajes que mandes le llegarán a todos los usuarios conectados. Además, con cada **mensaje recibido** sonará un **tono**.
9. El chat te informará de las **nuevas conexiones**, de los **abandonos** del chat y de cuando un **usuario esta escribiendo**.

   ![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P3/wiki/sucesos1.JPG)
10. Podrás solicitar ciertos **recursos especiales** escribiendo en la caja de mensajes esto:
   * **'/help'**: Mostrar los comandos soportados.
   * **'/list'**: Mostrar el numero de usuarios conectados. 
   * **'/hello'**: El servidor te devuelve el saludo.
   * **'/date'**: Mostrar la fecha actual.

     ![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P3/wiki/help-list.JPG)

     ![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P3/wiki/hello-date.JPG)

11. Y ya solo queda decirte que... **¡A CHATEAR!**.


## Mejoras
Las mejoras realizadas han sido:
  * Incluir sonidos cuando se reciben mensajes.
  * Permitir que los usuarios tengan nicknames.
  * Añadir la funcionalidad de "El usuario x está escribiendo...".

## Autor
>[Ana Poveda Garcia Herrero](https://github.com/anapgh) 

## Licencia
![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P0/wiki/licencia.PNG)