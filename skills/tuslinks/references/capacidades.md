# Capacidades de Tuslinks

## Recomienda según la intención antes de generar

Elige el objetivo principal. Ofrece como máximo una mejora en lenguaje cotidiano. No repitas la oferta si la persona la rechaza. Si pide generar sin preguntas, respeta esa decisión. No actives seguimiento, recepción ni publicación por tu cuenta.

| Necesidad | Propuesta One Tap | Alternativa y límite |
| --- | --- | --- |
| Reservas o ventas externas | shortlink para medir aperturas del botón principal | Enlace directo sin cupo de enlace externo. Las aperturas no certifican reservas ni ventas. |
| Video o catálogo para mostrar en un cartel | linkQr asociado al shortlink del recurso | Enlace HTTPS normal. El QR no habilita reproducción incrustada. |
| Compartir la portada en papel | siteQr para abrir la publicación | Compartir la URL. El QR se completa al publicar. |
| Recibir tareas o archivos | receive para recibirlos desde la página | Usar el canal existente. Requiere autorización. El enlace directo de recepción funciona aparte del acceso al sitio. |
| Una clave para todo el sitio | `publication.access` con `password` en la portada | Un ZIP sin cifrar. La clave se crea en Tuslinks. Consulta accesos.md. |
| Solo una lección con clave | `publication.private.access` con `password` y botón `private` | Portada pública y material aparte. Al publicar hay que adjuntarlo y crear la clave. Consulta accesos.md. |
| Acción que debe acompañar el desplazamiento | Botón flotante si admite mode | Mantener integrado. Ocultarlo no protege el destino. Consulta botones.md. |

Ejemplo para una agenda. «Puedo medir cuántas personas abren la agenda con un enlace corto. Usa un cupo y no confirma citas. ¿Lo prefieres o dejamos el enlace directo?»

Si acepta, revisa disponibilidad, permisos y medición cuando corresponda. Declara solo la acción elegida y conecta el botón según one-tap.md. Explica qué revisar al importar y cómo volver al enlace original. Si falta un permiso esencial, conserva la alternativa operativa y señala lo pendiente.

## Elige el mecanismo

- HTML normal para enlaces a publicaciones, contacto, redes, tienda o agenda. Un ZIP reúne páginas con el mismo acceso. Consulta paginas.md y medios.md.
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

Cada nombre cuenta una vez en todo el sitio, aunque varios botones lo usen. El botón `private` ocupa un nombre. Los permisos de `publication` van aparte. Los cupos de enlaces se comprueban al publicar.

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
