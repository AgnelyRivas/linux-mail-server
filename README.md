# Servidor de correo Linux con Postfix y Dovecot

Proyecto práctico de administración de sistemas y redes realizado durante el ciclo formativo de ASIR. El objetivo fue incorporar un servicio de correo electrónico a un servidor Ubuntu que ya disponía de DNS y Apache con HTTPS, manteniendo operativos los servicios anteriores.

El resultado es un laboratorio de correo local con entrega en Maildir y acceso IMAPS cifrado. El repositorio documenta la configuración realizada, las pruebas y las incidencias resueltas. No es un servidor de correo de producción ni un sistema de correo público en Internet.

## Objetivos

- Integrar el correo en el dominio DNS interno existente.
- Configurar Postfix para aceptar y entregar correo destinado al dominio local.
- Instalar Dovecot y utilizar el mismo formato de buzón que Postfix.
- Reutilizar el certificado de pruebas de Apache y habilitar TLS.
- Crear cuentas de correo locales y controlar los puertos mediante UFW.
- Verificar la entrega de mensajes y el establecimiento de una conexión IMAPS.

## Tecnologías

| Tecnología | Función |
| --- | --- |
| Ubuntu Server 26.04 LTS | Sistema operativo de la máquina virtual |
| VirtualBox | Entorno de virtualización |
| BIND9 | Resolución de nombres y registros A/MX |
| Apache2 | Servicio HTTPS existente |
| Postfix 3.10.6 | Servicio SMTP y entrega local |
| Dovecot 2.4.2 | Servicio IMAP/IMAPS |
| Maildir | Almacenamiento de mensajes por usuario |
| GNU Mailutils y OpenSSL | Envío, lectura de correo y comprobación TLS |
| UFW y systemd | Cortafuegos y gestión de servicios |
| SSH | Administración remota de la máquina virtual |

## Arquitectura del laboratorio

Todos los servicios se alojaron en una única máquina virtual. El nombre del sistema se mantuvo sin cambios; `myhostname` identifica a Postfix, no modifica el hostname de Linux.

```mermaid
flowchart TD
    A["Cliente de la red de laboratorio"] --> B["BIND9 · DNS"]
    B --> C["Servidor Ubuntu · 172.16.0.1"]
    C --> D["Postfix · SMTP 25 / 587"]
    C --> E["Dovecot · IMAPS 993"]
    D --> F["Maildir de cada usuario"]
    E --> F
    C --> G["Apache · HTTPS 443"]
```

El diagrama es lógico: muestra servicios y dependencias, no la topología física ni recorridos de red comprobados.

| Elemento | Valor de laboratorio |
| --- | --- |
| Red interna | 172.16.0.0/24 |
| Servidor | 172.16.0.1 |
| Dominio | ejemplo.prueba |
| Servidor de correo | mail.ejemplo.prueba |
| Registro MX | Prioridad 10, mail.ejemplo.prueba. |
| Cuentas de pruebas | juan@ejemplo.prueba, maria@ejemplo.prueba |
| Buzón | ~/Maildir |

Flujo comprobado: el comando `mail` entrega un mensaje a Postfix mediante la interfaz local de envío; Postfix lo almacena en Maildir; el destinatario accede al buzón desde la terminal. La conexión IMAPS se verificó por separado con OpenSSL. No se probó el flujo completo desde un cliente remoto en esta actividad.

## Instalación y configuración

Los archivos de [config/](config/) son fragmentos de ejemplo reconstruidos a partir de la práctica. No deben copiarse sobre configuraciones completas sin revisarlas. Para reproducir el laboratorio, trabaja en una VM aislada, crea copias de seguridad locales y adapta los parámetros a tu instalación.

### 1. DNS

En la zona existente de BIND9 se añadieron estos registros:

```dns
mail IN A 172.16.0.1
@    IN MX 10 mail.ejemplo.prueba.
```

Se incrementó el serial de la zona de 2 a 3. Se validó el archivo y se reinició BIND9:

