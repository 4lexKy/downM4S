[Versión 0.7.2]: #
# downM4S - Descarga automática de vídeos m4s (audio+vídeo)

Descargador de vídeos m4s. Detecta, a partir de la url base, todos los enlaces y se descargan por separado el audio y el vídeo, de ordenan y se unen en un solo .mp4. Se necesita adaptar el script a cada web.

Inspirado en la idea del proyecto [M4S-Downloader](https://github.com/alexanderbazo/M4S-Downloader)

---
## Aviso legal (Disclaimer / Descargo de responsabilidad)

Este proyecto se proporciona únicamente con fines educativos y técnicos.

**No está destinado a la descarga de contenido protegido por derechos de autor,
ni de cualquier material cuya descarga sea ilegal o no autorizada.** Solo debe
utilizarse para archivar streams provenientes de fuentes legítimas y de las que
el usuario tenga derecho de acceso (por ejemplo, contenidos descargables de
forma legal que se ofrecen en streaming sin protección DRM).

Al utilizar este software, aceptas que:

- Respetarás los términos de servicio de las plataformas y sitios web que utilices.
- Serás el único responsable del uso que hagas del programa y de las consecuencias
  que deriven de él.
- No usarás este software para distribuir, compartir o comercializar contenido
  protegido por derechos de autor sin autorización expresa del propietario.

El autor de este proyecto no se hace responsable del mal uso del mismo, ni se
beneficia de él. El software se ofrece "tal cual", sin ninguna garantía.

---
## Estado del proyecto
Funciona de forma correcta

### Ficheros
- downM4S: fichero principal del proyecto
- LICENSE: contenido de la licencia
- README.md: información del proyecto
- .gitignore: define elementos a ignorar

---
## Instalación
No requiere instalación

### Lenguaje
- Bash

### Dependencias
Sí, tiene dependencias de:
- curl (Debian/Ubuntu)
- ffmpeg (Debian/Ubuntu)

### Sistemas operativos compatibles
Probado en:
- Debian

---
## Uso
1. Descargar script
2. Satisfacer dependencias
3. Obtener URL base de .m4s (seguir los pasos a continuación)
    1. Entrar a web con el contenido a descargar
    2. Abrir Herramientas para desarrolladores (inspeccionar elemento)
    3. Seleccionar la pestaña de red
    4. Empezar ahora la reproducción (si ya se había empezado recargar página)
    5. Buscar la url + cabecera del archivo (típicamente ...url.../init-v1-a.mp4). Siendo ...url... la URLbase que necesitaremos, el resto "init-v1-a.mp4" será la cabecera
    6. Buscar el nombre de las partes (típicamente ...url.../segmento-v1-a.m4s)
3. Adaptar el script para que la cabecera (init-v1-a.mp4) y las partes (segmento-v1-a.m4s) tengan el mismo nombre exacto en la web y en el script
4. Ejecutar sin argumentos y seguir instrucciones
    1. Se pedirá el nombre del vídeo final. Intro para dejar el predeterminado.
    2. Se pedirá la URLbase, es decir, sin el nombre de la cabecera ni de los segmentos.
    3. Se pedirá por qué segmento empezar. Intro si no sabes.
    4. Se pedirá el último segmento a descargar. Intro si no sabes (los buscará automáticamente)
5. Esperar y disfrutar del vídeo.

---
## Recomendación
Para un uso mas ágil se puede crear una carpeta para script de forma que todos los que se añadan se puedan llamar desde la propia terminal como cualquier otro comando.

Esto se puede conseguir añadiendo a ~/.bashrc la línea:

```bash
    export PATH=$PATH:/ruta/a/carpeta/con/scripts
```

---
## Licencia
Este proyecto está licenciado bajo GPLv2 - consulta el archivo LICENSE para más detalles.

---
## Autor
>**Alex**
- Github: [https://github.com/4lexKy](https://github.com/4lexKy)
- Email: [alex.correu@pm.me](mailto:alex.correu@pm.me)

---
