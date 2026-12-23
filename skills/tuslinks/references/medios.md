# Videos y servicios externos

## Qué entregar según el pedido

| Pedido | Solución predeterminada | Comprobación |
| --- | --- | --- |
| Video propio dentro de la web | MP4 o WebM local en el ZIP con controles | Reproducir, pausar, buscar y probar subtítulos en móvil |
| YouTube o Vimeo | Enlace HTTPS al video público concreto | Abrir como visitante y comprobar restricciones del proveedor |
| Tienda, reservas o cobro | Enlace al producto, agenda o pago autorizado | Comprobar el destino exacto sin comprar ni reservar |
| Abrir WhatsApp | Enlace wa.me con número internacional confirmado | Revisar destinatario sin enviar mensajes |
| Interacción local | JavaScript propio y CSS empaquetados | Probar en Studio con código de confianza y en la publicación |

## Video local

Incluye el archivo y, si existen, los subtítulos. Ajusta la ruta si la página está en otra carpeta. Ofrece una transcripción cuando corresponda.

```html
<video controls playsinline preload="metadata" style="width:100%">
  <source src="./assets/clase.mp4" type="video/mp4">
  <track kind="captions" srclang="es" label="Español" src="./assets/clase.vtt">
</video>
```

## YouTube y Vimeo

La publicación estándar restringe los marcos externos, las llamadas de red y los scripts remotos. Una excepción del laboratorio no garantiza esa capacidad en otra publicación. Para un video alojado fuera, sustituye el marcador por la dirección pública autorizada antes de entregar.

```html
<a href="URL_PUBLICA_VERIFICADA">Ver la clase en YouTube</a>
```

Solo si el entorno acepta ese proveedor y el propietario permite la inserción, comprueba el reproductor en el dominio final. YouTube usa `https://www.youtube.com/embed/VIDEO_ID`. En Vimeo copia el código de inserción del propietario y respeta las restricciones de dominio. Conserva un enlace directo visible. La acción embed de Tuslinks sirve para otra publicación de la cuenta.

[Reproductor de YouTube](https://developers.google.com/youtube/player_parameters) · [Inserción de Vimeo](https://help.vimeo.com/hc/en-us/articles/12426259908881-How-to-embed-my-video)

## Conexiones y pruebas

- No dependas de bibliotecas por CDN, formularios remotos o fetch externo en la publicación estándar. Empaqueta recursos permitidos o enlaza al servicio. Mantén las credenciales fuera del HTML.
- Distingue abrir un proveedor de completar una transacción. Si faltan URL, solicita solo los destinos necesarios. No inventes disponibilidad ni confirmaciones.
- Explorar sitio permite navegar. Si se necesita ejecutar código, usa Probar JavaScript o Probar navegación con archivos de confianza. Prueba cada destino como visitante y comunica las limitaciones.
