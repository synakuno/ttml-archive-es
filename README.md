<div align="center">

# ✦ `ttml-archive-es`

**Word-by-word TTML lyrics with Spanish translations, lossless-checked timing & strict quality control.**  
*Letras sincronizadas palabra a palabra en TTML con traducción al castellano, revisadas frente a fuentes sin pérdida y filtro de calidad.*

![Format](https://img.shields.io/badge/Format-TTML%20(Word--by--Word)-7c3aed?style=flat-square)
![Language](https://img.shields.io/badge/Translation-Castilian%20Spanish-2ea44f?style=flat-square)
![Timing](https://img.shields.io/badge/Timing-Lossless--Checked-0969da?style=flat-square)
![Quality](https://img.shields.io/badge/QA-Strict%20Control-orange?style=flat-square)

[🇪🇸 Español](#espanol) · [🇬🇧 English](#english) · [📱 Apps compatibles](#apps) · [🤝 Contribuir](#contribuir)

</div>

---
<a name="espanol"></a>

## 🇪🇸 Español

Biblioteca curada de letras sincronizadas **palabra a palabra en formato TTML** (pensadas principalmente para **BetterLyrics**), con **traducción al castellano**, creadas desde cero o refinadas sobre bases existentes frente a audio sin pérdida (`FLAC` / `CD`) y abierta a contribuciones de la comunidad hispanohablante.

> 💡 **¿No buscas traducción al castellano?** Aunque el español es parte central del archivo, cualquiera puede aprovechar la sincronización palabra a palabra y las mejoras internas del `.ttml` simplemente desactivando la traducción en su reproductor.

### ❓ ¿Qué es un archivo `.ttml`?

**TTML** (*Timed Text Markup Language*) es un estándar basado en XML que, aplicado a la música, supera con creces al formato `.lrc` tradicional:

- **⏱️ Precisión por palabra o sílaba:** Cada palabra tiene su marca exacta de inicio y fin (efecto fluido tipo Apple Music), en lugar de iluminar solo la línea entera.
- **🎤 Voces múltiples y coros:** Soporta etiquetas nativas para duetos (`v1` / `v2`) y voces de fondo (*background vocals* / `v1000`), diferenciando visualmente quién canta en cada momento.
- **🌐 Traducciones y lecturas integradas:** Permite guardar la letra original, el *romaji* y la traducción en el mismo archivo sin romper la sincronización.

### ✨ ¿Qué hay en este archivo?

- **🎵 Sincronización palabra a palabra (`TTML`):** Tiempos trabajados con precisión para seguir las frases, pausas y matices vocales.
- **🛠️ Creación y pulido:** Archivos hechos desde cero o corregidos a fondo sobre borradores previos para arreglar desfases, erratas o lecturas.
- **🌐 Traducción al castellano:** Adaptaciones cuidadas para sonar naturales y respetar el tono de cada tema.
- **🗂️ Estructura limpia:** Organización por artista o franquicia y álbum.

<details>
<summary><b>📚 Ver catálogo actual del repositorio</b></summary>
<br>

- **Bludgeoning Angel Dokuro-chan** — «Bokusatsu Tenshi Dokuro-chan» y «SURVIVE» (versión original y *Re-Mix Ver.*), de Chiba Saeko
- **Call of the Night (Yofukashi no Uta)** — Temas de *Creepy Nuts* (5 pistas)
- **Darling in the FranXX** — *Ending Theme Collection* e *insert songs*
- **GIRLS und PANZER** — «Katyusha» (versión de Katyusha y Nonna)
- **MALICE MIZER** — *La Meilleur Selection*, *Bara no Seidou* y más lanzamientos
- **mothy (Akuno-P)** — *Evils Theater* (álbum completo, 11 pistas), «Akuno Musume (Jazz Waltz Ver.)» y «Servant Of Evil» (versión en castellano de Miree)
- **Orange Lounge** — «LOVE IS ORANGE» (versión original de *beatmania IIDX* y versión larga de *marble*)
- **Saga DAYS (School Days)** — Repertorio vocal de la saga (34 pistas):
  - *School Days OP*, *School Days ED+* y *School Days Vocal Album*
  - *School Days Extras* *(carpeta recopilatoria para temas fuera de los tres discos principales: «Still I Love You ~Kuro Shinju ni Negai o~» de la ruta de Setsuna en School Days HQ, «Magical Heart Kokoro no Uta» del OVA Magical Heart Kokoro-chan, «Todokanu Omoi» de Sekai Days y «Zettai! Jiyuushin!! Kotonohasama ~Sono Ureita Yokogao~» de Kotonohasama Days)*
  - *Summer Days OST* (4 pistas vocales)
  - *Cross Days OST* (6 pistas vocales)
  - *Island Days OST* («Pradise ~Past Plus Parallel~», opening del juego de Nintendo 3DS)
- **Próximamente:** más lanzamientos de *mothy* y letras de otras franquicias y grupos.

</details>


### 📖 Cómo usar estos archivos

1. Abre el archivo `.ttml` que quieras en el repositorio y pulsa en el botón **Download raw file** (o clic derecho en `Raw` → *Guardar como...*).
2. **Para reproductores locales:** Guarda el `.ttml` en la misma carpeta que tu archivo de audio (`.flac`, `.alac`, `.wav`, `.mp3`, etc.) con el **mismo nombre exacto** que la canción.
3. **Para visualizadores (como BetterLyrics):** Apunta tu carpeta local de letras en los ajustes de la aplicación para que cargue automáticamente los `.ttml` locales por encima de las fuentes online.
4. **Versiones alternativas / *character covers*:** Si tienes versiones cantadas por otros personajes o mezclas que comparten exactamente el mismo *timing* y letra que la pista original (por ejemplo, los *character covers* de Sekai y Kotonoha en *School Days*), puedes vincular o duplicar el `.ttml` de la versión principal sin necesidad de un archivo aparte.

#### 🔎 ¿No te sale el `.ttml`?

Aunque el **nombre del archivo** en este repositorio esté romajizado para facilitar la navegación, los **metadatos internos** del `.ttml` suelen estar en su **escritura nativa** (japonés, etc.) para que las aplicaciones de letras puedan emparejarlo automáticamente tanto en plataformas de *streaming* como en ripeos locales.

Sin embargo, a veces las plataformas de *streaming* o ciertos ripeos usan títulos, artistas o nombres de álbum ligeramente distintos para la misma canción. Si tu reproductor no lo detecta, puedes abrir el `.ttml` con cualquier editor de texto (como el Bloc de notas) y **copiar o adaptar las etiquetas de título, artista y álbum** que aparecen al principio del archivo.

**Ejemplo real (*Torikago* — XX:me):**

```xml
<ttm:title>トリカゴ</ttm:title>
<amll:meta key="artists" value="XX:me" />
<amll:meta key="album" value="ダーリン・イン・ザ・フランキス エンディング集 vol.1" />
```

Si en tu reproductor o servicio de *streaming* la canción figura como `Torikago` o con otro nombre de álbum, solo tienes que igualar esos campos en el `.ttml` (o renombrar el archivo local para que coincida exactamente con tu pista) y guardar los cambios en **UTF-8**.

### 🗂️ Estructura de carpetas

La organización se adapta según el tipo de lanzamiento: por **artista** para discografías musicales o por **serie / franquicia** en el caso de bandas sonoras de anime, videojuegos o novelas visuales.

```text
ttml-archive-es/
├── Artista/
│   └── Álbum/
│       └── 01 - Canción.ttml
└── Serie o Franquicia/
    └── Álbum o OST/
        └── 01 - Canción.ttml
```

<a name="contribuir"></a>

### 🤝 ¿Cómo enviar un aporte?

Si creas o mejoras `.ttml` en castellano y quieres sumarlos al archivo, puedes hacerlo por cualquiera de estas dos vías:

- **Vía Issue (más sencilla):** Abre un **[Issue](https://github.com/synakuno/ttml-archive-es/issues)** indicando **artista**, **canción**, **álbum** (y la versión/edición si hay varias) y adjunta o pega el archivo `.ttml` codificado en **UTF-8**.
- **Vía Pull Request (si sabes usar Git):** Haz un *fork* del repositorio, añade o corrige los archivos respetando la estructura de carpetas y abre un **Pull Request** hacia `main`.

#### 📋 Reglas y control de calidad

Todo envío se revisa antes de entrar al repositorio siguiendo estas normas:

- **⏱️ Sincronización precisa:** *Timing* palabra a palabra limpio y sin desfases evidentes, comprobado frente a una fuente fiable (`FLAC` / `CD` / máster oficial).
- **🎤 Convención de agentes vocales (`ttm:agent`):** Cuando la canción lo requiera, separa las voces usando `v1` para la voz principal, `v2` (o `v3` en tríos) para segundas voces, réplicas, ecos o ganchos en otro idioma, y `v1000` para coros o estribillos grupales.
- **📝 Letra y *romaji*:** Sin erratas groseras ni lecturas sacadas de la manga.
- **🌐 Traducción natural:** Castellano fluido y coherente; nada de traducciones automáticas pegadas tal cual sin revisión humana.
- **🔥 Cero censura y fidelidad al original:** A diferencia de otros repositorios que censuran o suavizan el contenido, aquí **se permite el lenguaje soez, malsonante, explícito u oscuro** en las traducciones siempre que la canción original contenga ese lenguaje. Esta política defiende la **libertad de expresión** y el **respeto absoluto a la visión original del artista** *(no se censura nada, pero tampoco se aceptan insultos o vulgaridades gratuitas que no existan en la obra original)*.
- **🏷️ Créditos y transparencia:** Si has tomado como base un `.ttml` o sincronización previa de otro autor para pulirla o traducirla, indícalo en el Issue o PR para acreditar correctamente el trabajo original.
- **📄 Formato válido:** Código XML/TTML limpio, bien estructurado y guardado en `UTF-8`.

> 🐛 **¿Hay algún error?** Si notas algún desfase, errata o fallo en alguna letra o traducción, abre un **[Issue](https://github.com/synakuno/ttml-archive-es/issues)** y coméntamelo para solucionarlo. Después de todo, soy humano y puedo cometer algún error.

> 🍎 **Tip para usuarios de Apple Music:** ¿Usas Apple Music y quieres tener en tu biblioteca música que no está disponible en su catálogo (como ocurre con *School Days* o *XX:me* en varios territorios)? Puedes importar tus propios ripeos en formato **`ALAC`** o **`MP3`** (además de `AAC`, `WAV` o `AIFF`; si los tienes en `FLAC`, conviértelos antes a `ALAC` para conservar la calidad sin pérdida) a través de la **aplicación de Apple Music para ordenador** (Windows o macOS). Con tu suscripción activa y teniendo marcada la opción **Sincronizar biblioteca** en los ajustes, Apple subirá las pistas a su nube sin coste adicional para que puedas escucharlas en todos tus dispositivos.
>
> Aunque Apple Music no lee archivos `.ttml` externos de forma nativa, si reproduces esas pistas subidas desde Apple Music en **Windows (junto a BetterLyrics)** o en **Android (junto a AirLyrics)**, ambos visualizadores reconocerán la canción automáticamente y te mostrarán las letras sincronizadas de este repositorio (solo asegúrate de que las etiquetas de título, artista y álbum de tus archivos coincidan con los metadatos del `.ttml`). **De hecho, esto es justo lo que hago yo desde hace bastante tiempo y va genial.**

### ⚖️ Aviso legal y de derechos

Este repositorio **no aloja archivos de audio** ni reclama la autoría de las obras originales, que pertenecen a sus respectivos compositores, intérpretes y sellos. Las condiciones indicadas aplican al trabajo de sincronización y traducción recopilado aquí.

---

<a name="english"></a>

## 🇬🇧 English

A curated library of **word-by-word `TTML` lyrics** (primarily aimed at **BetterLyrics**) featuring **Spanish translations**, built from scratch or refined from existing sources against lossless audio (`FLAC` / `CD`) and open to contributions from the Spanish-speaking community.

> 💡 **Don't need Spanish translations?** Even though Spanish translations are a core part of the archive, anyone can still use the word-by-word timing and custom `TTML` enhancements simply by turning translations off in their player.

### ❓ What is a `.ttml` file?

**TTML** (*Timed Text Markup Language*) is an XML-based standard that goes far beyond classic `.lrc` lyric files:

- **⏱️ Word & syllable-level precision:** Every word carries its own start and end timestamp (smooth Apple Music-style playback) instead of line-only highlighting.
- **🎤 Multi-singer & background vocals:** Native support for duets (`v1` / `v2`) and background vocals (`v1000`), keeping overlapping lines visually distinct.
- **🌐 Built-in translations & readings:** Keeps original lyrics, *romaji*, and translations inside a single cleanly structured file.

### ✨ What's Inside

- **🎵 Word-by-word `TTML` sync:** Carefully timed lines and words aligned to follow vocals and phrasing.
- **🛠️ Creation & refinement:** Tracks authored from scratch or polished over existing drafts to fix timing, lyric, or reading issues.
- **🌐 Spanish translations:** Translations crafted to sound natural and stay true to each song's tone.
- **🗂️ Clean structure:** Files organized by artist or series/franchise and album.

<details>
<summary><b>📚 View current repository catalog</b></summary>
<br>

- **Bludgeoning Angel Dokuro-chan** — "Bokusatsu Tenshi Dokuro-chan" and "SURVIVE" (original and *Re-Mix Ver.*) by Chiba Saeko
- **Call of the Night (Yofukashi no Uta)** — Songs by *Creepy Nuts* (5 tracks)
- **Darling in the FranXX** — *Ending Theme Collection* & insert songs
- **GIRLS und PANZER** — "Katyusha" (Katyusha & Nonna version)
- **MALICE MIZER** — *La Meilleur Selection*, *Bara no Seidou*, and additional releases
- **mothy (Akuno-P)** — *Evils Theater* (full album, 11 tracks), "Akuno Musume (Jazz Waltz Ver.)", and "Servant Of Evil" (Miree's Spanish version)
- **Orange Lounge** — "LOVE IS ORANGE" (original *beatmania IIDX* version and long version from *marble*)
- **Saga DAYS (School Days)** — Vocal repertoire of the saga (34 tracks):
  - *School Days OP*, *School Days ED+*, and *School Days Vocal Album*
  - *School Days Extras* *(custom folder for tracks outside the three main releases: "Still I Love You ~Kuro Shinju ni Negai o~" from Setsuna's route in School Days HQ, "Magical Heart Kokoro no Uta" from the Magical Heart Kokoro-chan OVA, "Todokanu Omoi" from Sekai Days, and "Zettai! Jiyuushin!! Kotonohasama ~Sono Ureita Yokogao~" from Kotonohasama Days)*
  - *Summer Days OST* (4 vocal tracks)
  - *Cross Days OST* (6 vocal tracks)
  - *Island Days OST* ("Pradise ~Past Plus Parallel~", opening theme of the Nintendo 3DS game)
- **Coming soon:** more releases by *mothy*, plus tracks from other franchises and groups.

</details>

### 📖 How to Use

1. Open the desired `.ttml` file in this repository and click **Download raw file** (or right-click `Raw` → *Save link as...*).
2. **For local players:** Place the `.ttml` file in the same folder as your audio track (`.flac`, `.alac`, `.wav`, etc.) using the **exact same filename**.
3. **For visualizers (such as BetterLyrics):** Set your local lyrics directory in the app's settings so your local `.ttml` files take priority over online sources.
4. **Alternative versions / character covers:** If you have character-sung covers or mixes that share the exact same timing and lyrics as the main track (such as the Sekai and Kotonoha character covers in *School Days*), you can link or duplicate the main track's `.ttml` file directly.

#### 🔎 Can't get the `.ttml` to show up?

Even though **filenames** in this repository are romanized for easier browsing, the **internal metadata** inside each `.ttml` file is usually kept in its **native script** (Japanese, etc.) so lyric apps can automatically match it across both streaming platforms and local rips.

However, streaming services and certain rips sometimes use different titles, artist names, or album tags for the exact same track. If your player doesn't pick it up automatically, open the `.ttml` file with any text editor (such as Notepad) and **copy or adjust the title, artist, and album metadata** near the top of the file.

**Real example (*Torikago* — XX:me):**

```xml
<ttm:title>トリカゴ</ttm:title>
<amll:meta key="artists" value="XX:me" />
<amll:meta key="album" value="ダーリン・イン・ザ・フランキス エンディング集 vol.1" />
```

If your player or streaming platform lists the track as `Torikago` or uses a different album title, simply match those fields inside the `.ttml` (or rename the local file to match your audio track exactly) and save it in **UTF-8**.

### 🗂️ Folder Structure

Organization adapts to the release type: grouped by **artist** for standard discographies, or by **series / franchise** for anime, game, and visual novel soundtracks.

```text
ttml-archive-es/
├── Artist/
│   └── Album/
│       └── 01 - Track.ttml
└── Series or Franchise/
    └── Album or OST/
        └── 01 - Track.ttml
```

### 🤝 Submitting Contributions

If you create or improve `.ttml` files in Spanish and want to share them here, you can submit them in either of two ways:

- **Via Issue (easiest):** Open an **[Issue](https://github.com/synakuno/ttml-archive-es/issues)** stating the **artist**, **song**, **album** (plus the specific version/edition if applicable), and attach or paste the `.ttml` file encoded in **UTF-8**.
- **Via Pull Request (if you use Git):** Fork the repository, add or update the files following the folder structure, and open a **Pull Request** targeting `main`.

#### 📋 Rules & Quality Control

Every submission is reviewed before being merged into the repository under these guidelines:

- **⏱️ Accurate synchronization:** Clean word-by-word timing with no obvious drift, verified against a reliable audio source (`FLAC` / `CD` / official master).
- **🎤 Vocal agent convention (`ttm:agent`):** Where applicable, separate vocals using `v1` for lead vocals, `v2` (or `v3` for trios) for secondary vocals, replies, echoes, or foreign-language hooks, and `v1000` for choruses or group parts.
- **📝 Lyrics & *romaji*:** No major typos or fabricated readings.
- **🌐 Natural translation:** Fluent, consistent Spanish—unedited machine translations will not be accepted.
- **🔥 Zero censorship & artistic fidelity:** Unlike other repositories that censor or sanitize lyrics, **profanity, explicit, dark, or mature language is fully allowed** in translations whenever it is present in the original song. This policy stands for **freedom of expression** and **respecting the artist's original vision** *(nothing is censored, though gratuitous profanity not present in the original lyrics will not be accepted)*.
- **🏷️ Credits & transparency:** If you built upon an existing `.ttml` or timing file from another author to refine or translate it, please mention it in the Issue or PR so proper credit can be given.
- **📄 Valid format:** Clean, well-formed `TTML`/XML encoded in `UTF-8`.

> 🐛 **Found an error?** If you spot any timing drift, typo, or translation mistake, please open an **[Issue](https://github.com/synakuno/ttml-archive-es/issues)** and let me know so I can fix it. After all, I'm only human and I can make mistakes too.

> 🍎 **Tip for Apple Music users:** Using Apple Music and want to add tracks missing from its streaming catalog (such as *School Days* or *XX:me* in several regions)? You can import your own rips in **`ALAC`** or **`MP3`** format (as well as `AAC`, `WAV`, or `AIFF`—if your files are in `FLAC`, convert them to `ALAC` first to keep lossless quality) through the **Apple Music desktop app** (Windows or macOS). With an active subscription and **Sync Library** enabled in settings, Apple will upload those tracks to your cloud library at no extra cost so you can stream or download them across all your devices.
>
> Even though Apple Music does not natively load external `.ttml` files on its own, playing those cloud-uploaded tracks via Apple Music on **Windows (with BetterLyrics)** or **Android (with AirLyrics)** allows both visualizers to detect the track automatically and display the synced lyrics from this archive—just make sure your files' title, artist, and album tags match the `.ttml` metadata. **In fact, this is the exact setup I've been using myself for quite a while, and it works great.**

### ⚖️ Rights Notice

This repository **does not host audio files** and does not claim ownership of the original songs, which belong to their respective composers, performers, and labels. Terms apply to the synchronization and translation work collected here.

---

<a name="apps"></a>

## 📱 Apps compatibles / Compatible Apps

> 🔎 *Los archivos de este repositorio llevan la traducción (`x-translation`), el romaji (`x-roman`) y las voces (`ttm:agent`) dentro de cada línea, y no todas las apps leen las tres cosas. Lista revisada en diciembre de 2026 a partir del código o la documentación de cada app.* / *Files in this repository carry the translation (`x-translation`), romaji (`x-roman`), and vocals (`ttm:agent`) inside each line, and not every app reads all three. List reviewed in December 2026 from each app's code or documentation.*
>
> 💡 *Las aplicaciones y plugins listados a continuación permiten cargar archivos `.ttml` locales directamente desde tu dispositivo o servidor personal.* / *The apps and plugins listed below support loading local `.ttml` files directly from your device or personal server.*

<details open>
<summary><b>🇪🇸 Español — Ver apps compatibles con .ttml local (PC y Android)</b></summary>
<br>

#### 💻 PC (Windows / macOS / Linux)

| App / Plugin | ✅ Pros | ⚠️ Contras | Repo / Web |
| :--- | :--- | :--- | :---: |
| **BetterLyrics** *(Recomendado)* | • Soporte nativo para carpetas locales de `.ttml` con prioridad sobre fuentes online.<br>• Compatible por completo con el formato de este repositorio: palabra a palabra, traducción, *romaji* (`x-roman`) y separación de voces (`v1`, `v2`, `v1000`).<br>• Visualizador moderno en WinUI3/Win2D con animaciones fluidas estilo Apple Music, desenfoque dinámico y sincronización automática vía SMTC (funciona junto a Apple Music, Spotify, foobar2000, MusicBee, etc.).<br>• Con mi plugin **[Lyric Island](https://github.com/synakuno/lyric-island)**, la letra también se ve en una isla flotante sobre el escritorio. | • Exclusivo de Windows 10/11.<br>• No es un reproductor de audio independiente, sino un visualizador externo.<br>• Requiere configurar manualmente la ruta de tu carpeta local de letras y que los metadatos o nombres de archivo coincidan. | [GitHub](https://github.com/jayfunc/BetterLyrics) |
| **yourLyrics** | • **La opción más directa en macOS y Linux**, y también funciona en Windows. Gratuito y de código abierto.<br>• Muestra la letra de lo que suena en Spotify, Apple Music, el navegador u otro reproductor.<br>• Lee la traducción, el *romaji* y las voces (`v1`/`v2`) de los `.ttml` de este repositorio, palabra por palabra. | • El `.ttml` se añade canción por canción; la app lo recuerda.<br>• Trata los coros (`v1000`) como otra voz, sin centrarlos.<br>• En Linux necesita Qt 6.8 o posterior. | [GitHub](https://github.com/nurislamaibekuly/yourLyrics) |
| **Apple Music-like Lyrics (AMLL)** | • Motor de letras de referencia: lee por completo el formato de este repositorio, con duetos (`v1`/`v2`), coros (`v1000`), *romaji* y traducción.<br>• Lo usan plugins para otros reproductores (BetterNCM, Spicetify) y [AMLL Player](https://github.com/amll-dev/amll-player), una app de escritorio que abre audio y letras locales. | • Es un motor, no una app de «instalar y listo».<br>• AMLL Player aún no tiene versión estable: solo hay compilaciones de desarrollo.<br>• En Windows, BetterLyrics cubre lo mismo sin configuración técnica. | [GitHub](https://github.com/amll-dev/applemusic-like-lyrics) |
| **Salt Player for Windows (SPW)** | • Reproductor de audio local completo para Windows y Linux, con interfaz inspirada en Apple Music y letra flotante en el escritorio.<br>• Con el mod gratuito [SPW Duet Lyrics](https://github.com/Kifranei/spw-duet-lyrics) lee `.ttml` locales palabra por palabra, con traducción y voces a cada lado (`v1`/`v2`). | • Software propietario y de pago.<br>• **Sin ese mod no lee archivos `.ttml` externos.** | [Steam](https://store.steampowered.com/app/3009140/Salt_Player/) |
| **Klyrics (`foo_klyrics`)** | • Componente de **foobar2000** para Windows y macOS que lee archivos `.ttml` locales.<br>• Karaoke palabra por palabra, con traducción y *romaji* que se activan por separado.<br>• Panel integrado, letra flotante en el escritorio y letra en la barra de tareas de Windows. | • Exclusivo de foobar2000.<br>• Su documentación no menciona la separación de voces (`v1`/`v2`).<br>• Gratuito, pero su código no es público. | [GitHub](https://github.com/hehelp/klyrics) |

#### 🤖 Android

| App | ✅ Pros | ⚠️ Contras | Repo / Web |
| :--- | :--- | :--- | :---: |
| **AirLyrics+** *(Recomendado)* | • **Vinculado automáticamente con este repositorio:** descarga las letras del archivo sin tener que importar nada, las muestra antes que cualquier otra fuente y las actualiza cuando se publica una nueva o una corrección. Una vez descargadas, funcionan sin conexión.<br>• Compatible por completo con el formato de este repositorio: palabra a palabra, traducción, *romaji* (`x-roman`) y separación de voces (`v1`, `v2`, `v1000`) con color, lado y nombre por cantante.<br>• Dos modos: tarjeta con controles de reproducción, basada en Lyric Island, o la ventana flotante clásica de AirLyrics. También muestra la letra en la pantalla de bloqueo.<br>• Gratuito, de código abierto y compatible con casi cualquier reproductor o servicio de *streaming*. | • Edición no oficial de AirLyrics, hecha por mí y probada en un grupo reducido de equipos.<br>• El vínculo con el repositorio viene activado con la app en español; en otros idiomas se activa en **Ajustes > Letras**.<br>• No es un reproductor independiente y necesita permisos de superposición y acceso a notificaciones. | [GitHub](https://github.com/synakuno/AirLyrics-Plus) |
| **AirLyrics** *(Segunda opción)* | • **Ideal para pantallas pequeñas:** Al ser el móvil mucho más reducido que el monitor de un ordenador, su ventana flotante (*overlay*) te permite seguir leyendo las letras sincronizadas mientras navegas por otras apps del teléfono sin tener que cambiar de pantalla.<br>• Compatible con casi cualquier reproductor o servicio de *streaming* (Apple Music, Spotify, YouTube Music, Poweramp, etc.).<br>• Importa `.ttml` locales palabra a palabra con traducción y ajuste fino de *offset* en milisegundos. | • **No soporta *romaji* (`x-roman`) ni etiquetas de voces (`v1`, `v2`, `v1000`)**, mostrando únicamente la letra principal y la traducción.<br>• No es un reproductor independiente y necesita permisos de superposición y acceso a notificaciones (pueden restringirse según la capa de Android). | [GitHub](https://github.com/AirLyrics/AirLyrics) |
| **yourLyrics** | • Gratuito y de código abierto. Muestra a pantalla completa la letra de lo que suena en otra app, incluidas las de *streaming*.<br>• Lee la traducción, el *romaji* y las voces (`v1`/`v2`) de los `.ttml` de este repositorio. | • No tiene ventana flotante: la letra se ve dentro de la app.<br>• El `.ttml` se añade canción por canción. | [GitHub](https://github.com/nurislamaibekuly/yourLyrics) |
| **Symfonium** | • El reproductor de Android más completo para biblioteca propia: archivos del teléfono y servidores (Navidrome, Plex, Jellyfin, SMB/WebDAV).<br>• Lee `.ttml` palabra a palabra con **traducción** y **voces**, con fuente, color y alineación distintos para cada una.<br>• Salida USB DAC Bit-Perfect, ecualizador paramétrico y temas personalizados. | • **No admite *romaji* (`x-roman`)**, y su desarrollador ha dicho que no lo tiene previsto.<br>• No funciona con servicios de *streaming* comercial (Apple Music, Spotify, etc.).<br>• De pago, con prueba gratuita.<br>• Antes de la versión 16, un `.lrc` de la misma canción se imponía al `.ttml`. | [Web](https://www.symfonium.app/) |
| **Booming Music** | • Reproductor local gratuito y de código abierto, con diseño Material, ecualizador de hasta 15 bandas y editor de etiquetas.<br>• Lee `.ttml` palabra a palabra y separa las voces, coros incluidos. | • Solo archivos del dispositivo.<br>• **No muestra el *romaji***, y la traducción solo aparece si el archivo indica su idioma (`xml:lang`), algo que la mayoría de los de este repositorio no hace. | [GitHub](https://github.com/mardous/BoomingMusic) |
| **Salt Player (椒盐音乐)** | • Reproductor local muy popular, con interfaz pulida y animaciones fluidas.<br>• Sus versiones recientes leen `.ttml` palabra por palabra, con opciones para la traducción, el *romaji* y los coros. | • Solo reproducción local.<br>• Software propietario; las funciones avanzadas son de pago.<br>• Las versiones antiguas no leen `.ttml`. | [GitHub](https://github.com/Moriafly/SaltPlayerSource) |
| **Gramophone** | • Reproductor local gratuito, ligero y de código abierto en Material 3.<br>• Lee `.ttml` palabra a palabra y separa las voces a cada lado, con los coros en el centro. | • Solo archivos del dispositivo.<br>• Muestra la traducción y el *romaji* como líneas sueltas, sin distinguirlos de la letra.<br>• Lector estricto: rechaza archivos con etiquetas que no conoce. | [GitHub](https://github.com/FoedusProgramme/Gramophone) |

</details>

<details open>
<summary><b>🇬🇧 English — View compatible apps with local .ttml support (PC & Android)</b></summary>
<br>

#### 💻 PC (Windows / macOS / Linux)

| App / Plugin | ✅ Pros | ⚠️ Cons | Repo / Web |
| :--- | :--- | :--- | :---: |
| **BetterLyrics** *(Recommended)* | • Native support for local `.ttml` folders overriding online sources.<br>• Fully compatible with this archive's format: word-by-word sync, translations, *romaji* (`x-roman`), and vocal agent separation (`v1`, `v2`, `v1000`).<br>• Modern WinUI3/Win2D visualizer with smooth Apple Music-style animations, dynamic blur, and automatic SMTC sync (works alongside Apple Music, Spotify, foobar2000, MusicBee, etc.).<br>• With my **[Lyric Island](https://github.com/synakuno/lyric-island)** plugin, lyrics also appear in a floating island on your desktop. | • Exclusive to Windows 10/11.<br>• Acts as an external lyric visualizer rather than a standalone audio player.<br>• Requires manually pointing to your local lyrics directory and matching track metadata or filenames. | [GitHub](https://github.com/jayfunc/BetterLyrics) |
| **yourLyrics** | • **The most direct option on macOS and Linux**, and it also works on Windows. Free and open source.<br>• Shows lyrics for whatever is playing in Spotify, Apple Music, the browser, or another player.<br>• Reads the translation, *romaji*, and vocals (`v1`/`v2`) in this archive's `.ttml` files, word by word. | • `.ttml` files are added song by song; the app remembers them.<br>• Treats choruses (`v1000`) as another voice instead of centering them.<br>• On Linux it needs Qt 6.8 or later. | [GitHub](https://github.com/nurislamaibekuly/yourLyrics) |
| **Apple Music-like Lyrics (AMLL)** | • Reference lyrics engine: it fully reads this archive's format, with duets (`v1`/`v2`), choruses (`v1000`), *romaji*, and translations.<br>• Used by plugins for other players (BetterNCM, Spicetify) and by [AMLL Player](https://github.com/amll-dev/amll-player), a desktop app that opens local audio and lyrics. | • It is an engine, not a plug-and-play app.<br>• AMLL Player has no stable release yet, only development builds.<br>• On Windows, BetterLyrics covers the same ground without a technical setup. | [GitHub](https://github.com/amll-dev/applemusic-like-lyrics) |
| **Salt Player for Windows (SPW)** | • Full-featured local audio player for Windows and Linux, with an Apple Music-inspired interface and floating desktop lyrics.<br>• With the free [SPW Duet Lyrics](https://github.com/Kifranei/spw-duet-lyrics) mod, it reads local `.ttml` files word by word, with translation and vocals on each side (`v1`/`v2`). | • Proprietary paid software.<br>• **Without that mod, it does not read external `.ttml` files.** | [Steam](https://store.steampowered.com/app/3009140/Salt_Player/) |
| **Klyrics (`foo_klyrics`)** | • **foobar2000** component for Windows and macOS that reads local `.ttml` files.<br>• Word-by-word karaoke, with translation and *romaji* that can be toggled separately.<br>• Embedded panel, floating desktop lyrics, and lyrics on the Windows taskbar. | • Exclusive to foobar2000.<br>• Its documentation does not mention vocal separation (`v1`/`v2`).<br>• Free, but its source code is not public. | [GitHub](https://github.com/hehelp/klyrics) |

#### 🤖 Android

| App | ✅ Pros | ⚠️ Cons | Repo / Web |
| :--- | :--- | :--- | :---: |
| **AirLyrics+** *(Recommended)* | • **Automatically linked to this repository:** it downloads the archive's lyrics with nothing to import, shows them before any other source, and updates them when a new file or a correction is published. Once downloaded, they work offline.<br>• Fully compatible with this archive's format: word-by-word sync, translations, *romaji* (`x-roman`), and vocal agent separation (`v1`, `v2`, `v1000`) with a color, side, and name for each singer.<br>• Two modes: a card with playback controls, based on Lyric Island, or the classic AirLyrics floating window. It also shows lyrics on the lock screen.<br>• Free, open source, and compatible with almost any music or streaming app. | • Unofficial edition of AirLyrics, made by me and tested on a small group of devices.<br>• The link to this repository is on by default when the app is in Spanish; in other languages, turn it on in **Settings > Lyrics**.<br>• Not a standalone player and requires overlay + notification access permissions. | [GitHub](https://github.com/synakuno/AirLyrics-Plus) |
| **AirLyrics** *(Second choice)* | • **Ideal for small screens:** Since a smartphone display is much smaller than a PC monitor, its floating lyric overlay lets you keep reading synced lyrics while browsing or using other apps on your phone without switching windows.<br>• Compatible with almost any music or streaming app (Apple Music, Spotify, YouTube Music, Poweramp, etc.).<br>• Imports local `.ttml` files with word-by-word sync, translations, and millisecond offset adjustment. | • **Does not support *romaji* (`x-roman`) or multi-vocal agent tags (`v1`, `v2`, `v1000`)**, rendering only the main lyrics and translation.<br>• Not a standalone player and requires overlay + notification access permissions (which some Android skins restrict). | [GitHub](https://github.com/AirLyrics/AirLyrics) |
| **yourLyrics** | • Free and open source. Shows full-screen lyrics for whatever is playing in another app, streaming included.<br>• Reads the translation, *romaji*, and vocals (`v1`/`v2`) in this archive's `.ttml` files. | • No floating window: lyrics appear inside the app.<br>• `.ttml` files are added song by song. | [GitHub](https://github.com/nurislamaibekuly/yourLyrics) |
| **Symfonium** | • The most complete Android player for your own library: phone storage and servers (Navidrome, Plex, Jellyfin, SMB/WebDAV).<br>• Reads `.ttml` word by word with **translations** and **vocals**, each with its own font, color, and alignment.<br>• Bit-Perfect USB DAC output, parametric EQ, and custom themes. | • **No *romaji* (`x-roman`) support**, and its developer has said it is not planned.<br>• Does not work with commercial streaming services (Apple Music, Spotify, etc.).<br>• Paid, with a free trial.<br>• Before version 16, an `.lrc` for the same song took over the `.ttml`. | [Web](https://www.symfonium.app/) |
| **Booming Music** | • Free, open-source local player with a Material design, an equalizer with up to 15 bands, and a tag editor.<br>• Reads `.ttml` word by word and separates vocals, choruses included. | • Files on the device only.<br>• **Does not show *romaji***, and the translation only appears if the file states its language (`xml:lang`), which most files in this archive do not. | [GitHub](https://github.com/mardous/BoomingMusic) |
| **Salt Player (椒盐音乐)** | • Very popular local player with a polished interface and fluid animations.<br>• Recent versions read `.ttml` word by word, with options for translation, *romaji*, and backing vocals. | • Local playback only.<br>• Proprietary software; advanced features are paid.<br>• Older versions do not read `.ttml`. | [GitHub](https://github.com/Moriafly/SaltPlayerSource) |
| **Gramophone** | • Free, lightweight, open-source Material 3 local player.<br>• Reads `.ttml` word by word and separates vocals to each side, with choruses in the center. | • Files on the device only.<br>• Shows the translation and *romaji* as separate lines, with nothing to tell them apart from the lyrics.<br>• Strict parser: it rejects files with tags it does not know. | [GitHub](https://github.com/FoedusProgramme/Gramophone) |

</details>

<details>
<summary><b>🛠️ Editores recomendados / Recommended TTML Editors</b></summary>
<br>

- **[AMLL TTML Tool](https://github.com/amll-dev/amll-ttml-tool)** — Editor especializado en sincronización por sílabas/palabras en formato TTML con vista previa en tiempo real. / *Dedicated syllable & word-level TTML sync editor with real-time preview.*
- **[Better Lyrics Composer](https://github.com/better-lyrics/composer)** — Editor visual con línea de tiempo sobre forma de onda, separación vocal y exportación a TTML. / *Visual editor featuring a waveform timeline, vocal separation, and TTML export.*

</details>

---

<div align="center">
<sub>Maintained by <a href="https://github.com/synakuno">synakuno</a> · Also check out <a href="https://github.com/synakuno/cover-art-archive">cover-art-archive</a></sub>
</div>