```bash
sudo named-checkzone ejemplo.prueba /etc/bind/db.ejemplo.prueba
sudo systemctl restart bind9
getent hosts ejemplo.prueba
getent hosts mail.ejemplo.prueba
hostname -f
sudo systemctl status apache2 --no-pager
```

Ambos nombres resolvieron a 172.16.0.1 y Apache aparecía activo. El registro MX está documentado y la zona pasó la validación sintáctica; no se registró una consulta MX independiente.

![Registros A y MX en la zona DNS](docs/images/01-dns-zona.png)

![Validación de BIND9 y resolución de nombres](docs/images/02-dns-validacion.png)

### 2. Postfix

Se intentó actualizar el sistema y, tras resolver una incidencia con los repositorios, se instalaron las utilidades:

```bash
sudo apt update
sudo apt install -y mailutils unzip
```

La instalación de Mailutils activó el asistente de Postfix. En una instalación nueva, si Postfix no está presente, se puede instalar explícitamente con `sudo apt install -y postfix`. Se seleccionó **Sitio de Internet** y el dominio `ejemplo.prueba`.

![Selección del tipo de configuración](docs/images/04-postfix-asistente.png)

El archivo `/etc/postfix/main.cf` se ajustó con los parámetros del dominio, los destinos de entrega y el formato de buzón:

```ini
myhostname = mail.ejemplo.prueba
mydomain = ejemplo.prueba
myorigin = $mydomain
mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain
inet_interfaces = all
home_mailbox = Maildir/
```

Se mantuvo la lista de redes de confianza limitada a las direcciones de bucle local que aparecen en la configuración. Las restricciones de relay incluyen `defer_unauth_destination`; no se realizó una prueba remota de relay.

```bash
sudo systemctl restart postfix
sudo systemctl enable postfix
sudo systemctl status postfix --no-pager
```

![Postfix activo tras el reinicio](docs/images/08-postfix-activo.png)

### 3. Dovecot y usuarios locales

```bash
sudo apt install -y dovecot-core dovecot-imapd
```

La versión instalada utiliza la sintaxis de Dovecot 2.4. En `/etc/dovecot/conf.d/10-mail.conf` se sustituyeron los ajustes de mbox por:

```ini
mail_driver = maildir
mail_home = /home/%{user | username}
mail_path = ~/Maildir
```

Esto permite que ambos servicios utilicen el mismo buzón de cada usuario. La sintaxis antigua `mail_location = maildir:~/Maildir` no es la utilizada en esta instalación.

```bash
sudo systemctl restart dovecot
sudo systemctl enable dovecot
sudo systemctl status dovecot --no-pager
sudo adduser juan
sudo adduser maria
id juan
id maria
```

Las cuentas son usuarios locales del sistema. Sus contraseñas no se guardan en el repositorio. Se deben elegir contraseñas únicas y robustas en cada instalación.

![Ajustes Maildir de Dovecot](docs/images/09-dovecot-maildir.png)

### 4. TLS y Submission

Se localizaron las directivas `SSLCertificateFile` y `SSLCertificateKeyFile` del VirtualHost HTTPS existente. En el entorno de pruebas ambas apuntaban al mismo archivo PEM combinado. No se modificó Apache.

En Postfix se utilizaron las rutas locales del certificado y la clave con:

```ini
smtpd_tls_security_level = may
smtp_tls_security_level = may
smtpd_tls_auth_only = yes
```

`may` permite TLS oportunista para SMTP: no obliga a cifrar todas las comunicaciones. `smtpd_tls_auth_only` limita SMTP AUTH a conexiones cifradas únicamente si se ha habilitado previamente SASL; no activa SASL por sí mismo.

En `/etc/postfix/master.cf` se añadió el servicio Submission:

```ini
submission inet n - y - - smtpd
  -o smtpd_tls_security_level=encrypt
```

