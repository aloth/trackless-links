🇺🇸 [English](FAQ.md) | 🇩🇪 [Deutsch](FAQ_de.md) | 🇪🇸 **Español** | 🇫🇷 [Français](FAQ_fr.md) | 🇮🇹 [Italiano](FAQ_it.md) | 🇯🇵 [日本語](FAQ_ja.md) | 🇰🇷 [한국어](FAQ_ko.md) | 🇨🇳 [简体中文](FAQ_zh-Hans.md) | 🇹🇼 [繁體中文](FAQ_zh-Hant.md)

# FAQ de Trackless Links

**Preguntas frecuentes y guía de usuario**

¡Bienvenido! Esta guía te ayudará a sacar el máximo partido a Trackless Links y resuelve las dudas más habituales.

---

## Contexto: por qué importa tener URLs limpias

Cuando Tim Berners-Lee inventó la World Wide Web en 1989, las URLs se diseñaron como direcciones simples: una forma de localizar un documento en un servidor. Una URL como `tienda.com/zapatos` te decía exactamente a dónde ibas.

Hoy, las URLs se han convertido en herramientas de vigilancia.

### La economía oculta de tus clics

Cada vez que haces clic en un enlace de un correo, tocas una publicación en redes sociales o sigues un resultado de búsqueda, se añade código adicional a la URL. Esos parámetros de seguimiento convierten una dirección simple en un informe detallado sobre ti:

```
shop.com/shoes?utm_source=newsletter&utm_campaign=spring_sale&utm_medium=email&fbclid=IwAR3x...&mc_eid=abc123
```

Esta única URL le revela a varias empresas:
- Que llegaste desde una newsletter (no directamente desde la web)
- Que respondiste a la campaña "spring sale"
- Que Facebook sabe que has hecho clic en ese enlace concreto
- Que la plataforma de email marketing ha registrado tu ID de suscriptor

Nada de esto cambia la página que ves. Solo cambia lo que las empresas aprenden sobre ti.

### Cómo funcionan los parámetros de seguimiento

El signo de interrogación (?) en una URL separa la dirección de la página de sus parámetros. Todo lo que va después del interrogante son metadatos, y las empresas los han estandarizado para crear un sistema de vigilancia:

| Parámetro | Quién lo usa | Qué revela |
|-----------|--------------|------------|
| `utm_source` | Marketers en general | Qué web o plataforma te envió |
| `utm_campaign` | Marketers en general | Qué anuncio o correo concreto has clicado |
| `fbclid` | Facebook/Meta | Tu ID de usuario de Facebook y tu comportamiento de clic |
| `gclid` | Google | Tu perfil publicitario de Google |
| `mc_eid` | Mailchimp | Tu identidad como suscriptor de correo |
| `ttclid` | TikTok | Tu perfil publicitario de TikTok |
| `msclkid` | Microsoft/Bing | Tu perfil publicitario de Microsoft |

Cuando compartes un enlace con tus amigos, a menudo compartes también esos parámetros, dejando que las empresas no solo te rastreen a ti, sino a todos los que hagan clic en el enlace que has reenviado.

### El coste para tu privacidad

Este seguimiento ocurre de forma invisible, pero las consecuencias son reales:

**Perfilado entre sitios**: Empresas como Facebook y Google ven tu actividad en millones de sitios y construyen perfiles detallados sobre tus intereses, compras y hábitos.

**Discriminación de precios**: Algunos comercios usan datos de seguimiento para mostrar precios distintos según la disposición a pagar que perciben en cada usuario.

**Burbujas de filtros**: Las plataformas publicitarias deciden qué contenido te muestran basándose en tu historial de clics, lo que puede limitar tu exposición a puntos de vista diversos.

**Brechas de datos**: Cualquier empresa que almacene tus datos de seguimiento es un posible objetivo. Cuantos menos datos se recolectan, menos pueden ser robados.

### Lo que hace Trackless Links

Trackless Links intercepta las URLs antes de que se carguen y elimina los parámetros de seguimiento. La URL limpia te lleva a la misma página, pero sin emitir tu huella digital.

Antes: `amazon.com/dp/1119737281?tag=influencer-20&ref=pd_sl_abc&utm_source=instagram`

Después: `amazon.com/dp/1119737281`

Esto sucede automáticamente para cada enlace en Safari, devolviendo a las URLs lo que siempre debieron ser: direcciones simples, nada más.

---

## Primeros pasos

### ¿Qué versión necesito?

**Trackless Links Pro** funciona en iPhone, iPad y Mac. Una sola compra cubre los tres.

**Trackless Links** solo funciona en el iPhone y el iPad. Para el día a día basta con una de las dos apps.

