# Experiencias sin Límites RD

Prototipo web de una agencia de turismo inclusivo en la República Dominicana, con una plataforma para buscar, planificar y reservar experiencias accesibles.

**Proyecto Emprendedor II · Grupo 1**
Michel Arno del Rosario · Angel Jadriel Garcia Quezada · Cristopher N. Núñez Martínez · David Matos

## Qué incluye

- **Catálogo de experiencias:** las 18 experiencias del plan del proyecto, agrupadas por tipo de discapacidad (motora, visual, auditiva y cognitiva), con precio por persona en dólares y en pesos (RD$ 61 por dólar), lugares, duración, qué incluye y próximas salidas. Cada tarjeta lleva una foto de portada y otra dentro de «¿En qué consiste?».
- **Destinos con fotos reales y ficha de accesibilidad:** cada destino tiene una galería de fotos reales con licencia libre (se pueden ampliar y recorrer con el teclado) y una ficha que distingue lo verificado en visita de lo que falta por comprobar. Tiene filtros por tipo de discapacidad y por necesidad, versión en lectura fácil y lectura en voz alta.
- **Índice por tipo de discapacidad:** solo cuenta lo comprobado; si un lugar no tiene rutas sin escalones, su índice para discapacidad motora queda en «Limitada».
- **Solicitud de reserva:** el formulario revisa al momento las necesidades del visitante contra la ficha del lugar y entrega un código de seguimiento (ESL-XXXX).
- **Asistente virtual:** responde preguntas sobre experiencias, precios, fechas, accesibilidad de cada lugar, estado de una solicitud y el plan del proyecto. Funciona con reglas sobre los datos del sitio: no usa servicios externos ni inventa información.
- **Panel de la agencia:** solicitudes, clientes, destinos con sus fichas y fotos, experiencias, disponibilidad, proveedores y reportes (incluida la meta del punto de equilibrio), con exportación de reservas a CSV.
- **Ajustes de accesibilidad:** tamaño del texto, alto contraste, espaciado amplio y lectura fácil. El menú se adapta solo cuando el texto se agranda.

Todo el sitio está en un solo archivo, `index.html`. No necesita servidor, base de datos ni instalación. Opcionalmente, al lado puede ir la carpeta `fotos` con una copia de las fotos (ver más abajo).

## Actualizar el sitio publicado

1. En el repositorio, abre `index.html` y pulsa el ícono del lápiz, o usa **Add file → Upload files** y sube el `index.html` nuevo (reemplaza al anterior). Haz lo mismo con este `README.md`.
2. Confirma con **Commit changes**.
3. En uno o dos minutos GitHub Pages publica la versión nueva en la misma dirección.

## Publicarlo en GitHub Pages por primera vez

1. Crea un repositorio **público** en GitHub, por ejemplo `experiencias-sin-limites-rd`.
2. Sube `index.html` y este `README.md` a la raíz del repositorio con **Add file → Upload files** (en un repositorio vacío aparece como *uploading an existing file*) y confirma con **Commit changes**.
3. Entra en **Settings → Pages**.
4. En **Build and deployment**, elige **Source: Deploy from a branch**, la rama `main` y la carpeta `/ (root)`. Pulsa **Save**.
5. En unos minutos el sitio queda en `https://TU-USUARIO.github.io/experiencias-sin-limites-rd/`. La dirección exacta aparece en la misma página de **Pages**.

Con una cuenta gratuita, GitHub Pages solo funciona con repositorios públicos.

## Fotos dentro del propio sitio (recomendado)

Sin la carpeta `fotos`, cada foto se carga desde su sitio de origen (Wikimedia Commons, Unsplash o Flickr). Para que se carguen desde el propio repositorio, sin depender de otros sitios:

1. Abre `descargar-fotos.html` en el navegador (doble clic), pulsa **Descargar las fotos** y espera a que se guarde `fotos-esl.zip`.
2. Descomprime el zip: dentro hay una carpeta `fotos`.
3. En el repositorio, usa **Add file → Upload files**, arrastra la carpeta `fotos` completa y confirma con **Commit changes**.

El sitio usa esas copias automáticamente. Si falta alguna, carga esa foto desde su origen.

## Verlo sin publicar

Abre `index.html` con doble clic en cualquier navegador. Si la carpeta `fotos` está al lado, las fotos se ven incluso sin conexión; si no, se cargan desde internet, y sin conexión cada destino muestra su ilustración.

## Sobre los datos

- Las 18 experiencias y sus precios vienen del plan del proyecto. Los destinos y sus fotos son reales. Las fichas de accesibilidad, proveedores, clientes y reservas son datos de ejemplo para la demostración.
- Las fotos vienen de Wikimedia Commons, Unsplash y Flickr, con licencia libre. Cada foto muestra su crédito con un enlace a la página original, y la página **Créditos de las fotos** (en el pie de página) las reúne todas. Si una foto deja de estar disponible, la galería la omite sola.
- Las experiencias que van a un destino usan fotos de su galería. Las demás usan una foto real del lugar o, marcada como **foto ilustrativa**, una foto de la actividad que no se tomó en esa experiencia.
- Para cambiar las fotos: **Administración → Destinos y fichas → Editar**, o **Administración → Experiencias → Editar**. Va una foto por línea: `dirección de la imagen | descripción | crédito | página de origen` (y `| ilustrativa` al final si la foto no es del lugar).
- No hay servidor: lo que cada persona agrega o cambia se guarda solo en su propio navegador y nadie más lo ve. Mientras no se cambie nada, los datos de ejemplo se renuevan cada día para que las fechas sigan siendo actuales.
- Para volver a los datos iniciales: **Administración → Resumen → Restablecer datos de ejemplo**.

## Ruta sugerida para la demostración

1. En **Inicio**, elige «Auditiva» para ver las experiencias de ese tipo con su foto y sus precios en dólares y en pesos; abre «¿En qué consiste?» para ver la segunda foto.
2. Abre **Destinos** y entra en **Cueva de las Maravillas**: galería de fotos (pulsa la foto para ampliarla), estados verificados y por verificar, lectura fácil y botón para escuchar.
3. Compara con **Parque Nacional Los Tres Ojos**: solo tiene acceso por escalones, así que su índice motor es «Limitada».
4. En **Reservar**, usa «Rellenar con un ejemplo» y envía la solicitud.
5. Pulsa «Ver la solicitud en el panel» para revisarla, asignar proveedores y confirmarla.
6. Abre el **Asistente** (abajo a la derecha) y pregúntale, por ejemplo, «¿Cuánto cuesta el catamarán?», «¿La isla Saona es accesible?» o «¿Cómo va la solicitud ESL-6YTC?».
7. Termina en **Reportes** (meta del punto de equilibrio) y en **Sobre el proyecto** (enlace en la franja amarilla de arriba).