Con ello se exige TLS en el puerto 587. La autenticación SMTP SASL no se configuró ni se probó en esta actividad.

![Submission y TLS obligatorio](docs/images/13-submission.png)

En Dovecot 2.4 se modificó `/etc/dovecot/conf.d/10-ssl.conf` empleando los parámetros `ssl_server_cert_file` y `ssl_server_key_file`, sin el prefijo de lectura de archivo de versiones anteriores. Se conservó `ssl = yes` y TLS 1.2 como versión mínima configurada.

Los ejemplos completos de los ajustes están en [Postfix](config/postfix/) y [Dovecot](config/dovecot/). Los archivos criptográficos reales **no se incluyen**.

```bash
sudo systemctl restart postfix
sudo systemctl restart dovecot
sudo systemctl status dovecot --no-pager
```

### 5. Cortafuegos

UFW ya estaba activo con política de bloqueo entrante por defecto. Se añadieron las reglas de correo sin eliminar las existentes:

```bash
sudo ufw allow 25/tcp
sudo ufw allow 587/tcp
sudo ufw allow 993/tcp
sudo ufw status verbose
sudo ss -lntp | egrep ':(25|587|993)'
```

| Puerto TCP | Servicio | Uso |
| --- | --- | --- |
| 25 | SMTP | Recepción SMTP y comunicación entre servidores |
| 587 | Submission | Envío desde clientes, con TLS obligatorio configurado |
| 993 | IMAPS | Acceso IMAP con TLS implícito |

Las reglas se abrieron a cualquier origen en la práctica. No se recomienda replicar esas reglas en una máquina expuesta a Internet. Para un laboratorio nuevo, es preferible limitar los orígenes a la subred interna, conservar el acceso administrativo necesario y revisar también las reglas IPv6 y las previas antes de aplicar cambios. No se realizó un endurecimiento completo del cortafuegos ni una prueba de acceso desde otro equipo.

![UFW activo y servicios escuchando en los tres puertos](docs/images/16-firewall-puertos.png)

## Pruebas de funcionamiento

| Prueba realizada | Resultado observado |
| --- | --- |
| Validación de zona DNS | OK, serial 3 |
| Resolución DNS | Ambos nombres apuntan a la IP interna del servidor |
| Estado de Apache | Activo como servicio existente |
| Estado de Postfix y Dovecot | Activos; Dovecot recuperado tras corregir TLS |
| UFW y sockets locales | Puertos 25, 587 y 993 permitidos y en escucha |
| Conexión IMAPS local | TLS 1.3, certificado autofirmado, saludo IMAP |
| Envío y recepción local | Mensaje recibido en el buzón de María con asunto y cuerpo correctos |

### Comprobación de IMAPS

```bash
openssl s_client -connect localhost:993 -brief
```

La salida mostró una conexión TLS 1.3 establecida, el certificado de pruebas y la respuesta de Dovecot. OpenSSL indicó que el certificado era autofirmado: se comprobó el cifrado, pero no una cadena de confianza válida ni la coincidencia del nombre `mail.ejemplo.prueba` con los SAN del certificado. Tampoco se realizó un inicio de sesión IMAP en esta prueba.

![Conexión IMAPS local con TLS 1.3](docs/images/17-imaps-tls.png)

### Entrega local de un mensaje

```bash
echo "Hola Maria" | mail -s "Prueba" maria@ejemplo.prueba
su - maria
mail -f ~/Maildir
```

En el lector de correo se seleccionó el mensaje `1` y se comprobó el asunto `Prueba` y el cuerpo `Hola Maria`. Se sale del lector con `q` y se vuelve al usuario de administración con `exit`.

![Mensaje recibido en el buzón local](docs/images/18-correo-local.png)

La captura muestra que el mensaje se originó en la sesión local de administración, no en la cuenta de Juan. Las cabeceras conservadas reflejan el remitente local; no se afirma que se probara un envío de Juan a María ni una sesión SMTP autenticada.

## Problemas encontrados y soluciones

