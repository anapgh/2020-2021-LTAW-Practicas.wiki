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

### Proceso de renderizado
Gestiona sólo su página web (y no tiene visibilidad del resto de elementos) que es el que lanza las GUIs como páginas webs en los "navegadores", y los procesos de renderizado (index.js), uno por cada ventana.

En nuestro caso, esta compuesta por:
  * La página principal, llamada *index.html* y tiene su propia hoja de estilo llamada *style.css*.
En esta página podemos encontrar: 
    1. En la cabecera *Head*:
       * El formato de texto, en este caso *UTF-8*.
       * La compatibilidad con diferentes dispositivos.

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
   ```
   npm i electron-builder --save-dev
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
  * Empaquetado de la app, par el sistema operativo ubuntu/linux.
  * Mostrar la URL de conexión mediante un código QR en la interfaz gráfica.
  * Mostrar más información del sistema: Arquitectura, plataforma y directorio.