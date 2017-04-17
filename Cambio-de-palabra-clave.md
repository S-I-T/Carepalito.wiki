# Cambio de palabra clave

Para cambiar la palabra clave de Carepalito (la palabra que lo despierta y lo deja escuchando comandos), debes seguir los siguientes pasos:

0. Desde tu computador o Raspberry Pi, con el micrófono conectado (de preferencia el mismo que utiliza tu Carepalito), abre tu navegador (recomendamos Chromium/Chrome/Firefox) y anda a [snowboy](https://snowboy.kitt.ai)
1. Ingresa con tu cuenta (Google, Facebook o Github) en el costado superior derecho de la página
2. Presiona el botón **Create Hotword**
3. Sigue las instrucciones de la página, al final del proceso se descargará un archivo con extensión **pmdl**
4. Copia el archivo descargado a la carpeta **res** dentro del directorio donde instalaste Carepalito
5. Modifica el archivo de configuración **config.json**, en la ruta sentidos > audicion > sonus > hotwords, cambia el nombre de archivo **carepalo.pmdl** por el de tu archivo
6. Reinicia Carepalito y llamalo con su nuevo nombre

