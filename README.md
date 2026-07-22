# ¿Genera o rompe confianza?

Actividad interactiva para descubrir **qué formas de comunicar construyen la confianza y cuáles la erosionan**. En lugar de explicarlo, lo hace ver: se presentan situaciones reales de la vida comunitaria y cada persona decide si esa manera de comunicar genera confianza o la rompe.

Archivo: `genera-o-rompe-confianza.html` · Herramienta web autónoma (un solo archivo, sin dependencias que instalar).

Idea de fondo: la confianza no se construye con grandes discursos, sino en **gestos pequeños y concretos** al comunicar.

---

## Qué es

Un recorrido por **14 microsituaciones** de vida comunitaria y congregacional, una a una. En cada caso se vota entre tres opciones:

- **Genera confianza**
- **Depende** (según cómo)
- **La rompe**

Al elegir, se revela la **lectura**, el **mecanismo** en juego (confidencialidad, transparencia, coherencia…) y una **pregunta para debatir**. Al final, una **síntesis** reúne los gestos que construyen confianza —los que el grupo habrá ido descubriendo—.

No es un test: no hay puntuación. La reacción tras cada voto es suave y sin nota, y los casos ambiguos se celebran como lo que son —el terreno del mejor debate—.

## Para quién

Formación en comunicación interna, comunidades y equipos. Funciona en dos modos:

- **En grupo:** proyectado. Votan a mano alzada *antes* de revelar; el momento de oro es el silencio entre el voto y la clave.
- **Individual:** cada persona avanza a su ritmo.

## Cómo usarlo

- **Abrir en local:** doble clic en `genera-o-rompe-confianza.html` → se abre en el navegador.
- **En una sesión:** publícalo en línea (ver más abajo) y comparte el enlace o un código QR.
- **Guía del facilitador:** el botón *Imprimir / Guardar PDF* deja los casos con sus claves y preguntas como guion.

> URL publicada: _(pégala aquí cuando la subas a Netlify)_
> Al publicarla, genera su código QR con esa dirección.

## Estructura de la actividad

Los 14 casos están equilibrados a propósito:

- **5 que generan** confianza (claros).
- **5 que la rompen** (claros).
- **4 ambiguos** —suavizar en exceso, consultar sin escuchar, mediar/triangular, corregir en público—. Son los que abren la mejor conversación.

Cada caso lleva asociado un **mecanismo**: el principio concreto que está en juego (confidencialidad, transparencia, fiabilidad, coherencia, reconocer el error, escucha previa, dar retorno, presencia, claridad sobre los límites, hablar con la persona en vez de de la persona…).

## La síntesis final

Reúne, de forma inductiva, **diez gestos que construyen confianza** (los que han ido apareciendo en los casos) y su reverso. Después ofrece **dos lentes** para ordenar lo vivido y cierra con una pregunta para llevarse. Las dos lentes son:

- **La ecuación de la confianza** — credibilidad + fiabilidad + cercanía, dividido entre el interés propio.
- **BRAVING** (Brené Brown) — siete ingredientes: límites, fiabilidad, responsabilidad, discreción, integridad, no-juicio y generosidad.

> Nota: ambas son marcos divulgados y reconocidos, incluidos como referencia para nombrar lo que el grupo ya habrá descubierto, no como fuentes académicas. Si vas a proyectar la atribución de *BRAVING* a Brené Brown en un material formal, conviene confirmar el desglose de las siete siglas en su libro *Dare to Lead*.

## Personalizar

Casi todo vive en el bloque `<script>` del propio archivo:

- **Los casos:** array `CASES`. Cada caso tiene el texto (`t`), su lectura (`tipo`: `genera` / `matiz` / `rompe`), el mecanismo (`mech`), la explicación (`ex`) y la pregunta de debate (`q`).
- **Los gestos de la síntesis:** array `PRINCIPLES`.
- **Etiquetas de las opciones:** objeto `TIPO_LABEL`.

Las **dos lentes** de la síntesis están en el HTML (no en el script): edita el bloque `<div class="lens">` para cambiarlas o quitarlas.

**Colores y tipografía:** variables `:root` al principio del CSS (`--genera`, `--matiz`, `--rompe`, `--accent`, etc.).

Si añades o quitas casos, no hace falta tocar nada más: el contador y la barra de progreso se ajustan solos.

## Publicar y compartir

Rápido y gratis con **Netlify Drop**: arrastra el archivo a `app.netlify.com/drop` y obtienes una URL al instante. También sirven GitHub Pages, Cloudflare Pages o tu propio WordPress. Con la URL, genera un **código QR** para proyectar en la sesión.

## Privacidad

La herramienta **no guarda ni envía nada**. Todo ocurre en el navegador de cada persona; los votos no se registran en ningún sitio y desaparecen al cerrar la página. No hay servidor, cuentas ni registro.

## Uso

Libre para formación. Adáptalo, tradúcelo o intégralo en tus materiales según lo necesites.
