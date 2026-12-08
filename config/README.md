# Configuración de ejemplo

Los archivos son fragmentos descriptivos reconstruidos a partir de la configuración y las capturas del laboratorio. No son copias completas de los archivos del sistema ni un instalador automático. Se han omitido datos no necesarios y no hay secretos.

- `bind/`: declaración de zona directa y registros; la dirección 172.16.0.1 corresponde a la red de prácticas. Conserva los registros existentes y aumenta el serial al modificar la zona.
- `postfix/`: parámetros de dominio, entrega local en Maildir y TLS; fragmento de Submission.
- `dovecot/`: almacenamiento en Maildir y TLS para la sintaxis 2.4.

Antes de editar un servidor, crea copias de seguridad **fuera del repositorio**. Integra cada fragmento únicamente en el archivo correspondiente de la VM, sin duplicar ajustes. Adapta las rutas del certificado y la clave a archivos existentes, restringe la clave a los servicios que la necesiten y valida antes de reiniciar. No copies los fragmentos completos sobre los archivos del paquete.

No se incluye la clave privada, el certificado real, las contraseñas, los buzones ni las reglas de gestión remota. La configuración histórica de TLS permitía TLS oportunista en SMTP y lo exigía en Submission; no habilitaba por sí sola SASL. Consulta el README principal para el alcance y las mejoras pendientes.
