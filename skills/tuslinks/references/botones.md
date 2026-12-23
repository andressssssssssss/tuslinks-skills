# Botones de One Tap en HTML

Lee esta referencia solo si el usuario quiere integrar, fijar u ocultar botones. La opción está en pruebas en el laboratorio. Antes de usar `mode`, comprueba que Studio ofrece **Mostrar botón**. En versiones anteriores omite esa propiedad y conserva el marcado original. Una clave desconocida puede invalidar la sección completa.

## Elegir la presentación

| Valor de `mode` | Resultado en la publicación |
| --- | --- |
| `inline` | Integrado. Respeta el enlace y el diseño del HTML. El aviso usa el espacio reservado por el autor. |
| `floating` | Flotante. Tuslinks agrupa las acciones en una barra y oculta los enlaces originales correspondientes. |
| `hidden` | Oculto. Conserva la conexión y el destino. La dirección puede seguir funcionando. Para restringir el acceso configura permisos o desconecta la función. |

Conserva el valor elegido por el titular. Si omites `mode`, los enlaces del HTML usan su ubicación original y el aviso se muestra al pie o junto al acceso privado. Una barra privada ya visible conserva su posición, incluido el encabezado.

## Ejemplo mínimo de Marketing X

Usa un solo bloque de configuración en el encabezado. Sustituye el número ficticio solo con autorización. En este ejemplo, el contacto queda dentro de la factura, la recepción flota y la presentación queda conectada sin botón visible al publicarla.

```html
<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Marketing X</title>
  <script id="tuslinks-config" type="application/json">
  {
    "version": 1,
    "publication": {
      "notice": {
        "kind": "whatsapp",
        "target": "+12025550126",
        "label": "Coordinar pago",
        "mode": "inline"
      }
    },
    "actions": {
      "archivos": {"kind": "receive", "mode": "floating"},
      "campana": {"kind": "presentation", "mode": "hidden"}
    }
  }
  </script>
  <style>
    [data-tl-contact] { display:inline-block; background:#caff65; color:#142014;
      padding:14px 22px; border-radius:28px; font:700 1rem system-ui }
  </style>
</head>
<body>
  <h1>Marketing X</h1>
  <div data-tl-slot="notice"></div>
  <a href="./_tl/archivos">Enviar archivos</a>
  <a href="./_tl/campana">Ver campaña</a>
</body>
</html>
```

## Contrato para el agente

- **Aviso de cobro o contacto**. Usa un solo `publication.notice`. Para una página externa cambia `kind` a `link` y `target` a una URL HTTPS pública sin credenciales. WhatsApp requiere + y entre 8 y 15 dígitos internacionales. Usa una etiqueta visible de hasta 48 unidades UTF-16. El aviso abre un destino. El pago y la entrega de acceso son procesos separados.
- **Ubicación del aviso**. Reserva un solo `div` o `span` vacío con `data-tl-slot="notice"`. Tuslinks coloca el enlace en el primer espacio disponible y aplica el selector `[data-tl-contact]`. Si falta el espacio, lo añade al final. Evita escribir otro enlace al mismo destino.
- **Acciones**. Admite `private` para contenido privado, `receive` para recibir archivos, `presentation` para presentar el sitio y `shortlink` para enlaces cortos. Para una URL externa usa por ejemplo `{"kind":"shortlink","url":"https://example.org/agenda","mode":"inline"}`. Conserva siempre el ancla con texto visible y ruta relativa `./_tl/nombre` o `../_tl/nombre` desde una subcarpeta. Para botones de icono incluye `aria-label`. Usa nombres distintos si necesitas modalidades diferentes. Hasta 32 conexiones por portada.
- **Privacidad**. Para `private`, adjunta el recurso aparte y configura el acceso en Tuslinks. Para proponer la clave desde HTML consulta accesos.md. Deja oculta la barra privada adicional si ya existe un botón en el HTML. Nunca pongas claves, archivos privados ni tokens en el código. Ocultar un botón solo afecta a su presentación.
- **Otros formatos**. No añadas `mode` a imágenes QR, páginas en iframe, comentarios ni notas de demo. Insertar una publicación completa en otra web es una opción independiente.

## Comprobación antes de entregar

1. Importa el HTML. En **Personalizar** revisa el aviso y los destinos. El titular confirma los permisos, el uso de cupos y la apertura de recepción. Si el proyecto ya estaba publicado, comprueba qué ajustes conservó.
2. En **Mostrar botón** revisa la modalidad de cada conexión. Distingue **Oculto** de **Publicar sin conectar**. Para eliminar el aviso elige **Sin aviso**.
3. Con autorización, publica y abre **Abrir sitio**. El borrador y la demo pueden enseñar las anclas originales. Comprueba móvil, escritorio, teclado y desplazamiento sobre la publicación. Verifica que cada acción visible aparece una sola vez. No envíes datos, mensajes ni pagos de prueba sin autorización.
4. Vuelve a Studio, recarga y comprueba que los destinos y modalidades se conservan. Si faltan cupos, conserva el borrador y comunica qué conexión quedó pendiente.
