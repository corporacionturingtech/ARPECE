# CLAUDE.md

Sitio web de **ARPECE**, constructora de Sangolquí (Valle de los Chillos, Ecuador). Referencia de estructura y enfoque comercial: https://kuuconstrucciones.com/ (no copiar textos, imágenes ni marca).

## Datos de la empresa (fuente: cliente)
- Dominio: `arpece.com.ec` (hosting en la nube de TuringTech, primer año sin costo). Correo: `proyectos@arpece.com.ec` (Microsoft 365).
- Horario: lunes a sábado, 7:00–18:00 (igual que Google Maps).
- WhatsApp: 096 212 2527 (`wa.me/593962122527`; enlace de mensaje del cliente: `https://wa.me/message/VZOIP73RYRZDF1`).
- Llamadas: 099 876 4825.
- Dirección: Quito y García Moreno, Sangolquí (oficina; antes figuraba "Quito y Montúfar", corregido por el cliente el 19/11/2026 según su documentación de permisos; el enlace de Maps no cambia). En el sitio va como enlace a Maps: `https://maps.app.goo.gl/Di24rEkrdVPR2DYb6`. No usar la dirección del manual de marca (Santa Cecilia y Huancavilca): el cliente la corrigió.
- Redes: Facebook (`share/1CoWmhoZ7F`), Instagram `_arpece`, LinkedIn `company/arpece`.
- Cifras de la franja: "Brindando soluciones / desde 2020", "+50 proyectos / ejecutados" (antes +46; actualizado por el cliente en 11/2026) (sin mencionar el Valle) y "Alcance hacia / las 4 regiones del Ecuador" (la bandera de Ecuador va al final de la barra superior, junto a WhatsApp y llamadas). En "Quiénes somos" las cifras van a la derecha: "Brindando soluciones desde 2020", "Proyectos ejecutados +50".
- Pagos: tarjetas con Datafast y pagos con Deuna; solo se mencionan una vez, en el pie (una sola línea: logo, "Aceptamos" + insignias, copyright), con insignias en escala de grises (Deuna, Datafast, Visa, Mastercard, Amex, Diners).
- Precios (USD, "desde"; "Obras complementarias" (antes "Obras menores", renombrado por el cliente el 22/11/2026) actualizadas en 11/2026): obra gris hormigón armado 230/m², estructura metálica 260/m²; terminada Standard 390, Comfort 460, Premium 590 /m²; cerramiento 80/ml, pérgola 70/m², cubierta teja española 60/m². El 230 también aparece en el hero ("Construye tu casa") y en las meta descripciones.
- Misión: vincular a las personas al sueño de habitar un lugar propio. Visión: ser líder en la transformación constructiva y gestión del territorio.

Nunca inventar cifras, proyectos, testimonios ni precios. Cualquier dato nuevo debe venir del cliente.

## Stack
HTML, CSS y JS estáticos, sin build ni dependencias (esta máquina no tiene Node). Fuentes de Google Fonts (Barlow y Barlow Condensed).

```
index.html     página única (hero, cifras, servicios, nosotros, trabajo, contacto)
styles.css     tokens en :root (paleta ink/paper/accent amarillo), responsive a 900 y 720 px
script.js      hero con diapositivas, cinta de fotos, menú móvil, formulario → WhatsApp
assets/logo/   horizontal/vertical, versión dark y light (PNG transparente)
assets/photos/ obra-NN.jpg (03..33; 01, 02, 05, 06, 10, 15, 19, 22 y 25 retiradas a pedido; 04, 07, 14, 16, 23 y 24 sin usar) y render-01..13.jpg. Hero y "Quiénes somos": 1600 px; las de la cinta: 1280 px, calidad 80
assets/partners/ logos de proveedores (originales, a color)
img/, Renders/, OneDrive_*/ y sus .zip  material original del cliente (HEIC, PNG, ZIP, .ai, manual de marca). No publicar.
*.docx, *.vtt  documento de observaciones y transcripciones de reuniones. No publicar.
CNAME          dominio (GitHub Pages con Jekyll: las carpetas que empiezan por `_` no se publican)
_seo/          robots.txt y sitemap.xml listos pero SIN publicar (el SEO se cobra aparte)
_firmas/       5 opciones de firma (la 5 es la final; también en base64, firma-arpece.htm (la final sola) y firma-arpece-base64.htm) de correo (HTML con estilos en línea y botón "Copiar firma"); no se publica. Abrir en local: http://localhost:8080/_firmas/index.html
assets/email/  logos pequeños para las firmas (se cargan desde https://arpece.com.ec/assets/email/; no borrar)
.claude/launch.json   servidor de preview: python -m http.server 8080
```

