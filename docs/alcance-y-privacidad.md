# Alcance técnico y privacidad

## Qué contiene este repositorio

Una documentación de portfolio basada en una práctica de ASIR. Los resultados se limitan a las evidencias disponibles: resolución de nombres, servicios activos, puertos locales permitidos y en escucha, handshake IMAPS y entrega local de un mensaje. No se ha ejecutado una nueva instalación con los fragmentos reconstruidos ni se ha realizado una auditoría de penetración del servidor.

Los archivos de configuración son ejemplos sin credenciales. Se mantienen los nombres ficticios, las direcciones privadas de la red de prácticas y los usuarios de prueba para que el proyecto sea comprensible.

## Gestión de certificados

El laboratorio reutilizó un certificado autofirmado y su clave privada en un único archivo PEM. Esto no acredita una cadena de confianza ni una verificación del nombre de correo. Aunque permite cifrar, un certificado autofirmado requiere que el cliente confíe explícitamente en él.

Para un sistema de producción es importante separar certificado y clave, proteger la clave con permisos mínimos, usar certificados de confianza que cubran el nombre de servicio, renovar antes de caducar y revisar los permisos y los registros. Las claves, certificados reales y secretos de sesión no forman parte del repositorio.

## Edición para publicación pública

- Se conservaron capturas relevantes de la práctica, seleccionando la evidencia más completa cuando había duplicados.
- Se excluyeron capturas de administración de Windows, hardware, interfaz física, conexiones SSH con direcciones domésticas, rutas de red externas y avisos relacionados con la creación de contraseñas.
- Se descartó íntegramente la salida extensa de OpenSSL que mostraba datos de sesión y se conservó únicamente la prueba breve.
- Se recortaron los bordes de escritorio y se ocultaron detalles de reglas administrativas, marcas temporales, identificadores de ejecución y cabeceras de correo innecesarias.
- Se generaron PNG RGB nuevos a partir de los píxeles visibles, sin metadatos EXIF, perfiles ICC, miniaturas ni capas originales. Las zonas censuradas están aplanadas dentro de la imagen, no superpuestas como objetos editables.
- No se distribuyen los documentos académicos originales, información del centro, datos personales, capturas sin editar ni historiales de terminal. Tampoco se incluyen copias de seguridad, volcados de buzones ni ficheros criptográficos.

Persisten datos no sensibles propios del laboratorio: nombres de prueba, rangos internos ficticios, rutas de configuración estándar, versión de paquetes y detalles técnicos de los servicios. Algunas capturas muestran destinos públicos de Internet utilizados para diagnóstico, no direcciones de la red doméstica.

El archivo `.gitignore` reduce el riesgo de añadir por error algunos archivos sensibles, pero no sustituye una revisión antes de cada publicación. Las configuraciones originales de una máquina real nunca deberían añadirse al repositorio sin revisar sus valores y secretos.

## Comprobaciones del paquete de publicación

En la preparación del paquete se revisaron las imágenes de los documentos de entrega y las capturas de la conversación, incluidas las descartadas. Se realizó una inspección visual de las imágenes finales, una segunda revisión con OCR y búsquedas de patrones sensibles en texto (direcciones domésticas, datos personales, direcciones MAC, rutas del equipo físico y material criptográfico). Se comprobó también que los PNG contienen únicamente los bloques estándar de imagen y que los enlaces locales de Markdown apuntan a archivos existentes.

La auditoría se limita a los archivos del paquete, no al servidor ni a su red. Los resultados técnicos proceden de la práctica original; los fragmentos de ejemplo se han contrastado con las evidencias y las referencias oficiales, pero no se han ejecutado en una nueva VM.
