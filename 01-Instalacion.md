Insltaccion de autodown puede ser de forma manual o automatica

# Instalar de forma automatica

```
wget https://raw.githubusercontent.com/AnonymousWebHacker/autodown/main/autodown_installer -O /tmp/autodown_installer.sh && sudo sh /tmp/autodown_installer.sh
```
Simplemente modifique su configuracion y corra el servicio.

# Instalar de forma manual?
Descargue los fichero a la ruta `/opt/autodown`
```
cd /opt/
git clone https://github.com/AnonymousWebHacker/autodown.git
cd /opt/autodown
```

## Correr como servicio
Luego de editar su configuracion ejecute el servicio.
Tiene que copiar autdown.service para `/etc/systemd/system/autodown.service`
```
cp autodown.service /etc/systemd/system/autodown.service
```
## Comando de servicio
Habilitar/Correr/Parar el servicio primera vez
```
systemctl enable autodown
systemctl start autodown
systemctl stop autodown
```