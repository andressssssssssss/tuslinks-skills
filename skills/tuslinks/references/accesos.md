# ¿La contraseña protege todo el sitio o solo una página?

Si falta el alcance, pregunta y espera. Si ya está claro, usa directamente A o B. Todas las páginas y los recursos de un mismo ZIP comparten el acceso. Para una portada pública y una lección con clave, entrega la lección y sus recursos aparte.

One Tap lee la propuesta de acceso del HTML de portada. Subir un ZIP por sí solo no activa ninguna contraseña. El titular crea la clave de 15 a 256 caracteres en Tuslinks y confirma la publicación. Nunca pidas la clave en el chat ni la escribas en los archivos.

En «Mis sitios» → «Nuevo sitio», elige el archivo y pulsa «Revisar publicación» si está disponible. Si ya tienes el borrador, elige «Publicar». Sin cupo, conserva el borrador.

## A. Portada y lección con la misma clave

Entrega un ZIP sin cifrar con `index.html`, `curso/leccion.html` y los recursos comunes. La clave se exige al visitar la publicación. En la lección incluye `<a href="../index.html">Volver a la portada</a>`.

En `index.html`, usa `publication.access`. Este fragmento empieza dentro de `head` e incluye el inicio de `body`.

```html
<script type="application/json" id="tuslinks-config">
{
  "version": 1,
  "publication": {
    "access": "password"
  }
}
</script>
</head><body>
<a href="./curso/leccion.html">Ver la lección</a>
```

Para todo el sitio, en «Publicar» pulsa «Continuar» o abre «Acceso al sitio» si aparece «Contraseña · Por completar». Comprueba «Con contraseña», escribe la clave en «Contraseña del enlace» y pulsa «Confirmar acceso y seguir» cuando aparezca.

## B. Portada pública y solo la lección con clave

Entrega dos archivos para subir por separado. La portada es `index.html` o un ZIP público. La lección es `leccion.html` autónomo o un segundo ZIP web con su propio `index.html` y sus recursos. No copies el material privado al paquete público, ni oculto con JavaScript.

En la portada nueva omite `publication.access`. Usa `publication.private.access` para proponer el permiso y una acción `private` para conectar el botón. Tuslinks reconoce la declaración y la ruta del botón. El nombre del archivo no define el permiso. El titular debe adjuntar la lección. El fragmento empieza dentro de `head`.

```html
<script type="application/json" id="tuslinks-config">
{
  "version": 1,
  "publication": {
    "private": {
      "access": "password"
    }
  },
  "actions": {
    "aula": {
      "kind": "private"
    }
  }
}
</script>
</head><body>
<a href="./_tl/aula">Entrar al aula privada</a>
```

Para la lección con clave, en «Publicar» abre la función por su nombre o pulsa «Continuar» si es la única decisión pendiente. Elige «Añadir contenido privado» y adjunta la lección en «Elegir archivos». En «Quién puede entrar», comprueba «Tu HTML propone acceso con contraseña». Introduce la clave en «Contraseña del contenido» y pulsa «Guardar y seguir» o «Guardar y volver». Si ya existe un área privada, revisa su contenido y permiso antes de reutilizarla. Cada publicación admite una sola área.

## Antes de darlo por listo

- Combina lo elegido en un único `tuslinks-config` en la portada. Se admiten hasta 32 nombres en `actions` en toda la web. En A puedes usar los 32. En B, `aula` ocupa uno y quedan 31. Los ajustes de `publication` van aparte.

- Reutiliza el mismo nombre en los botones con el mismo destino. Superar el límite descarta toda la sección de acciones. Varias acciones privadas comparten el mismo material y permiso.

- Una conexión sugerida sigue pendiente de confirmación. Revisa los cupos de enlaces por separado. Si la función se desactiva, el botón puede quedar sin destino. Si falta la propuesta, detén la publicación y revisa el archivo y el permiso en Tuslinks.

- Si también piden entregar tareas, usa `receive` para recibir archivos. Quien tenga el enlace directo de recepción puede enviar archivos aunque el sitio tenga contraseña. Ocultar el botón no cierra la recepción.

- La demo tiene su propio acceso. Si solo creaste un borrador, indica qué reconoció One Tap y qué falta. No anuncies que ya está protegido.

