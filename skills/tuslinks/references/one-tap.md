# One Tap desde HTML

**Si pide contraseña.** Todas las páginas y los recursos de un mismo ZIP comparten el acceso. Para una portada pública y una lección con clave, entrega la lección y sus recursos aparte. Consulta accesos.md para ver los dos ejemplos antes de escribir el HTML.

1. Decide qué requiere Tuslinks. Conserva enlaces HTTPS normales si ya resuelven la tarea.
2. Declara un único bloque de configuración en la portada. Ejemplo mínimo de recepción.

```html
<script id="tuslinks-config" type="application/json">{"version":1,"actions":{"entrega":{"kind":"receive"}}}</script>
<a href="./_tl/entrega">Enviar tarea</a>
```

El script va en head y el enlace en body. Antes de publicar confirma que el titular quiere abrir la recepción. Quien tenga el enlace directo de recepción puede enviar archivos aunque el sitio tenga contraseña. Ocultar el botón no cierra la recepción. Prueba solo con un archivo ficticio autorizado.
3. Para el listado rápido consulta capacidades.md. Para cambiar la presentación consulta botones.md. Para separar alumnos y materiales consulta accesos.md.

## Cómo preparar las funciones de Tuslinks

Elige solo lo necesario. Si basta un enlace público, usa el destino directo. Si necesita un botón que Tuslinks conecte al publicar, genera tú las propuestas. No pidas al usuario que escriba JSON, cree antes los alias o vuelva al chat para pegarlos. La persona revisa las decisiones en Tuslinks. Antes de depender de la publicación aclara si dispone de cupo, si es titular y si tiene habilitados los servicios necesarios.

Si no puedes publicar, identifica el aviso y explica solo la opción que corresponda. No retires ni sustituyas otra publicación para resolverlo sin la decisión expresa del titular.

Antes de preparar una publicación nueva, comprueba si tienes un cupo libre y espacio para reservar una dirección. «Sin cupos» o «Cupos ocupados» se refiere a los sitios activos. Pausar uno libera un cupo y deja de mostrarlo, pero conserva su dirección. Puedes mantener tu borrador y compartir una demo.

Si ves «Sin direcciones» en Mis sitios, pulsa el aviso. Aunque tengas cupo libre, falta espacio para otra dirección. Si deseas retirar una publicación pausada, selecciónala y pulsa «Revisar retiro». Si no aparece esa lista, revisa «Gestionar» → «Retirar publicación». Retirarla cierra también su demo. Los enlaces y QR antiguos pueden abrir otra página si reutilizas su dirección. Si necesitas conservarlos, cancela.

Si llegaste al límite de direcciones nuevas en 24 horas, abre «Mis direcciones recientes» y elige una anterior disponible para ese sitio o espera hasta la hora indicada. Este límite es distinto del número de sitios activos.

### Formato que lee Tuslinks

En la portada elegida, dentro de head, incluye un solo bloque como el siguiente. Es JSON estricto, sin comentarios ni claves repetidas. Omite secciones vacías, opciones descartadas y campos desconocidos. Quien tenga acceso a la página podrá leer todo su HTML, incluidos enlaces y etiquetas. No incrustes secretos, correos de alumnos, comprobantes, material restringido ni identificadores de cuenta. Para texto dinámico escapa < como \u003c dentro del JSON.

Ejemplo parcial de academia con publicación, medición, correo y alias solicitado. Va antes del cierre de head, que ya incluye el ejemplo. Usa mail solo si «Correos autorizados» está disponible. Si falta, propone password únicamente si el titular acepta una clave compartida. Sustituye los destinos de muestra por los confirmados, adapta los textos y elimina todo lo que no se pidió. Nunca entregues dominios de ejemplo.

```html
<script type="application/json" id="tuslinks-config">
{
  "version": 1,
  "demo": {
    "access": "password",
    "comments": true
  },
  "publication": {
    "private": {
      "access": "mail"
    }
  },
  "actions": {
    "reservar": {
      "kind": "shortlink",
      "url": "https://agenda.example.org/clase",
      "alias": "clase-de-grabado"
    },
    "material": {
      "kind": "private"
    }
  },
  "campaigns": [
    {
      "name": "Boletín",
      "source": "correo",
      "medium": "email"
    }
  ]
}
</script>
</head><body>
<a href="./_tl/reservar">reservar</a>
<a href="./_tl/material">material</a>
<button type="button" data-tl-event="goal1" onclick="document.getElementById('horario').hidden=false">Ver horario</button>
<p id="horario" hidden>Sábados por la mañana</p>
<script defer src="./_tl.events" referrerpolicy="no-referrer"></script>
```

### Qué se puede proponer

- demo acepta solo {"access":"password","comments":true} o un subconjunto. La persona confirma en «Compartir demo». La clave se crea en el formulario (15 a 256 caracteres). La demo y el sitio tienen accesos independientes.