Si ya compraste Trackless Links y quieres pasar a Pro para usarla también en el Mac, abre el [paquete de actualización](https://apps.apple.com/app-bundle/id1850924833) en el App Store. Apple calcula el precio para ti en función de las compras anteriores que cumplan los requisitos. Revisa el importe que aparece antes de confirmar la compra.

Antes de eliminar Trackless Links del iPhone o del iPad, abre Pro en ese mismo dispositivo y revisa tus ajustes, incluidos los servicios de archivo que utilizas.

Si tienes las dos instaladas, **Abrir app** en la extensión de Safari de cada una abre su propia app.

### ¿Cómo activo la extensión de Safari?

Abre una vez la app que has instalado. Cada app tiene su propia extensión de Safari. Si tienes las dos, activa solo la extensión de la que quieras usar.

- **iPhone o iPad:** Ve a **Ajustes → Apps → Safari → Extensiones** y activa **Trackless Links** o **Trackless Links Pro** según la app que uses. En iOS o iPadOS 17 o versiones anteriores, ve a **Ajustes → Safari → Extensiones**.
- **Mac:** En Safari, ve a **Safari → Ajustes → Extensiones** y marca la casilla de **Trackless Links Pro**.

Permite que la extensión acceda al contenido de las páginas en los sitios web donde quieras que limpie los enlaces.

### ¿Por qué no funciona la extensión?

Comprueba que la extensión de tu app esté activada y tenga permiso para acceder a este sitio web. Si acabas de cambiar alguno de estos ajustes, vuelve a cargar la página en Safari.

### ¿Tengo que configurar algo para empezar a usarla?

No. Trackless Links funciona de inmediato con valores predeterminados sensatos:
- Los parámetros de seguimiento se eliminan automáticamente
- Más de 20 redirecciones predefinidas están listas para usar (puedes activar las que quieras)
- Todos los tweaks son opcionales, así que activa solo lo que necesites

---

## Privacidad y filtros de seguimiento

### ¿Qué parámetros de seguimiento elimina?

Trackless Links elimina códigos de seguimiento habituales como:
- `utm_source`, `utm_medium`, `utm_campaign` (atribución de marketing)
- `fbclid` (identificador de clic de Facebook)
- `gclid` (identificador de clic de Google)
- `msclkid` (identificador de clic de Microsoft/Bing)
- Y muchos más

Puedes ver la lista completa en la pestaña **Filtros** y añadir tus propios parámetros.

### ¿Cómo añado un parámetro de seguimiento personalizado?

1. Abre la app de Trackless Links
2. Ve a la pestaña **Filtros**
3. Toca el botón **+**
4. Introduce el nombre del parámetro (por ejemplo, `mi_tracker`)
5. Toca **Guardar**

La próxima vez que visites una URL con ese parámetro, se eliminará automáticamente.

### ¿Puedo desactivar temporalmente la eliminación de seguimiento?

Sí. En la pestaña **Filtros** puedes activar o desactivar filtros individuales. También puedes desactivar toda la limpieza desactivando todos los filtros.

La forma más rápida de desactivar Trackless Links en un solo sitio es **Pausar en este sitio** en el menú de Trackless Links en Safari. Consulta **Un sitio web no funciona bien con Trackless Links**.

### ¿Por qué `si=` sigue en los enlaces de YouTube?

Parámetros como `si` (YouTube, Spotify), `igsh` (Instagram) o `s`, `t` y `a` (X) son ID de compartir: la plataforma los añade cuando alguien comparte un enlace y así sabe de qué enlace compartido viene cada clic. Otras webs usan esos mismos nombres cortos para cosas distintas, por eso Trackless Links no los elimina en todas partes. En la app, activa **Ajustes** → **Privacidad y limpieza** → **Eliminar ID de compartir** para eliminarlos en YouTube, Spotify, Instagram, TikTok y X.

---

## Redirecciones

### ¿Qué son las redirecciones y por qué usarlas?

Muchas webs populares recolectan grandes cantidades de datos sobre sus usuarios. Las redirecciones te permiten enrutarte automáticamente hacia alternativas que respetan tu privacidad y ofrecen el mismo contenido sin la vigilancia.

**Frontends respetuosos con la privacidad**: Proyectos como Nitter (para Twitter/X), Invidious (para YouTube) y Libreddit (para Reddit) muestran contenidos de las grandes plataformas sin iniciarte sesión ni rastrearte. Tú obtienes el contenido, ellos no obtienen tus datos.

**Preferencias de interfaz**: old.reddit.com ofrece la interfaz clásica que muchos prefieren. Algunas webs de noticias tienen versiones móviles más limpias. Las redirecciones te llevan siempre a tu versión preferida.

**Enrutamiento regional**: Redirige automáticamente dominios internacionales a tu versión local, o al revés.

### ¿Cómo activo una redirección predefinida?

1. Abre la app y ve a **Redirecciones**
2. Explora la lista de reglas predefinidas
3. Activa el interruptor junto a la regla que quieras
4. La redirección se aplica al instante, sin reiniciar nada

### ¿Cómo creo una redirección personalizada?

1. Ve a la pestaña **Redirecciones**
2. Toca el botón **+**
3. Introduce:
   - **Patrón**: La URL DESDE la que quieres redirigir (por ejemplo, `reddit.com`)
   - **Reemplazo**: A dónde redirigir (por ejemplo, `old.reddit.com`)
   - **Título** (opcional): Un nombre amistoso para la regla
4. Toca **Guardar**

Puedes usar coincidencias exactas o expresiones regulares (regex) para patrones avanzados.

### ¿Puedo usar grupos de captura regex y variables?

Sí. Envuelve entre paréntesis `()` la parte del patrón que quieras conservar y referénciala en el reemplazo con `$1`, `$2`, etc.

**Ejemplo: abrir enlaces de trabajo en Microsoft Edge**

- Patrón: `(https?://.*midominioacorporativo.*)`
- Reemplazo: `microsoft-edge:$1`

Esto captura toda la URL coincidente en el grupo 1 y la pega después de `microsoft-edge:`, abriendo el enlace en Edge en lugar de Safari.

**Ejemplo: forzar el dominio Amazon España**

- Patrón: `https://www\.amazon\.com/(.*)`
- Reemplazo: `https://www.amazon.es/$1`

Puedes usar varios grupos de captura en la misma regla (`$1`, `$2`, ...). Así Trackless Links funciona como Velja para enrutar enlaces a navegadores o apps por dominio.

### ¿Puedo reordenar mis reglas de redirección?

Sí. El orden importa porque gana la primera regla coincidente. Para reordenarlas:

1. Ve a **Redirecciones**
2. Mantén pulsada una regla y arrástrala
3. La prioridad se guarda automáticamente

### Mi redirección no funciona. ¿Qué pasa?

Comprueba estos puntos habituales:

- ¿Está la regla **activada**? (interruptor en on)
- ¿Es correcto el patrón? (prueba primero con una coincidencia exacta sencilla)
- ¿Hay otra regla que coincide antes? (revisa el orden)
- ¿Estás probando en Safari? (la extensión solo funciona en Safari, no en otros navegadores)

---

## Tweaks

### ¿Qué son los tweaks?

Las webs modernas suelen restringir lo que puedes hacer en tu propio navegador. Desactivan la selección de texto para que no copies, autoplay para inflar métricas y muestran popups intrusivos para que no te vayas.

Los tweaks te devuelven el control. Trackless Links incluye más de 20 modificaciones de navegador organizadas en seis categorías.

Todos los tweaks son opcionales, así que tú decides cuáles activar.

### Lista completa de tweaks

#### Lectura e interacción

| Tweak | Qué hace |
|-------|----------|
| **Desactivar los diálogos «¿Seguro que quiere salir?»** | Evita los molestos avisos "¿Seguro que quieres salir?" al navegar a otra página o cerrar una pestaña. |
| **Desactivar la apertura forzada en nuevas pestañas (target=_blank)** | Impide que los sitios fuercen los enlaces a abrirse en pestañas nuevas (target="_blank"). Los enlaces se abren por defecto en la misma pestaña. |
| **Ignorar fragmentos #:~:text** | Elimina los fragmentos #:~:text= estilo Chrome de las URLs para que las páginas no salten automáticamente al texto resaltado. |

#### Bloqueo de banners de cookies y consentimiento

Consulta la sección dedicada [Bloqueo de banners de cookies y consentimiento](#bloqueo-de-banners-de-cookies-y-consentimiento) más abajo para conocer los modos disponibles, cómo funciona y cómo solucionar problemas.

| Tweak | Qué hace |
|-------|----------|
| **Bloquear avisos del navegador y apps** | Oculta los banners de "Descargar Chrome", "Cambiar a Edge" y "Abrir en la app", incluidos los botones "Abrir app" de Reddit, YouTube, Instagram, LinkedIn y Google. |

#### Controles multimedia

| Tweak | Qué hace |
|-------|----------|
| **Mostrar siempre los controles de reproducción** | Fuerza los controles nativos del navegador en reproductores de audio y vídeo, aunque los sitios los oculten. |
| **Bloquear reproducción automática** | Detiene los vídeos y el audio que empiezan sin tu intervención, también cuando una página inicia el reproductor por script. Lo que inicias tú se reproduce con normalidad. |
| **Aplicar velocidad predeterminada** | Ajusta todos los medios a tu velocidad de reproducción preferida (de 0,5x a 3,0x). |
| **Mantener la velocidad durante la sesión** | Si el sitio o el reproductor cambia la velocidad, Trackless Links la devuelve a tu valor predeterminado. |
| **Pausar todo el contenido multimedia al cargar la página** | Pausa cada elemento de audio y vídeo cuando se carga una página. |
| **Activar Imagen dentro de imagen** | Restaura PiP en sitios que intentan desactivarlo. Añade un botón directo de PiP con un toque en el reproductor de YouTube y una acción universal **Imagen en imagen** en la ventana emergente de Trackless en Safari en cualquier página con vídeo. En YouTube también puedes deslizar al inicio, bloquear el dispositivo o mantener pulsado el vídeo. |

#### Privacidad y limpieza

| Tweak | Qué hace |
|-------|----------|
| **Limpiar las URL que copia** | Elimina los parámetros de seguimiento de los enlaces del texto que seleccionas y copias en una página web. **Copiar enlace** del menú contextual de Safari no está incluido; para eso usa **Limpiar y copiar** en la hoja para compartir. |
| **Evitar redirectores habituales** | Resuelve enlaces que llevan el destino dentro de la propia URL (Facebook, Reddit, Google, Outlook Safe Links, seguimiento de clics de AWS incluidos `/L0/` y `/CL0/`) y va directo allí - en Safari, la hoja para compartir y Atajos. Los acortadores opacos como t.co o bit.ly no se resuelven automáticamente, porque haría falta contactar con el servicio antes que tú; en la hoja para compartir puedes resolverlos con **Resolver**. |
| **Eliminar ID de compartir** | Elimina los ID de compartir que YouTube, Spotify, Instagram, TikTok y X añaden a los enlaces al compartirlos, como `si` o `igsh`. Solo se aplica en esos sitios, porque los mismos nombres cortos significan otra cosa en otras webs. Desactivado por defecto. Funciona en Safari, en la hoja para compartir y en Atajos. |
| **Mantener los enlaces en Safari** | Fuerza que los enlaces de los dominios configurados se abran en Safari en lugar de saltar a la app instalada. Incluye una lista por dominio con Instagram, X (Twitter), YouTube, TikTok, Reddit, LinkedIn, Pinterest y Spotify. Todas las entradas están desactivadas por defecto. También puedes añadir dominios personalizados. |

#### Ajustes adicionales

| Tweak | Qué hace |
|-------|----------|
| **Desactivar los límites de zoom de la página** | Quita las restricciones de zoom en sitios poco amigables con el móvil. |
| **Forzar modo oscuro** | Aplica una inversión inteligente de colores para crear temas oscuros en cualquier web. Conserva imágenes y vídeos mientras transforma textos y fondos. |
| **Desactivar animaciones** | Reduce o elimina las animaciones y transiciones CSS. Útil para accesibilidad y concentración. |

#### Avanzado (puede afectar a algunos sitios)

En la app, esta sección aparece plegada. Si alguno de sus interruptores está activado, muestra cuántos.

| Tweak | Qué hace |
|-------|----------|
| **Permitir selección y copia de texto (evitar bloqueos del sitio)** | Reactiva la selección, la copia, el pegado y el menú contextual en los sitios que intentan bloquearlos. Si los menús de una app web fallan con esta opción activada, pausa Trackless Links en ese sitio. |
| **Permitir arrastrar y soltar / arrastre de texto** | Restaura el comportamiento por defecto de arrastrar texto y archivos en sitios que lo bloquean. |
| **Forzar barras de desplazamiento visibles** | Hace que las barras de scroll estén siempre visibles en lugar de ocultarse. Puede entrar en conflicto con algunos diseños. |
| **Bloquear window.close()** | Impide que las webs cierren tu pestaña o ventana mediante JavaScript. |

### ¿Cómo activo los tweaks?

1. Ve a la pestaña **Ajustes**
2. Explora las opciones disponibles
3. Activa o desactiva cada tweak
4. Los cambios se aplican al instante

Los interruptores que pueden afectar a algunos sitios están en la sección **Avanzado (puede afectar a algunos sitios)**, cerca del final. Aparece plegada; tócala para desplegarla. **Restaurar valores predeterminados**, al final de la pestaña, restablece todos los ajustes (consulta **¿Cómo restablezco todos los ajustes?**).

### ¿Cómo restablezco todos los ajustes?

Al final de la pestaña **Ajustes**, toca **Restaurar valores predeterminados** y confirma. Se desactivan todos los ajustes, incluida la gestión de avisos de cookies, y la velocidad predeterminada vuelve a 1,0×. La búsqueda en archivos se vuelve a activar. Los filtros, las redirecciones, los servicios de archivo y los dominios de «Abrir en Safari» no cambian.

### ¿Por qué un tweak no funciona en una web concreta?

Algunas webs combaten activamente las modificaciones. Si un tweak no funciona:

- Puede que el sitio use técnicas anti-modificación agresivas
- Prueba a desactivar otras extensiones para descartar conflictos
- Si Trackless Links hace que el sitio deje de funcionar, ponlo en pausa allí (consulta **Un sitio web no funciona bien con Trackless Links** en Solución de problemas)
- Reporta el problema en GitHub. Mejoramos la compatibilidad continuamente.

### ¿Cuál es la diferencia entre "Mostrar siempre los controles de reproducción" y "Bloquear reproducción automática"?

- **Mostrar siempre los controles de reproducción**: Muestra los controles estándar de vídeo y audio aunque la web los oculte
- **Bloquear reproducción automática**: Detiene los vídeos y el audio que empiezan sin tu intervención

Puedes usarlos juntos para máximo control.

### ¿Cómo uso Imagen dentro de imagen en YouTube y en Safari?

Con **Ajustes** → **Controles multimedia** → **Activar Imagen dentro de imagen** activado (opcional, desactivado por defecto), Trackless Links te permite iniciar Imagen dentro de imagen con un toque en YouTube y en cualquier página con vídeo en Safari:

- **Botón directo en el reproductor de YouTube**: toca el nuevo botón de PiP directamente en los controles del reproductor de YouTube en iPhone, iPad o Mac.
- **Botón universal en la ventana emergente de Safari**: en cualquier página web con un vídeo, abre la ventana emergente de Trackless Links en Safari y toca **Imagen en imagen** (o **Salir de imagen en imagen**).

En YouTube también puedes deslizar hacia la pantalla de inicio o bloquear el dispositivo para iniciar Imagen dentro de imagen automáticamente, o mantener pulsado el vídeo durante medio segundo.

---

## Credibilidad de la fuente

### ¿Qué es la credibilidad de la fuente?

La credibilidad de la fuente es un sistema opcional de avisos que te ayuda a identificar webs conocidas por desinformación, fake news o teorías conspirativas antes de perder el tiempo en ellas.

Trackless Links usa **[CRED-1](https://github.com/aloth/cred-1)**, un conjunto de datos de investigación abierto con dominios señalados, procedente del trabajo académico sobre desinformación ([artículo](https://doi.org/10.2139/ssrn.6448466)). Cuando está activo, Safari puede mostrar un banner de aviso antes o durante tu visita a esos sitios.

### ¿La credibilidad de la fuente está activa por defecto?

No. La credibilidad de la fuente está **desactivada por defecto**.

Puedes activarla cuando quieras en la pestaña **Credibilidad**. La función opcional **Auto-actualización de CRED-1** también está desactivada por defecto y debe habilitarse por separado.

### ¿Cómo funcionan las auto-actualizaciones de CRED-1?

Si activas las auto-actualizaciones de CRED-1, Trackless Links comprobará periódicamente si hay una nueva versión publicada de CRED-1 y actualizará el conjunto de datos en tu dispositivo.

Detalles importantes:
- Las auto-actualizaciones son **opt-in**
- La app sigue incluyendo un conjunto CRED-1 empaquetado para que la credibilidad de la fuente funcione sin descarga inicial
- Las comprobaciones y consultas se mantienen **en el dispositivo** durante la navegación normal; Trackless Links no envía tu historial a ningún sitio
- Puedes desactivar las auto-actualizaciones cuando quieras desde la pestaña **Credibilidad**

## Búsqueda en archivos

### ¿Qué es la búsqueda en archivos?

La web no es permanente. Hay páginas que se borran, artículos que se modifican y webs enteras que desaparecen. La Wayback Machine del Internet Archive y servicios similares conservan instantáneas de la web, creando un registro histórico de lo que existía en cada momento.

La búsqueda en archivos te da acceso instantáneo a esas versiones conservadas:

- Encuentra contenido borrado o ve cómo era una página antes de cambiar
- Accede a páginas cuando un sitio está caído temporalmente
- Investiga cómo han evolucionado las webs y sus afirmaciones a lo largo del tiempo
- Verifica citas y referencias que podrían haber sido alteradas

### ¿Cómo busco en un archivo?

**Desde Safari:**
1. Abre el menú de la página en la barra de direcciones de Safari. En el Mac, usa la barra de herramientas de Safari.
2. Selecciona **Trackless Links** o **Trackless Links Pro**.
3. Toca el servicio de archivo que quieras (por ejemplo, Wayback Machine)
4. La página actual se buscará en ese archivo

**Desde cualquier app (Hoja para compartir):**
1. Comparte un enlace desde cualquier app
2. Toca **Trackless Links**
3. Toca **Abrir en Wayback Machine** u otro servicio de archivo que tengas activado

### ¿Puedo añadir más servicios de archivo?

Sí. Puedes añadir servicios personalizados:

1. Ve a **Tweaks**, luego **Búsqueda en archivos** y luego **Configurar servicios**
2. Toca **+** para añadir un servicio
3. Introduce el patrón URL del servicio
4. El servicio ya está disponible en el popup

### ¿Debería activar "Quitar parámetros de consulta"?

Recomendado: Sí. Esta opción elimina los códigos de seguimiento y otros parámetros antes de buscar en los archivos, lo que suele dar mejores coincidencias. Desactívala solo si necesitas buscar una URL con parámetros específicos intactos.

---

## Atajos de Siri y botón de acción

### ¿Qué atajos de Siri están disponibles?

Trackless Links incluye cinco acciones listas para usar en Atajos:

| Acción | Qué hace |
|--------|----------|
| **Limpiar URL** | Elimina los parámetros de seguimiento de una URL |
| **Verificar credibilidad** | Consulta un dominio en el conjunto de datos CRED-1 |
| **Limpiar y verificar** | Limpia la URL y comprueba su credibilidad en un solo paso |
| **Limpiar todos los enlaces** | Limpia múltiples URL a la vez |
| **Abrir en archivo** | Busca la página actual en un servicio de archivo web |

Para automatizar la limpieza de mensajes en Atajos, usa **Limpiar todos los enlaces en texto**. La acción devuelve el texto con los enlaces limpios.

### ¿Cómo accedo más rápido a la verificación de enlaces o al escáner QR?

En dispositivos compatibles con iOS o iPadOS 18 o posterior, añade **Verificar enlace** o **Escáner QR seguro** al centro de control o a la pantalla de bloqueo, o asigna uno de estos controles al botón de acción.

### ¿Cómo configuro el botón de acción?

Para ejecutar un atajo en un iPhone con botón de acción:

1. Abre **Ajustes → Botón de acción**
2. Desplázate hasta **Atajo**
3. Selecciona cualquier acción de Trackless Links (p. ej., “Limpiar URL”)
4. Pulsa el botón de acción para ejecutarla al instante

### ¿Puedo crear flujos de trabajo personalizados con Atajos?

Sí. Las cinco acciones están disponibles en la app Atajos de Apple. Puedes combinarlas con otras apps para crear automatizaciones: por ejemplo, limpiar una URL y enviarla por Mensajes, o limpiar el portapapeles cada mañana.

### ¿Funcionan los atajos sin abrir la app?

Un atajo puede limpiar una URL en segundo plano. Los controles **Verificar enlace** y **Escáner QR seguro** abren la app para que puedas revisar el resultado.

---

## Bloqueo de banners de cookies y consentimiento

### ¿Cómo funciona el bloqueo de banners de cookies?

Trackless Links usa un enfoque de doble capa:

1. **Bloqueador de contenido nativo** - Safari oculta los banners en la capa de renderizado antes de que la página termine de cargarse. Sin sobrecarga de JavaScript.
2. **Respaldo con JavaScript** - Para los banners que el bloqueador de contenido no detecta, un script ligero los identifica y elimina tras cargar la página.

Esta combinación cubre cientos de banners de cookies y consentimiento en toda la web.

### ¿Cuáles son los tres modos?

| Modo | Comportamiento |
|------|----------------|
| **Off** | Sin intervención sobre los banners de cookies |
| **Solo ocultar** | Oculta visualmente los banners sin pulsar nada |
| **Rechazar automáticamente** | Pulsa automáticamente “Rechazar todo” o “Solo esenciales” y oculta los banners restantes |

### ¿Esto ralentiza la carga de las páginas?

No. El bloqueador de contenido nativo actúa en la capa de renderizado de Safari: es más rápido que las soluciones basadas en JavaScript porque los banners se ocultan antes de aparecer. No hay penalización de rendimiento.

### Un banner de cookies no está siendo bloqueado. ¿Qué puedo hacer?

Algunos banners tienen implementaciones poco habituales. Puedes:

- Asegurarte de que la gestión de banners esté **activada** (revisa la pestaña Tweaks)
- Cambiar al modo **Rechazar automáticamente** si estás usando “Solo ocultar”
- Reportar el sitio en GitHub: actualizamos las reglas de bloqueo regularmente

### ¿Es lo mismo que el bloqueo de cookies “Experimental” de versiones anteriores?

Esta función estaba etiquetada como “Experimental” en versiones anteriores. Desde entonces se ha mejorado significativamente con un motor de bloqueador de contenido nativo y ahora es una función estable y totalmente soportada.

---

## Seguridad de enlaces y códigos QR seguros

### ¿Cómo compruebo un enlace sin abrirlo?

En el iPhone o iPad, ve a **Resumen** → **Verificar enlace**. Copia una dirección web, un mensaje con enlaces o una imagen con un código QR y toca **Pegar y verificar**. Revisa la dirección antes de decidir si quieres abrirla.

La limpieza de enlaces y la detección de indicios de phishing se realizan en tu dispositivo. En el iPhone y el iPad, **Verificar enlace** solo lee el portapapeles cuando decides pegar algo.

### ¿Cómo conservo un parámetro para un solo enlace?

En el iPhone o iPad, compara el enlace original con el limpio. Abre **Detalles del enlace** para ver qué se ha eliminado y qué se ha conservado, como el punto de inicio de un vídeo. Toca **Conservar esta vez** junto a un parámetro eliminado para recuperarlo solo en ese enlace sin modificar los filtros.

### ¿Puedo limpiar varios enlaces sin tener que reescribir el mensaje?

Sí. Pega el mensaje completo en **Verificar enlace** en el iPhone o iPad. Revisa cada enlace por separado y toca **Copiar texto**. El resto del texto y los saltos de línea se conservan.

### ¿Cómo funciona la comprobación de seguridad de enlaces en el dispositivo?

Cada vez que inspeccionas un enlace en la hoja para compartir, escaneas un código QR o pruebas una URL dentro de Trackless Links (en iPhone, iPad o Mac), la app analiza automáticamente el destino directamente en tu dispositivo en busca de señales habituales de phishing:

- **Suplantación de marcas** en dominios no relacionados
- **Dominios engañosos / Punycode** (`xn--...`), distinguiendo con precisión las direcciones web internacionales legítimas
- **URL con dirección IP directa** en lugar de nombres de dominio normales
- **Trucos de prefijo de inicio de sesión** (`https://trusted.com@evil.example`)
- **Dominios de nivel superior sospechosos** usados con frecuencia en campañas de phishing
- **Conexiones HTTP sin cifrar**

Una advertencia señala posibles indicios de phishing. Que no aparezca ninguna no garantiza que el enlace sea seguro. La comprobación es local. Para un enlace corto individual, **Resolver** consulta al acortador sin cookies. No se consultan los enlaces cortos incluidos en un mensaje.

### ¿Cómo escaneo un código QR o una captura de pantalla de forma segura?

Para evitar el phishing por QR ("quishing"), Trackless Links te permite inspeccionar cualquier código QR antes de que Safari lo abra:

1. **Cámara (iPhone y iPad):** Abre **Resumen** y toca **Escáner QR seguro** para escanear un código QR directamente
2. **Fotos o capturas de pantalla (iPhone y iPad):** Toca **Compartir** en cualquier foto o captura que contenga un código QR y elige **Trackless Links**
3. **Mac (Trackless Links Pro):** Arrastra o abre una captura de QR directamente desde **Resumen**

Trackless Links decodifica el código QR en el dispositivo, muestra el destino real, ejecuta la comprobación de seguridad de enlaces, te permite resolver enlaces cortos con un toque y elimina los parámetros de seguimiento antes de que elijas **Limpiar y copiar** o **Limpiar y abrir en Safari**.

### ¿Cómo comparto un enlace como código QR limpio?

Al compartir un enlace desde cualquier app en iPhone, iPad o Mac (Trackless Links Pro), abre la hoja para compartir, elige **Trackless Links** y selecciona **Compartir como QR limpio**. En Mac también puedes crear códigos QR limpios directamente desde **Resumen**. Trackless Links genera localmente en tu dispositivo un código QR estático y sin rastreadores que puedes mostrar o copiar como imagen con un toque.

---

## Integración con la hoja para compartir

### ¿Cómo uso la hoja para compartir para limpiar enlaces?

Cuando compartes enlaces desde otras apps, los parámetros de seguimiento van con ellos. La extensión para la hoja para compartir te permite limpiar los enlaces antes de compartirlos:

1. En cualquier app (Safari, Reddit, X, etc.), toca el botón **Compartir**
2. Toca **Trackless Links** (o **Trackless Links Pro**) en la fila de apps. Si no aparece, toca **Más** y actívala
3. Toca **Limpiar y copiar** para copiar el enlace limpio al portapapeles, o **Limpiar y abrir en Safari** para abrirlo sin rastreadores

Encima de los botones, una línea te indica lo que ha encontrado Trackless Links: los rastreadores que elimina, que el enlace ya está limpio o que un enlace corto como t.co o bit.ly oculta su destino. Si el enlace solo lleva un ID de compartir y **Eliminar ID de compartir** está desactivado, la línea también lo indica. Para enlaces cortos, consulta **¿Puede Trackless Links mostrar adónde lleva un enlace corto?**

Si compartes un texto con varios enlaces, como un mensaje o una nota, toca **Limpiar y copiar texto**. Se limpian todos los enlaces y el texto queda exactamente igual.

Ahora puedes compartir un enlace limpio que no revela dónde lo has encontrado ni rastrea a quien haga clic. Si **Eliminar ID de compartir** está activado, también se eliminan ID como `si` o `igsh`.

La extensión para compartir está disponible en iPhone, iPad y Mac (con Trackless Links Pro, directamente desde Mail, Mensajes, Notas y otras apps de Mac). En Mac, actívala si es necesario en **Ajustes del Sistema → Ítems de inicio de sesión y extensiones → Compartir**.

### ¿Puede Trackless Links mostrar adónde lleva un enlace corto?

Sí, en la hoja para compartir en iPhone, iPad y Mac, y a petición en el Inspector de enlaces de Mac (Trackless Links Pro). Comparte un enlace de t.co, bit.ly, TikTok (vm.tiktok.com) o Reddit con Trackless Links y toca **Resolver**. Trackless Links pregunta una vez al acortador adónde lleva el enlace, sin cookies, y muestra el destino sin rastreadores. No se contacta con el sitio de destino hasta que lo abres. **Limpiar y copiar** y **Limpiar y abrir en Safari** usan después el destino.

Si no hay conexión, el enlace corto queda como está y puedes tocar **Reintentar**.

Después de la primera vez, Trackless Links te pregunta si quieres resolver los enlaces cortos automáticamente. Puedes cambiarlo más tarde en **Ajustes** → **Privacidad y limpieza** → **Enlaces cortos**. Solo se aplica a la hoja para compartir y a Atajos.

La extensión de Safari nunca resuelve enlaces cortos. Consultar de antemano todos los enlaces cortos de una página le diría al acortador qué enlaces hay, aunque nunca los abras.

### ¿Puedo compartir a archivos desde otras apps?

Sí. Usa la misma hoja para compartir:

1. Toca **Compartir** en cualquier enlace
2. Toca **Trackless Links**
3. En **O abrir en**, toca **Abrir en Wayback Machine** u otro servicio de archivo que tengas activado
4. Safari abrirá los resultados del archivo para ese enlace

---

## Sincronización con iCloud

### ¿Cómo funciona la sincronización con iCloud?

Tus ajustes de privacidad viajan contigo. Al activar la sincronización con iCloud, tu configuración se sincroniza automáticamente entre iPhone, iPad y Mac mediante tu cuenta personal de iCloud:

- **Filtros** (parámetros de seguimiento)
- **Redirecciones** (reglas personalizadas y estado)
- **Tweaks** (todos los ajustes)
- **Servicios de archivo** (los que has configurado)

Las estadísticas de privacidad (como el número de rastreadores bloqueados) se mantienen específicas de cada dispositivo y no se sincronizan. Los sitios en pausa también se quedan en el dispositivo en el que los pausaste.

### ¿Tengo que activar la sincronización con iCloud?

Es opcional. La sincronización con iCloud está desactivada por defecto. Para activarla:

1. Ve a **Ajustes** en la app
2. Busca **Sincronización con iCloud**
3. Actívala

Tus ajustes se sincronizarán entre todos los dispositivos conectados a la misma cuenta de iCloud.

### Mis cambios no se sincronizan entre dispositivos. ¿Qué pasa?

Comprueba lo siguiente:

- ¿Está la sincronización con iCloud **activada** en ambos dispositivos?
- ¿Están ambos dispositivos conectados a la **misma cuenta de iCloud**?
- ¿Está iCloud Drive activado en **Ajustes del Sistema** (Mac) o **Ajustes** (iOS)?
- ¿Tienen ambos dispositivos conexión a internet?
- Prueba a forzar el cierre y reabrir la app

Si la sincronización sigue sin funcionar, prueba a desactivarla y volverla a activar.

### ¿Puedo usar Trackless Links sin iCloud?

Sí. La sincronización con iCloud es totalmente opcional. La app funciona perfectamente guardando todos los ajustes de forma local en cada dispositivo.

---

## Trucos y consejos

### ¿Cómo veo qué parámetros de seguimiento se han eliminado?

Consulta las **Estadísticas** del panel principal. Allí verás:
- Total de URLs limpiadas
- Redirecciones aplicadas

Al compartir un enlace con Trackless Links, la línea encima de los botones indica los rastreadores que se eliminarán.

En Safari en el iPhone o iPad, abre el menú de Trackless Links para ver cuántos parámetros coinciden con tus filtros. Si cambia el enlace, toca **Copiar enlace limpio** para copiar el resultado.

### ¿Puedo exportar mis ajustes?

Los ajustes permanecen en tu dispositivo a menos que actives la sincronización con tu cuenta personal de iCloud.

### ¿Trackless Links ralentiza la navegación?

No. La extensión es extremadamente ligera y procesa las URLs en milisegundos antes de que las páginas terminen de cargar. No notarás impacto en el rendimiento.

### ¿Puedo usar Trackless Links con otras extensiones de Safari?

Sí. Trackless Links está pensada para coexistir con otras extensiones. Si notas conflictos, prueba a ajustar el orden de ejecución en los ajustes de extensiones de Safari.

### ¿Cuál es la diferencia entre Trackless Links y Trackless Links Pro?

| Función | Trackless Links | Trackless Links Pro |
|---------|----------------|---------------------|
| iPhone y iPad | Sí | Sí |
| App para Mac | No | Sí |
| Sincronización iCloud | Sí | Sí |
| Precio | Compra única (solo iOS) | Compra universal (todas las plataformas) |

Trackless Links Pro es una compra universal. Cómprala una vez y úsala en iPhone, iPad y Mac.

---

## Solución de problemas

### No encuentro la extensión en Safari

Asegúrate de que:
- Has instalado la app desde el App Store
- Has abierto la app al menos una vez
- Buscas la extensión con el nombre de la app que has instalado: **Trackless Links** o **Trackless Links Pro**

### Los enlaces no se limpian

Comprueba:
- ¿Está la extensión **activada** en Safari?
- ¿Concediste los permisos necesarios?
- ¿Hay filtros **activos** en la pestaña Filtros?
- ¿Está Trackless Links en pausa en este sitio? Abre Trackless Links en Safari y toca **Reanudar en este sitio**, o en la configuración de la app, en **Sitios en pausa**, toca **Reanudar**

### Mi redirección personalizada no funciona

- Revisa la sintaxis del patrón (prueba primero con una coincidencia exacta)
- Asegúrate de que la regla está **activa**
- Comprueba que ninguna otra regla coincide antes (el orden importa)

### Un sitio web no funciona bien con Trackless Links

Pon Trackless Links en pausa en ese sitio:

1. Abre el sitio en Safari
2. Abre el menú de la página en la barra de direcciones de Safari. En el Mac, usa la barra de herramientas de Safari. Selecciona **Trackless Links** o **Trackless Links Pro**.
3. Toca **Pausar en este sitio**. La página se vuelve a cargar

En un sitio en pausa, Trackless Links no limpia enlaces, no aplica ajustes ni oculta avisos. La pausa también cubre los subdominios del sitio. Para deshacerla, toca **Reanudar en este sitio** en el mismo lugar, o en la configuración de la app, en **Sitios en pausa**, toca **Reanudar**.

Los sitios en pausa se guardan en cada dispositivo y no se sincronizan con iCloud. El aviso de credibilidad de la fuente sigue apareciendo en los sitios en pausa, porque solo avisa y no cambia la página.

Si sabes qué ajuste causa el problema, también puedes desactivar solo ese ajuste en la pestaña **Ajustes**.
