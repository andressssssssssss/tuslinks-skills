# Capacidades de Tuslinks

## Elige el mecanismo

- HTML normal para enlaces a publicaciones, contacto, redes, tienda o agenda. Un ZIP reúne varias páginas y sus recursos. Consulta paginas.md y medios.md.
- One Tap propone ajustes al importar. La persona revisa destinos, permisos y disponibilidad antes de publicar. Consulta one-tap.md para campos y ejemplos.
- En la cuenta se asignan sitios existentes, claves, listas de correo, archivos privados y destinos pendientes. No inventes estos valores.
- La demo dura hasta 24 horas. No confirma que los servicios de la publicación estén conectados.

## Acciones de HTML · hasta 32 nombres en total

- private — contenido privado · a href
- receive — recepción de archivos · a href
- embed — página insertada · iframe src
- siteQr — QR del sitio · img src
- linkQr — QR del enlace · img src
- presentation — presentación · a href
- shortlink — enlace corto · a href

Las modalidades inline, floating y hidden se documentan en botones.md. Comprueba que la versión de Studio las ofrece. Para un QR o una página insertada usa el elemento indicado arriba.

## Ajustes de publicación

- slug — subdominio
- noindex — ocultar en buscadores
- pauseAt — pausa programada
- access — acceso
- welcome — bienvenida
- notice — aviso de cobro
- private — contenido privado
- notFound — página de error

## Otras decisiones

- Demo · access, comments. Los permisos del sitio publicado son independientes.
- Enlaces cortos · alias, url, access, expires, urlB, utm, tags, rules, conversions. Revisa también permisos y disponibilidad de alias.
- Medición · campañas, interacciones y conversiones. Comprueba visitas y acciones por separado. Una salida hacia una tienda no acredita un pago.
- Gestión en Tuslinks · borradores, versiones, dominios, colecciones, equipo y cupos. Busca el tema exacto en manual.md.

Ejemplo combinado. Para un curso con clips y tareas, prepara subpáginas en ZIP, adjunta los archivos privados por separado, usa receive para entregas y revisa el acceso sin sesión.
