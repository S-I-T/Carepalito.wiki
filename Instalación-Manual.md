# Instalación manual de carepalito

1. Instalar RASPBIAN JESSIE WITH PIXEL, instrucciones e imagen para instalación en https://www.raspberrypi.org/downloads/raspbian/
2. Una vez copiada la tarjeta SD, iniciar RPi (con pantalla, teclado y mouse)
3. Abrir terminal y ejecutar **sudo raspi-config **
    * Habilitar cámara, ssh e i2c (opción 5)
    * Definir salida de audio por jack 3.5mm para audífonos (opción 7 > A4)
    * [opcional] Cambiar password (opción 2)
    * [opcional] Configurar hostname (opción 7) (opción A2)
    * [opcional] Configurar idioma de teclado (opción 4)
    * Finalizar y reiniciar
4. Conectar RPi a internet (Wifi o Ethernet)
5. Ejecutar **sudo apt-get update** para actualizar RPi
6. Instalar paquetes necesarios, ejecutando en el terminal: **sudo apt-get install python-pyaudio sox libasound2-dev libatlas-base-dev libttspico-utils**
7. Configurar captura de audio (http://docs.kitt.ai/snowboy/#set-up-audio):
    * Ejecutar el comando **arecord -l** para detectar el número de tarjeta y device, en nuestro caso hw:1,0
    * Agregar/editar el archivo _~/.asoundrc_ para configurar entrada de micrófono, ejecutar el comando **nano ~/.asoundrc** y agregar lo siguiente: 
    `pcm.!default {`
      `type asym`
      `playback.pcm {`
      `type plug`
      `slave.pcm "hw:0,0"`
    `}`
    `capture.pcm {`
      `type plug`
      `slave.pcm "hw:1,0"`
    `}`
 `}`
8. Instalar/actualizar node y npm:
    * Instalar repositorio de paquetes de nodejs, ejecutando el comando **curl -sL https://deb.nodesource.com/setup_7.x | sudo -E bash -**
    * Ejecutar el comando **sudo apt-get install nodejs**
9. Descargar código de carepalo, desde https://github.com/S-I-T/Carepalito
10. Ingresar a la carpeta con el código y ejecutar el comando **npm install** para instalar dependencias de código
11. Ingresar a la carpeta con el código de la cara y ejecutar el comando **npm install** para instalar dependencias de código de la cara
12. Configurar cuentas de servicios Google Cloud, API.ai y Google APIs
13. Iniciar Carepalito con el código **node index.js**