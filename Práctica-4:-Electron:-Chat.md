![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P4/wiki/portada.JPG)

## Índice de contenidos
* [Documentación técnica](#Documentación-técnica)
* [Manual de usuario](#Manual-del-usuario)
* [Mejoras](#Mejoras)

## Documentación técnica
### ¡Bienvenido!
Espero que te gusten las aplicaciones web, porque vamos a crear... ¡un *SERVER CHAT*!

Lo primero que te vas a encontrar es una carpeta llena de archivos:

![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P4/wiki/archivos.JPG)

Omitimos S10 (son de ejercicios de aprendizaje) y wiki (que trae imágenes para crear el manual). Por lo que nos quedamos con lo demás:
  * **dist**. Donde se encuentra el empaquetado de la aplicación.
  * **node_modules**. Se encuentran los módulos instalados en *node*.  
  * **package-lock** y **package**. Se encuentran las dependencias del programa.
  * **main.js**. Programa principal del procesado principal de la web (servidor). 
  * **public**: Es exactamente igual que el de la [Práctica 3](https://github.com/anapgh/2020-2021-LTAW-Practicas/wiki/Pr%C3%A1ctica-3:-Websockets:-Chat#https://github.com/anapgh/2020-2021-LTAW-Practicas).
  * **index.html**. Archivo *html* del proceso de renderizado, la interfaz gráfica.
  * **index.js**. Archivo *js* del proceso de renderizado, la interfaz gráfica.
  * **style.css**. Archivo *css* del proceso de renderizado, la interfaz gráfica.

Nuestro proyecto consiste en una aplicación de 'Chat server' hecha con **electron**, el cual va a tener una **proceso principal** y un **proceso de renderizado** el se encarga de la *interfaz gráfica*. 

### Proceso principal
**main.js**, es el que toma el control al arrancar la aplicación y lanza los navegadores. Gestiona los procesos renderizadores.

En nuestro caso también se llama **main.js**, va a estar basada en nuestra P3, el **public** se va a quedar igual y el **server.js** se le va a añadir código sin afectar a lo demás.

1. Partimos del código de la P3, un servidor que le llegan mensajes. Vamos a añadirle más módulos necesarios, *ip*, *process* y *electron*:
   ```javascript
   //-- Cargar las dependencias
   const electron = require('electron');
   const ip = require('ip');
   const process = require('process');
   ```
2. Vamos a crear una variable para crear la ventana principal de la app.
   ```javascript
   //-- Variable para acceder a la ventana principal
   //-- Se pone aquí para que sea global al módulo principal
   let win = null;
   ```
3. Se crea la **app de electron** con el método **_electron.app.on()_** y le metemos el evento *ready* para cuando haya cargado. Y de esta manera se crea la ventana que habiamos definido con sus dimensiones.
4. Se va a cargar el fichero que contiene la interfaz gráfica con el método  **_win.loadFile(fichero)_**.
5. Tras esto vamos a acceder al sistema para obtener información para enviar al proceso de renderizado. Esta información, se va a enviar al renderizador usando el evento *ready-to-show* y el método **_win.on()_**. De esta manera se envían los datos. Otra información que se va a ir mandando, son los mensajes y el número de usuarios conectados, que se va a ir mandando con **_win.webContents.send(nombre del evento, msg)_** también.
   ```javascript
    //-- Esperar a que la página se cargue  con el evento 'ready-to-show'
    win.on('ready-to-show', () => {
        console.log("Enviando datos...");
        //-- send(nombre evento, mensaje)
        win.webContents.send('informacion', datos);
    });
   ```
6. Además, se a recibir mensajes del renderizador, el mensaje que se envía la pulsar el botón de la aplicación de electron. Estos mensajes se van a recibir con el método **ipcMain.handle()**.
   ```javascript
   //----- Mensajes recibidos del renderizado --------

   //-- Esperar a recibir los mensajes de botón apretado (Test)
   electron.ipcMain.handle('test', (event, msg) => {
       console.log("-> Mensaje: " + msg);
       //-- Reenviarlo a todos los clientes conectados
       io.send(msg);
   });
   ```
Aquí tenemos el código completo:
```javascript
//-- Cargar las dependencias
const socket = require('socket.io');
const http = require('http');
const express = require('express');
const colors = require('colors');
const electron = require('electron');
const ip = require('ip');
const process = require('process');


const PUERTO = 9000;

//-- Variable para acceder a la ventana principal
//-- Se pone aquí para que sea global al módulo principal
let win = null;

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

  //-- Enviar numero de usuarios al renderer
  win.webContents.send('users', num_user);

  //-- Enviar mensaje de bienvenida al usuario
  socket.send(bienv_msg);

  //-- Enviar mensaje de nuevo usuario a todos los usuarios
  io.send(conec_msg);

  //-- Enviar al render mensaje de conexion
  win.webContents.send('msg_client', conec_msg);

  //-- Evento de desconexión
  socket.on('disconnect', function(){
    console.log('** CONEXIÓN TERMINADA **'.yellow);
    //-- Decrementamos el numero de usuarios conectados
    num_user -= 1;

    //-- Enviar numero de usuarios al renderer
    win.webContents.send('users', num_user);

    //-- Enviar mensaje de desconexión de usuario a todos los usuarios
    io.send(desc_msg);

    //-- Enviar al render mensaje de desconexion
    win.webContents.send('msg_client', desc_msg);
  });  

  //-- Mensaje recibido: Reenviarlo a todos los clientes conectados
  socket.on("message", (msg)=> {
    console.log("Mensaje Recibido!: " + msg.blue);

    //-- Enviar al render
    win.webContents.send('msg_client', msg);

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

//------ Crear la app de electron ----
electron.app.on('ready', () => {
    console.log("Evento Ready!");

    //-- Crear la ventana principal de nuestra aplicación
    win = new electron.BrowserWindow({
        width: 1000,  //-- Anchura 
        height: 1000,  //-- Altura

        //-- Permitir que la ventana tenga ACCESO AL SISTEMA
        webPreferences: {
            nodeIntegration: true,
            contextIsolation: false
      }

    });

    //-- Cargar interfaz gráfica en HTML
    let fichero = "index.html"
    win.loadFile(fichero);

    //-- Obtener informacion a enviar al renderizador
    //-- Obtener versiones
    v_node = process.versions.node;
    v_chrome = process.versions.chrome;
    v_electron = process.versions.electron;
    //-- Obtener arquitectura
    arch = process.arch;
    //-- Obtener plataforma
    platform = process.platform;
    //-- obtener directorio
    direct = process.cwd();
    //-- Obtener direccion IP
    dir_ip = ip.address();
    //-- Numero de usuario ya lo tenemos calculado
    //-- El puerto tambien

    //-- Reagrupar los datos a enviar
    let datos = [v_node, v_chrome, v_electron, arch, platform, direct,
                dir_ip, PUERTO, fichero];

    //-- Esperar a que la página se cargue  con el evento 'ready-to-show'
    win.on('ready-to-show', () => {
        console.log("Enviando datos...");
        //-- send(nombre evento, mensaje)
        win.webContents.send('informacion', datos);
    });

});

//----- Mensajes recibidos del renderizado --------

//-- Esperar a recibir los mensajes de botón apretado (Test)
electron.ipcMain.handle('test', (event, msg) => {
    console.log("-> Mensaje: " + msg);
    //-- Reenviarlo a todos los clientes conectados
    io.send(msg);
});
```

### Proceso de renderizado
Gestiona sólo su página web (y no tiene visibilidad del resto de elementos) que es el que lanza las GUIs como páginas webs en los "navegadores", y los procesos de renderizado (index.js), uno por cada ventana.

En nuestro caso, esta compuesta por:
  * La página principal, llamada *index.html* y tiene su propia hoja de estilo llamada *style.css*.
En esta página podemos encontrar: 
    1. En la cabecera *Head*:
       * El formato de texto, en este caso *UTF-8*.
       * La compatibilidad con diferentes dispositivos.
       * Código de seguridad.
       * El link con su hoja de estilo CSS.
       * Fichero JavaScript correspondiente al cliente, *index.js*.
       * El título de la página.
    2.  En el cuerpo *Body* tenemos:
       * **Información del sistema**.
       * **Usuarios conectados** al chat.
       * **Ip** de la conexión de la app.
       * **Código qr** asociado  la ip
       * **Botón** para enviar mensaje a todos los clientes.
       * **Display** para visualizar los mensajes del chat.
    ```html
    <!DOCTYPE html>
    <html>
        <head>
            <meta charset="UTF-8">
            <meta http-equiv="X-UA-Compatible" content="IE=edge">
            <meta name="viewport" content="width=device-width, initial-scale=1.0">

            <!-- Permitir sólo scripts y ficheros de la máquina local -->
            <!-- Con esto se elimina el aviso de seguridad: Insecure Content-Security-Policy -->
            <meta http-equiv="Content-Security-Policy" content="default-src 'self'; img-src 'self' data:" />

            <link rel="stylesheet" href="index.css">
            <script src="index.js" defer></script>

            <title>Practica 4: Aplicación Chat con electron</title>
        </head>
        <body>
            <h1>HOME CHAT SERVER</h1>

            <div id="left">
                <h2>Información:</h2>
                <ul>
                    <li>Version de Node: <span id="info1" class="blue"></span> </li>
                    <li>Version de Chrome: <span id="info2" class="blue"></span></li>
                    <li>Version Electron: <span id="info3" class="blue"></span></li>
                    <li>Arquitectura: <span id="info4" class="blue"></span> </li>
                    <li>Plataforma: <span id="info5" class="blue"></span></li>
                    <li>Diretorio: <span id="info6" class="blue"></span></li>
                </ul>
            <hr>
                <h2>Usuarios conectados:</h2>
                <p id="users"></p>
            <hr>
                <h2>Dirección IP</h2>
                <p id="ip"></p>
                <br>
                <img src="" id="qrcode">
                <br>
            </div>
            <div id="right">
                <h2>Pruebas</h2>
                <p><input type="button" value="Message" id="btn_test"></p>
                <hr>
                <h2>Mensajes:</h2>
                <p id="display"></p>
                <hr>
            </div>
        </body>
    </html>
    ```
  * El programa *index.js*, se encarga de renderizar la información de cada ventana.
    1. Va a cargar los módulos *electron* y *qrcode*.
    2. Va a obtener los valores a mostrar en la interfaz gráfica mediante la comunicación con el proceso principal. Esto lo va a hacer mediante el método **_ipc.Renderer.on()_**. Cuando llegue un evento con ese nombre, recibirá la información, en ste caso, la **información del sistema**, el **número de usuarios conectados*, la **ip**, el **puerto** y el **fichero html** del renderizador (para luego crear la url). Además, también se va a recibir los **mensajes de los clientes**.
    3. También, se va a generar el **código qr** de la url mediante el método **_toDataURL()_**.
    4. Por último, cada vez que se pulse al bóton de **Message**, se le enviará un mensaje al **proceso principal** mediante el método _**ipcRenderer.invoke(evento, mensaje)**_.

    Aquí tenemos el código completo:
    ```javascript
    //-- Es el proceso de renderizado

    const electron = require('electron');
    const qrcode = require('qrcode');

    console.log("Hola desde el proceso de la web...");

    //-- Obtener elementos de la interfaz
    const v_node = document.getElementById("info1");
    const v_chrome = document.getElementById("info2");
    const v_electron = document.getElementById("info3");
    const archi = document.getElementById("info4");
    const plataf = document.getElementById("info5");
    const direct = document.getElementById("info6");
    const num_usuarios = document.getElementById("users");
    const dir_ip = document.getElementById("ip");
    const code = document.getElementById("qrcode");
    const boton = document.getElementById("btn_test");
    const mensajes = document.getElementById("display");


    //------ Mensajes recibidos del proceso MAIN ------

    //-- Información del sistema
    electron.ipcRenderer.on('informacion', (event, message) => {
        console.log("Recibido: " + message);

        //-- Extraemos cada dato
        v_node.textContent = message[0];
        v_chrome.textContent = message[1];
        v_electron.textContent = message[2];
        archi.textContent = message[3];
        plataf.textContent = message[4];
        direct.textContent = message[5]
        url = ("http://" + message[6] + ":" + message[7] + "/" + message[8]);
        dir_ip.textContent = url;

        //-- Generar el codigo qr de la url
        qrcode.toDataURL(url, function (err, url) {
            code.src = url;
        });

    });

    //-- Numero de usuarios
    electron.ipcRenderer.on('users', (event, message) => {
        console.log("Recibido: " + message);
        num_usuarios.textContent = message;
    });

    //-- Mensajes de los clientes
    electron.ipcRenderer.on('msg_client', (event, message) => {
        console.log("Recibido: " + message);
        mensajes.innerHTML += message + "<br>";
    });

    //------ Mensajes enviados al proceso MAIN ------
    boton.onclick = () => {
        console.log("Botón apretado!");

        //-- Enviar mensaje al proceso principal
        electron.ipcRenderer.invoke('test', ">>> ESTAIS SIENDO OBSERVADOS POR UNA APP");
    };  

    ```

## Manual del usuario
### ¡Bienvenido al **Chat Server**!

A continuación, puedes seguir los siguientes pasos:
1. Lo primero de todo, debes instalar en tu ordenador los paquetes de *node* de los que depende el funcionamiento del **Chat Server**. Para ello mete la ruta de la carpeta donde se encuentra tu práctica en la *shell* y ejecuta los siguientes comandos:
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
   ```
   npm i electron
   ```
   ```
   npm i ip
   ```
   ```
   npm i process
   ```

2. Después de tener los paquetes instalados, abre el terminal como puede ser el integrado de *VSCode* y escribe lo siguiente:
   * **npm start**
3. Tras esto, se te iniciará el servidor de nuestro servidor chat (como ya vimos en la P3) y se nos abrirá además la **aplicación electron**, en la cual podremos ver información del sistema, de versiones, la ip para conectarse, el número de usuarios conectados y los mensajes mandados por clientes.
   ![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P4/wiki/app-electron.JPG)
4. Después, al igual que hicimos en la P3, abre un navegador como puede ser *Firefox*, e introduce la dirección IP de *localhost* (127.0.0.1) y el puerto donde escucha el servidor (9000), de la siguiente manera como URL:
    * _**127.0.0.1:9000**_ 
    1. ¡Ya podrás visualizar el chat!.

        ![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P3/wiki/Paginaweb1.JPG)

    2. Abre tantos navegadores como clientes/usuarios quieras en tu chat.
    3. Podrás elegir tu **nickname**, para ello escríbelo y dale a *ENTER*. Si no eliges ningún nickname, por defecto 
 de llamarás *'desconocido'*.
    4. Los **mensajes** escríbelos y dale a *ENTER* para enviar. Todos los mensajes que mandes le llegarán a todos los usuarios conectados. Además, con cada **mensaje recibido** sonará un **tono**.
    5. El chat te informará de las **nuevas conexiones**, de los **abandonos** del chat y de cuando un **usuario esta escribiendo**.

        ![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P3/wiki/sucesos1.JPG)

    6. Podrás solicitar ciertos **recursos especiales** escribiendo en la caja de mensajes esto:
        * **'/help'**: Mostrar los comandos soportados.
        * **'/list'**: Mostrar el numero de usuarios conectados. 
        * **'/hello'**: El servidor te devuelve el saludo.
        * **'/date'**: Mostrar la fecha actual.

           ![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P3/wiki/help-list.JPG)

           ![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P3/wiki/hello-date.JPG)
5. Todo esto que sucede en este chat, creado en la P3, se va a mostrar en nuestra **aplicación de electron**. 
6. **Recibe todos los mensajes enviados** por los clientes. Y puede ver cuantos están conectados.

   ![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P4/wiki/app-funcion.JPG)
7. Puede además enviarle un mensaje a todos los clientes conectados pulsando al botón **Message**.

   ![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P4/wiki/mensaje.JPG)

8. Y para poder **unirte** a este chat server puedes introducir la **ip** dada o coger el ***código qr**, y así poder verlo en el mismo dispositivo.
9. Y ya solo queda decirte que... **¡A CHATEAR!**.

## Mejoras
Las mejoras realizadas han sido:
  * Empaquetado de la app, para el sistema operativo Windows mediante el comando ```npm run dist```.
  * Mostrar la URL de conexión mediante un código QR en la interfaz gráfica.
  * Mostrar más información del sistema: Arquitectura, plataforma y directorio.

## Autor
>[Ana Poveda Garcia Herrero](https://github.com/anapgh) 

## Licencia
![](https://github.com/anapgh/2020-2021-LTAW-Practicas/blob/main/P0/wiki/licencia.PNG)