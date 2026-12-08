# Evidencias del laboratorio

Todas las imágenes proceden de capturas reales de la sesión de trabajo o del documento de la práctica. Se han recortado y, cuando ha sido necesario, censurado mediante relleno opaco incorporado a los píxeles. No son recreaciones ni pantallas simuladas. Los espacios ocultos no representan líneas ausentes de la configuración.

## DNS y servicios previos

**01. Zona DNS:** registros A y MX incorporados, serial 3.

![Configuración DNS](images/01-dns-zona.png)

**02. Validación:** la zona devuelve OK y los dos nombres resuelven a la IP interna.

![Validación DNS](images/02-dns-validacion.png)

**03. Apache:** comprobación del hostname y del estado activo del servicio preexistente.

![Apache activo](images/03-apache-activo.png)

**23. Declaración de zona existente:** identificación de la ubicación de la zona directa de BIND9.

![Declaración de zona](images/23-bind-zona-existente.png)

## Instalación y configuración de Postfix

**04. Asistente:** selección del tipo Sitio de Internet.

![Asistente de Postfix](images/04-postfix-asistente.png)

**05. Dominio:** valor corregido del nombre de correo antes de confirmar.

![Dominio de correo](images/05-postfix-dominio.png)

**06. Parámetros generales:** origen, destinos y lista de redes de confianza restringida al bucle local. Es una captura durante la edición, no una salida de configuración efectiva.

![Configuración general de Postfix](images/06-postfix-parametros.png)

**07. Parámetros adicionales:** rutas TLS, nombre del servicio, dominio, Maildir y restricciones de relay.

![TLS y dominio en Postfix](images/07-postfix-tls.png)

**08. Estado del servicio:** reinicio y habilitación de Postfix comprobados.

![Postfix en ejecución](images/08-postfix-activo.png)

**13. Submission:** entrada de master.cf que exige TLS en el puerto 587. No contiene configuración de SASL.

![Submission](images/13-submission.png)

## Dovecot y usuarios

**09. Maildir:** sintaxis adaptada a Dovecot 2.4.

![Maildir](images/09-dovecot-maildir.png)

**10. Estado inicial:** Dovecot activo en la versión 2.4.2.

![Dovecot en ejecución](images/10-dovecot-activo.png)

**11. Usuarios:** existencia de las dos cuentas ficticias del laboratorio.

![Usuarios locales](images/11-usuarios-locales.png)

**12. Certificado:** directivas de Apache apuntando al archivo PEM del laboratorio. Son únicamente rutas, no contenido criptográfico.

![Certificado usado por Apache](images/12-apache-certificado.png)

**15. Recuperación de Dovecot:** estado activo tras corregir las rutas TLS.

![Dovecot recuperado](images/15-dovecot-recuperado.png)

## Seguridad y pruebas

**16. UFW y sockets:** reglas de correo IPv4/IPv6 y escucha de los tres puertos. Las reglas preexistentes ajenas al correo están ocultas. Las reglas visibles permiten cualquier origen; esto no acredita un cortafuegos endurecido.

![Firewall y sockets](images/16-firewall-puertos.png)

**17. IMAPS:** TLS 1.3 y saludo IMAP mediante OpenSSL. El certificado es autofirmado y no se verificó su confianza ni el nombre del servidor.

![Conexión TLS](images/17-imaps-tls.png)

**18. Entrega local:** se ejecutó el comando de envío al buzón de María y se leyó el mensaje. Se ocultaron los identificadores de mensaje y las marcas temporales. No es una prueba de autenticación SMTP ni de acceso IMAP remoto.

![Mensaje recibido](images/18-correo-local.png)

## Incidencias técnicas

**20. APT:** errores de descarga por HTTP. La IP visible corresponde al repositorio público de Ubuntu, no a la red del laboratorio ni al equipo físico.

![Error APT](images/20-apt-error.png)

**22. Conectividad:** las comprobaciones puntuales de ping y HTTP/HTTPS respondieron, aunque hubo duplicados de ping. No se determinó una causa raíz de la intermitencia.

![Pruebas de conectividad](images/22-apt-conectividad.png)

**21. Instalación:** salida de configuración de Mailutils y Postfix tras resolver el problema de descarga.

![Instalación de paquetes](images/21-apt-instalacion.png)

**14. Ruta incorrecta de Dovecot (antes de corregir):** la configuración apuntaba a un fichero inexistente. Esta captura describe la incidencia, no la configuración final.

![Ruta incorrecta](images/14-dovecot-error-ruta.png)

**19. Fallo de arranque:** systemd informa del error al reiniciar Dovecot. Se diagnosticó en el journal y se corrigió la ruta; la imagen 15 muestra la recuperación.

![Fallo de arranque](images/19-dovecot-error-arranque.png)

**24. Advertencia de Postfix:** aviso de propiedad de archivo, con ruta ya truncada en la salida original. No hay evidencia de que se haya corregido.

![Advertencia de propiedad](images/24-postfix-advertencia.png)