publication es un objeto opcional. Se conservan los ajustes existentes. No deduzcas que quitar un campo abre un sitio protegido.
- slug — 2 a 48 letras minúsculas ASCII, cifras y guiones interiores. Evita el inicio xn--, el final -dev y los nombres reservados (enlace, www, empleados, admin, app, api, assets, cdn, studio, login, control, auth, accounts, dev, development, test, demo, staging, local, preview, mail, soporte, ayuda, status, beta, static, acceso, panel, clientes, sitios, pagos, legal, equipo, support, tuslinks, intranet, billing, payments, dashboard, secure, security, autodiscover, smtp, imap, pop, ftp, webmail, mx, ns1, ns2, domains, dominios, blog, docs, cloudflare, www2, sandbox). Si tienes dudas omite slug y deja que el titular elija en Tuslinks.
- noindex — solo true. No limita el acceso.
- pauseAt — fecha futura AAAA-MM-DDTHH:mm de Colombia. No usar zona ni segundos.
- access — password, mail, capture. password protege con clave, mail restringe a una lista, capture admite a cualquiera que verifique su correo. Omitir para una portada pública nueva.
- welcome — solo junto con access. Hasta 32768 bytes UTF-8 del objeto JSON completo. Ejemplo {"title":"Entrada al taller","theme":"sky"}. Admite title, body, url HTTPS pública, logo PNG estático de hasta 660 × 240 px en base64 sin prefijo, logoAlt solo con logo y theme (lime, sky, rose, sand), font (sans, serif, mono), spacing (normal, compact, roomy), align (left, center).
- notice — por ejemplo {"kind":"link","target":"https://pago.example.org/clase","label":"Pagar clase"} o kind whatsapp con target de signo + y 8 a 15 dígitos internacionales sin cero inicial. label es obligatorio, sin < ni > y de hasta 48 unidades UTF-16. Revisar «Usar aviso». Nunca abre el curso.
- private — objeto con access (password, mail). Opcional bar con label visible de hasta 48 unidades UTF-16 y position (right, left, header). Activar la barra aparte si se necesita. Evita duplicar el acceso del HTML.
- notFound — ruta relativa de una página HTML existente del paquete. Comprobar la selección en Studio.

actions admite de 1 a 32 nombres de 1 a 48 caracteres, letras minúsculas ASCII, cifras y guiones interiores. Cada valor lleva kind y solo los campos indicados. Debe haber al menos una referencia literal por nombre. Usa ./_tl/nombre en la raíz y ../_tl/nombre desde una subcarpeta. Respeta la profundidad. Sin parámetros, fragmentos, download, archivos en conflicto, rutas absolutas ni base que las desvíe. Un mismo nombre puede repetirse en varias páginas.

- private → a href. Área única. Entrega el material separado y adjúntalo al publicar con clave o lista propia.
- receive → a href. Recepción única. Confirmar su apertura y comprobar el archivo recibido. No guarda fichas de contacto.
- embed → iframe src. El titular elige otra publicación abierta de su cuenta. Evitar ciclos y srcdoc.
- siteQr → img src. QR de esta publicación. Un impreso anterior conserva la dirección que codificaba.
- linkQr → img src · link. link debe ser el nombre de un shortlink o presentation del mismo bloque. Incluye también el enlace en la página.
- presentation → a href · alias. Presentación de este sitio abierto. Se elige o crea el alias al publicar.
- shortlink → a href · alias, url, access, expires, urlB, utm, tags, rules, conversions. Sin url apunta a este sitio. Para otro servicio usa su URL pública HTTPS exacta en url. Para otra página de tuslinks.co o sus subdominios usa un enlace HTML normal con la dirección publicada.

Alias opcional de 3 a 48 caracteres, minúsculas ASCII, cifras o guiones interiores. Si Tuslinks debe generarlo, omite alias. Enlaces requiere medición. access (password, mail) protege el alias, nunca la URL externa que aparece en el HTML. expires usa la misma hora que pauseAt. urlB requiere otro destino externo. utm admite source, medium, campaign, term, content. Cada valor de utm o etiqueta admite hasta 100 caracteres sin controles. tags es una lista de hasta 12 textos no vacíos y sin comas. Para una localidad como Bogotá, Colombia usa una sola etiqueta «Bogotá Colombia». Omitir tl_click en las direcciones. Solo con url base HTTPS externa puedes incluir rules, hasta 8 reglas ordenadas con URL externa y sin repetir el par kind y value. Ejemplo {"kind":"device","value":"mobile","url":"https://agenda.example.org/movil"}. Dispositivos mobile, tablet, desktop o kind country con código de país de dos mayúsculas. Se aplica la primera coincidencia.

### Medición opcional