- Con autorización, revisa los accesos y pulsa «Publicar sitio». Después, prueba sin sesión y con acceso autorizado. En A, ambas direcciones deben pedir clave al abrirlas sin sesión. En B, la portada debe abrir libremente y la lección debe exigir la clave, incluso por su dirección directa.

### ¿Cómo vendo un curso y protejo los archivos con otra contraseña?

Un cupo permite tener una portada pública con un aula privada, o un aula con clave A y materiales con clave B. Si necesitas los tres niveles en Tuslinks (portada pública, aula con A y materiales con B), usa dos publicaciones. Cada una necesita una dirección y admite una sola área privada con permiso propio.

Comprueba tus cupos, direcciones y espacio. Una cuenta nueva no incluye publicación permanente. Mientras veas «Próximamente» no puedes contratar. Puedes guardar un borrador y revisar el diseño con una demo temporal. La entrega privada requiere una publicación.

Un cupo con dos claves. En Mis sitios → Publicar → Acceso al sitio elige «Con contraseña» para el aula. Crea la clave A. Usa frases distintas de 15 a 256 caracteres para A y B. Mantén los materiales fuera del paquete de las clases.

Si el HTML incluye un botón de acceso privado de Tuslinks, abre la función por su nombre y elige «Añadir contenido privado». Si ya hay materiales, elige «Usar el contenido protegido actual» y revisa su permiso en Mis sitios → Contenido privado. Deja «Botón en tu página» en «Oculto» para evitar duplicarlo.

Si el aula carece de ese botón, publícala primero con A. Como titular abre Mis sitios → Añadir contenido privado. En «Botón en tu página» cambia «Oculto» por una posición visible, por ejemplo «Encabezado».

Para ocho PDF en un ZIP sin portada, descomprímelo en tu dispositivo. Usa «Elegir archivos» y selecciona los ocho juntos o «Elegir carpeta» → «Colección». Revisa los nombres y los archivos ocultos. Si prefieres una web de materiales con portada HTML, usa «Elegir carpeta» → «Sitio web» o un ZIP web.

Para el material nuevo introduce una contraseña B distinta. Pulsa «Proteger contenido» si abriste el área desde Mis sitios. Si lo adjuntaste al publicar, revisa ambos permisos y pulsa «Publicar sitio» o «Publicar cambios».

Dos cupos con tres niveles en Tuslinks. Copia la dirección del aula publicada. En la portada del segundo sitio, úsala en un enlace HTML normal llamado «Entrar al curso». Publica esa portada abierta. Una acción shortlink sin URL abre el propio sitio y «URL externa» excluye tuslinks.co y sus subdominios. Prueba el acceso desde la portada y por enlace directo. Para una portada pública y dos aulas con materiales privados independientes, reserva tres cupos.

Un cupo y portada pública. Si clases y materiales pueden compartir un solo permiso, deja abierta la presentación y súbelos juntos en «Añadir contenido privado». Todos los autorizados verán el mismo material.

Otra opción con dos cupos, si quieres gestionar los archivos por separado, es poner el curso en el área privada de la portada pública (clave A). En Mis sitios → Nuevo sitio → Crear colección añade los archivos o la carpeta. Publica la colección con la clave B y enlázala desde el curso. Compartir el enlace de un archivo no impide que quien tenga permiso vea los demás.

En la portada, conecta «Comprar» con el proveedor externo o usa «Aviso de cobro». Comprueba el pago en el proveedor antes de dar acceso. Tuslinks no desbloquea el curso automáticamente. Introduce las claves solo en Tuslinks y compártelas por otro canal.

Son permisos independientes. Con la dirección del material y B se puede entrar directamente, aunque se haya perdido el acceso al aula. Protege el destino original incluso si usas un enlace corto. Sin sesión previa, prueba que A abre el aula y falla en el material, que B abre el material y que retirar un permiso conserva el otro.

Para dar de baja a un alumno, revisa los dos accesos. Usa «Correos autorizados» en cada uno solo si aparece y compruebas que llegan los códigos. Si compartes claves, tendrás que cambiar las afectadas y dar las nuevas a quienes conservan el acceso. Para exigir matrícula vigente en cada visita, usa un servicio que la compruebe.