## Convenciones
- Idioma del sitio: español de Ecuador. Código y archivos en inglés.
- Mobile-first; probar a 375, 768 y escritorio.
- Contacto y precios se escriben en `index.html`; si se repiten, cambiarlos en todos los sitios (WhatsApp también está en `script.js`, constante `WA`).
- Las fotos nuevas: convertir HEIC a JPG (Python con `pillow` y `pillow-heif`), máx. 1280 px para la cinta (1600 px si van al hero), calidad 80, progresivo, y añadir `alt` en `script.js` si no es una foto genérica de obra.
- CSS y JS se enlazan con `?v=AAAAMMDD`: cambiar la fecha en `index.html` en cada publicación con cambios de estilo o script, para que los navegadores no muestren la versión vieja.
- Hero: el texto de cada diapositiva se apoya sobre los botones (`.slide` con `justify-content:flex-end` y `padding-bottom` reservado); probar también laptops bajas (1366×640) para que no se crucen.
- Accesibilidad: contraste AA, `alt`, foco visible, `prefers-reduced-motion` respetado.
- Un CTA primario por sección (WhatsApp). El formulario no tiene backend: arma un mensaje y abre WhatsApp.
- Íconos monocromos (sprite SVG al inicio de `index.html`); el botón flotante de WhatsApp va en gris oscuro, no en verde. Los logos de proveedores sí van a color.
- La cinta de `script.js` alterna siempre un render y una foto real (`renders` y `works` deben tener el mismo número) y no debe repetir las fotos del hero ni la de "Quiénes somos".

## Pendiente / por confirmar con el cliente
- Paleta y tipografía aprobadas por el cliente en la reunión del 10/11/2026. El manual pide Neusharp y Nexa (de pago); se mantiene Barlow hasta tener los archivos web. El amarillo `#f2b705` no está en el manual pero no se objetó.
- Proveedores: Holcim, Plastigama y Rival Tubos agregados (logos enviados en 11/2026). Hay más marcas sin tachar en las hojas escaneadas del documento (Acesco, Adelca, Sika, UCEM, etc.); faltan sus logos en buena resolución. El de Wavin es pequeño (39 px de alto).
- Byron puede enviar más fotos de obra y renders; evitar repetirlas en portada y cinta.
- Firmas de correo: la firma final es la **opción 5** (`#firma5`, recomendada): la opción 4 (clásica sin letras T, W, E, D) elegida por el cliente el 10/12/2026, sin nombre ni cargo (versión final del 10/12/2026): solo logo, línea amarilla y datos de contacto (WhatsApp primero y luego el teléfono, pedido el 14/12/2026). Se probó "ARPECE proyectos" como primera línea y el cliente pidió quitarla. La opción 4 vuelve a tener nombre y cargo; las opciones 1 a 4 quedan como referencia. El 14/12/2026 se pidió también en base64: sección "Opción 5 · Con el logo en base64 (no recomendada)" (`#firma5b`, logo de 2 KB dentro del HTML) y archivo `_firmas/firma-arpece-base64.htm` para Outlook de escritorio. Gmail no muestra imágenes base64; la versión con logo alojado sigue siendo la recomendada.
- Cinta: el 5/12/2026 el cliente pidió volver a poner `obra-21` (armadura vista desde abajo), quitar `obra-22` (parrilla de varillas sobre plástico) y volver a poner una foto de columnas de hormigón con cerchas metálicas que no está en el material que tenemos: pedirle el archivo original.
- Tercera y última reunión de ajustes; entregar con dominio y correo configurados.
- SEO: servicio aparte (propuesta completa enviada, incluye Google Analytics, 420 USD), aún no aprobado. Mientras tanto la página lleva `<meta name="robots" content="noindex, nofollow">` para que no esté indexada. Al aprobarlo: quitar esa meta, mover `_seo/robots.txt` y `_seo/sitemap.xml` a la raíz (actualizar `lastmod`), descomentar el bloque SEO del `<head>` de `index.html`, dar de alta el dominio en Google Search Console, enviar el sitemap y enlazar la web desde la ficha de Google Maps. Google la había indexado sola antes del noindex (17/11/2026); tarda unos días en retirarla.

## Preview
`mcp preview_start` con la config "web", o `python -m http.server 8080` en esta carpeta.
