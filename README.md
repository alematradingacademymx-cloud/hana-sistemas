# Hana Sistemas — página de prueba

Landing de Hana Sistemas (paquete v3.1, 14 dic 2026). `index.html` va **tal cual** viene en el paquete: sin rediseño, sin cambios de textos ni precios. Logos e imágenes van incrustados en el HTML.

**Estado:** página de PRUEBA en GitHub Pages. No apuntar dominio. El dominio `hanasistemas.com.mx` (Neubox) solo se conecta cuando Alex diga: «página aprobada, lánzala».

## Archivos

- `index.html` — la página (idéntica byte por byte a la del paquete).
- `.nojekyll` — le dice a GitHub Pages que sirva los archivos tal cual, sin procesarlos con Jekyll.
- `t/` — carpeta reservada para las tarjetas digitales (vacía, sin activar).

## Esquema de tarjetas digitales (preparado, NO activo)

GitHub Pages **no permite subdominios comodín** (`*.hanasistemas.com.mx`): cada repositorio admite un solo dominio propio. Un subdominio por cliente obligaría a crear un repositorio por cliente con su propio registro DNS, lo cual no escala.

Propuesta: **rutas** dentro del mismo sitio, que Pages sí sirve sin configuración extra:

```
hanasistemas.com.mx/t/<cliente>/      ->  t/<cliente>/index.html
```

Ejemplo: `t/taller-garcia/index.html` -> `hanasistemas.com.mx/t/taller-garcia/`

Reglas del esquema:
- Nombre del cliente en minúsculas, sin acentos, palabras separadas con guion.
- Cada tarjeta es una carpeta con su `index.html` autocontenido (imágenes incrustadas o en la misma carpeta).
- El QR de cada tarjeta apunta a su ruta `/t/<cliente>/`, así el QR no cambia aunque se rediseñe la tarjeta.
- Si algún cliente quiere su propio dominio o subdominio, su tarjeta va en un repositorio aparte con su dominio (a nombre del cliente).

## Pendiente (lo activa Alex)

1. Número de WhatsApp de Hana -> conectar el botón del brief a `https://wa.me/<numero>?text=...` (hoy solo copia el mensaje).
2. «Página aprobada, lánzala» -> apuntar DNS de Neubox a GitHub Pages y activar HTTPS.
