# Mis sitios y subpáginas HTML

**Primero decide el acceso.** Si falta el alcance de la contraseña, pregunta qué debe quedar abierto. Consulta accesos.md antes de agrupar las páginas.

- **Todo el sitio con clave.** Un ZIP web sin cifrar. Propón `publication.access` en la portada.
- **Solo la lección con clave.** Portada pública con `publication.private.access` y una acción `private`. Entrega la lección y sus recursos aparte. El titular los adjunta en One Tap y crea la clave en Tuslinks.

## Elige la estructura

- «Una web con mis sitios». Si son publicaciones independientes, crea una portada con nombre, descripción y enlace HTTPS por sitio. Usa las URL públicas confirmadas. No enlaces a las pantallas privadas de Studio. Respeta cada acceso y no copies páginas sin autorización.
- «Quiero un solo HTML». Usa secciones con identificadores y enlaces como `<a href="#clases">Clases</a>`. Una sección comparte los permisos del documento.
- «Quiero páginas internas». Genera archivos HTML separados con navegación de ida y vuelta. Entrega la carpeta como sitio web o ZIP. Los archivos comparten el acceso de la publicación.
- «Quiero otro sitio dentro». Para otra publicación abierta de la cuenta, comprueba que Studio ofrece la acción embed. Usa un nombre en actions y un iframe con src relativo a _tl. El titular elige el destino. Evita ciclos y ofrece un enlace normal si no está disponible.

## Ejemplo de un ZIP con el mismo acceso para todas las páginas

```text
index.html
curso/leccion.html
assets/sitio.css
assets/clase.mp4
```

En index.html incluye el enlace de entrada.

```html
<a href="./curso/leccion.html">Ver la clase</a>
```

En curso/leccion.html ajusta las rutas un nivel. Coloca la hoja de estilo en head y el resto en body.

```html
<link rel="stylesheet" href="../assets/sitio.css">
<a href="../index.html">Inicio</a>
<video controls playsinline preload="metadata" src="../assets/clase.mp4"></video>
```

Para un botón de entrega declarado en la portada como `"entrega":{"kind":"receive"}`, usa `<a href="../_tl/entrega">Enviar tarea</a>` en la lección. No repitas el bloque de configuración en las subpáginas.

## Antes de entregar

1. Genera HTML UTF-8 con título, idioma y viewport. Comprueba cada ruta respetando mayúsculas, incluidos los enlaces de regreso. Incluye los recursos que uses.
2. Entrega la web compilada en un ZIP estándar sin cifrar. Usa index.html como portada. Si subes una carpeta, elige «Sitio web». Consulta los límites vigentes en crear.md.
3. Deja fuera del paquete público el material privado. Para un permiso distinto, usa el área privada o una publicación independiente. Ocultar el enlace no protege un archivo del ZIP.
4. Abre la portada, entra en cada subpágina y vuelve en móvil y escritorio. Prueba aparte las conexiones después de autorizarlas.
