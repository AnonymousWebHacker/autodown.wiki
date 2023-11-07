Configuracion
Todas las configuracione estan en el archivo `autodown.conf`

Mejoras:
* Notificacion por telegram de las actualizaciones
* Modficar las URL para descargar
* Espesificar ritmo de descarga `d` para diario , `s` para semanal



## Notificar por Telegram
Modifica el token para Telegram y URLs de descargas
```
# Telegram KEY API Config
telegram_api_token="token_here"
telegram_chat_id="@channel"
```
## Modificar las URL
Debe especificar la URL de descargas en el archivo de configuracion `autodown.conf`
Ejemplo de sintaxis:
```
# Lista de URLS a decargar
# d -- diariamentes
# s -- semanal
#d http://antivirus.uij.edu.cu/nod32/nod32.zip
d https://url/segurmatica/update.zip
d http://url/nod32/update.zip
```
* Si quiere dejar de descargar una URL simplemente comenta con #.
* Las opciones `d` o `s` es para espesificar si quiere la descarga semanal o diaria.

## Por agregar en la configiracion
Por el momento estas configuraciones estan en el script primario, mas adelnate se pasaran a esta configuracion
```
    tmp_dir="/opt/autodown/tmp" #Ruta de Descarga temporal
    target_dir="/var/www/html/ftp/Actualizacion_Antivirus" #root folder web
    config_file="/opt/autodown/autodown.conf" #Ruta de archivo de configuracion
    logs_path="/opt/autodown/autodown.log" #Ruta de logs
```