Para el enlace de entrada a la portada, genera "campaigns":[{"name":"Boletín","source":"correo","medium":"email"}]. Cada objeto acepta exclusivamente name, source, medium, term, content. El identificador lo crea Tuslinks. No agregues campaign, utm, url, alias ni id en campaigns. El campo campaign solo pertenece a utm de un enlace de salida. Usa de 1 a 32 objetos distintos, hasta 100 caracteres por valor. Solo name es obligatorio. En «Medición», pulsa «Crear y copiar» junto al canal que vas a usar. Solo se reutiliza el enlace si hay una única coincidencia y sigue activa. Si falla la conexión, vuelve a intentarlo sin publicar de nuevo. En Mis sitios → Gestionar → Campañas puedes consultar las visitas. Si hay varias coincidencias, elige el enlace activo que quieres compartir. Si la medición está detenida, crea otra con un nombre distinto.

Si pidió interacciones, incluye una sola vez por página <script defer src="./_tl.events" referrerpolicy="no-referrer"></script> sin cambiar la ruta relativa, también en subcarpetas. Marca el control real con data-tl-event="goal1". Valores admitidos lead, sale, signup, booking, contact, download, goal1, goal2, goal3, goal4, goal5. Excluye zonas sensibles con data-tl-private. Comprueba el clic en el sitio publicado interactivo y en Analítica → Comportamiento → Eventos del creador.

La exclusión de medición no restringe el acceso al contenido. Si tu aplicación confirma un resultado, puede emitir window.dispatchEvent(new CustomEvent("tl:event", {detail: "signup"})) en vez de contar un clic. No lo emitas para acciones privadas. Un evento global no identifica el control de origen.

Solo en shortlink externo y si el titular lo acepta, conversions admite true. Confirma antes que cada destino puede conservar tl_click y ejecutar el código de Medición al completar la acción. Requiere permiso al crear el alias. Eventos lead, sale, signup, booking, contact. Una señal por salida durante 24 horas. Si no se puede instalar, omite el campo y explica que habrá aperturas y salidas. Ninguna señal prueba el pago.

### Del archivo a la visita

Solo si Studio ofrece «Mostrar botón», consulta la guía de laboratorio references/botones.md para elegir Integrado, Flotante u Oculto en avisos y enlaces. Ocultar conserva el destino. Puedes descargar la guía dentro del ZIP de Tuslinks.

Un solo dato inválido puede descartar toda su sección, incluso otras conexiones de actions o la protección propuesta en publication. Revisa cada sección completa y confirma siempre los permisos en Tuslinks. Antes de entregar, vuelve a leer el bloque del archivo final y compara cada clave con la lista de su sección y su tipo. Comprueba que cada conexión tenga una ruta literal del tipo correcto, preferiblemente en la misma pestaña, y que ningún documento privado esté dentro del paquete público. Si puedes ejecutar comprobaciones, valida las listas de campos y el JSON, además de la sintaxis del HTML. Corrige lo que falle en el archivo y vuelve a probar.

1. Prueba el borrador. La demo no resuelve las rutas _tl/ ni crea alias. Si el objetivo es solo una demo, usa enlaces directos en su lugar. En la demo busca el dominio o «Enlaces» de la cabecera para abrir un destino externo. No ofrezcas material privado en la demo pública.

2. Para conectar recursos nuevos, el titular revisa «Publicar» y los accesos. Abre cada función por su nombre para revisar el destino. Para una dirección corta elige «Crear en Enlaces al publicar» o reutiliza un enlace compatible. Si el alias está ocupado, cámbialo o deja que Tuslinks lo genere. Si eliges «Publicar sin conectar», ese botón quedará sin destino. Revisa los adjuntos y confirma «Publicar sitio» o «Publicar cambios». Obtén las direcciones definitivas en Enlaces. Comprueba cada una después de publicar. Si algo no coincide, conserva el borrador. Corrige la propuesta en Studio → Código y archivos o pide al asistente un archivo corregido. Guarda otra versión y revisa la demo o la publicación antes de actualizarla.

3. Para retirar accesos individuales a un curso de pago, usa `publication.private.access` con `mail` si hay correo disponible. En `actions` declara el botón con `kind` igual a `private`, sin `access`. Empieza con el correo del titular en el formulario si aún no hay alumnos. Si el acceso por correo está habilitado y has comprobado el pago en tu proveedor, abre Mis sitios → Contenido privado → Quién puede entrar → Correos autorizados. Añade el correo del alumno sin quitar los anteriores y pulsa «Guardar cambios». Para retirar un acceso, quita solo ese correo. Si es el único de la lista, sustitúyelo por uno que controles tú. Una lista vacía se rechaza y el permiso anterior sigue vigente. Pulsa «Guardar cambios», espera la confirmación y vuelve a abrir la lista para comprobarla. Al guardar un cambio se cierran las sesiones anteriores. Comprueba que el alumno retirado ya no pueda entrar. Verifica el rechazo antes del alta, la entrada autorizada y la retirada. Si necesita gestionar alumnos dentro de la web, valora una plataforma de cursos.
