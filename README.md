# Hana Sistemas — sitio web

Sitio de Hana Sistemas en HTML, CSS y JavaScript, sin instalación ni compilación. Logos e imágenes van incrustados en cada HTML.

**Estado:** publicado en https://hanasistemas.com.mx con GitHub Pages (el dominio está en `CNAME`). Todo lo que se sube a la rama `main` queda en línea.

## Archivos

- `index.html` — página principal: tarjeta digital, portafolio, paquetes, proceso, brief y preguntas.
- `simulador/` — diseñador de la tarjeta digital en vivo.
- `t/hana/` — tarjeta digital de Hana Sistemas, activa.
- `demos/agenda/` y `demos/lealtad/` — demostraciones de la agenda en línea y del programa de lealtad.
- `aviso-de-privacidad/` — aviso legal.
- `prueba-orden/` — página de prueba con las mismas secciones y otro acomodo. No aparece en buscadores (`noindex`).
- `tarjetadigitalhana/` — redirección a `t/hana/`.
- `prueba/`, `prueba-*/` (salvo `prueba-orden/`), `propuesta-*/`, `colores-*/` y `esmeralda/` — pruebas anteriores; hoy solo redirigen.
- `og-hana.png` — imagen que se muestra al compartir el enlace.
- `CNAME` — dominio propio del sitio.
- `.nojekyll` — le dice a GitHub Pages que sirva los archivos tal cual, sin procesarlos con Jekyll.

## Contacto en el sitio

- WhatsApp: `525611723593`. El brief, el simulador, la tarjeta y las demostraciones abren WhatsApp con el mensaje listo.
- Correo: `soporte@hanasistemas.com.mx`
- Ubicación: CDMX, Col. del Valle, CP 03100

Estos datos y los precios se repiten en varias páginas: si cambia uno, hay que actualizarlo en todas.

## Tarjetas digitales

GitHub Pages **no permite subdominios comodín** (`*.hanasistemas.com.mx`): cada repositorio admite un solo dominio propio. Por eso las tarjetas usan **rutas** dentro del mismo sitio:

```
hanasistemas.com.mx/t/<cliente>/      ->  t/<cliente>/index.html
```

Ejemplo: `t/taller-garcia/index.html` -> `hanasistemas.com.mx/t/taller-garcia/`

Reglas del esquema:
- Nombre del cliente en minúsculas, sin acentos, palabras separadas con guion.
- Cada tarjeta es una carpeta con su `index.html` autocontenido (imágenes incrustadas o en la misma carpeta).
- El QR de cada tarjeta apunta a su ruta `/t/<cliente>/`, así el QR no cambia aunque se rediseñe la tarjeta.
- Si algún cliente quiere su propio dominio o subdominio, su tarjeta va en un repositorio aparte con su dominio (a nombre del cliente).