- **Error de descarga de paquetes:** APT no conseguía descargar archivos por HTTP, aunque las pruebas puntuales de conectividad respondían. Se guardó una copia local de los repositorios, se cambiaron las URL a HTTPS y se repitió la instalación, que pudo finalizar. La actualización completa mediante `apt upgrade` quedó pendiente; no se determinó una causa raíz definitiva.
- **Pérdida de conexión SSH:** al cambiar las direcciones asignadas por DHCP fue necesario identificar la dirección vigente desde la consola de la VM y recuperar la conexión. No fue necesario reinstalar SSH. Se omiten las direcciones y la configuración de acceso del equipo físico.
- **Configuración de Maildir:** el archivo de Dovecot utilizaba mbox y la guía inicial contenía parámetros de una versión anterior. Se adaptaron los ajustes a Dovecot 2.4.
- **Error de inicio de Dovecot tras TLS:** con `doveconf -n` y `journalctl -u dovecot -n 15 --no-pager` se identificó un archivo inexistente. Se corrigieron las rutas para apuntar al PEM que utilizaba Apache. El servicio volvió a arrancar y se comprobó después la conexión IMAPS.
- **Advertencia de propiedad en Postfix:** durante un arranque se mostró una advertencia de archivo no perteneciente a root, con ruta truncada. El servicio arrancó, pero no consta una corrección ni una inspección del archivo exacto. No se considera resuelta.

## Límites y mejoras de seguridad

Esta implementación es para una red de prácticas, no para correo público. Quedan fuera del alcance de estas evidencias:

- Autenticación SMTP mediante Dovecot SASL y rechazo de relay no autorizado comprobado desde otro cliente.
- Pruebas de STARTTLS en el puerto 587, login IMAPS y conectividad desde un cliente remoto.
- Webmail Roundcube (actividad independiente) y entrega hacia/desde dominios externos.
- Actualización completa y revisión de permisos de los archivos advertidos.
- En producción: claves separadas y con permisos mínimos, certificados de confianza cuyo SAN cubra el nombre de correo, renovación planificada, TLS obligatorio donde corresponda, reglas de acceso restringidas y, para correo público, DNS público, SPF, DKIM y DMARC.

Para comprobar en un futuro la configuración efectiva, puede utilizarse `sudo postfix check`, `sudo postconf -n`, `sudo doveconf -n` y una consulta `dig @172.16.0.1 ejemplo.prueba MX`. Son comprobaciones recomendadas adicionales; no se presentan como resultados registrados.

## Competencias adquiridas

- Administración de servicios Linux con systemd y APT.
- Integración de DNS, SMTP e IMAP en un entorno con servicios existentes.
- Configuración de dominios, destinos locales, usuarios y almacenamiento Maildir.
- Uso de TLS, interpretación de certificados y control de puertos.
- Diagnóstico de incidencias a partir de errores de configuración, salida de comandos y registros del sistema.
- Documentación de evidencias técnicas y diferenciación entre pruebas realizadas y mejoras pendientes.

## Capturas y configuración

- [Galería de evidencias comentadas](docs/evidencias.md): capturas originales de la práctica, recortadas y con censura irreversible cuando ha sido necesario.
- [Configuraciones de ejemplo](config/README.md): fragmentos BIND9, Postfix y Dovecot.
- [Notas de alcance y privacidad](docs/alcance-y-privacidad.md): criterios de publicación.

## Referencias técnicas

- [Postfix: TLS Support](https://www.postfix.org/TLS_README.html)
- [Dovecot 2.4.2: Mail Location](https://doc.dovecot.org/2.4.2/core/config/mail_location.html)
- [Dovecot 2.4: Quick Configuration](https://doc.dovecot.org/2.4.1/core/config/quick.html)
- [Integración Postfix y Dovecot SASL](https://doc.dovecot.org/2.4.0/howto/sasl/postfix.html) (mejora pendiente, no configuración realizada).
