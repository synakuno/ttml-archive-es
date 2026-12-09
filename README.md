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
- **🎤 Voces múltiples y coros:** Soporta etiquetas nativas para duetos (`v1` / `v2`) y voces de fondo (*background vocals*), diferenciando visualmente quién canta en cada momento.
- **🌐 Traducciones y lecturas integradas:** Permite guardar la letra original, el *romaji* y la traducción en el mismo archivo sin romper la sincronización.

### ✨ ¿Qué hay en este archivo?

- **🎵 Sincronización palabra a palabra (`TTML`):** Tiempos trabajados con precisión para seguir las frases, pausas y matices vocales.
- **🛠️ Creación y pulido:** Archivos hechos desde cero o corregidos a fondo sobre borradores previos para arreglar desfases, erratas o lecturas.
- **🌐 Traducción al castellano:** Adaptaciones cuidadas para sonar naturales y respetar el tono de cada tema.
- **🗂️ Estructura limpia:** Organización por artista y álbum (como *MALICE MIZER* —*La Meilleur Selection*, *Bara no Seidou*— y otros lanzamientos).

### 📖 Cómo usar estos archivos

1. Abre el archivo `.ttml` que quieras en el repositorio y pulsa en el botón **Download raw file** (o clic derecho en `Raw` → *Guardar como...*).
2. **Para reproductores locales:** Guarda el `.ttml` en la misma carpeta que tu archivo de audio (`.flac`, `.alac`, `.wav`, `.mp3`, etc.) con el **mismo nombre exacto** que la canción.
3. **Para visualizadores (como BetterLyrics):** Apunta tu carpeta local de letras en los ajustes de la aplicación para que cargue automáticamente los `.ttml` locales por encima de las fuentes online.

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

Si creas o mejoras `.ttml` en castellano y quieres sumarlos al archivo, abre un **[Issue](https://github.com/synakuno/ttml-archive-es/issues)** indicando **artista**, **canción**, **álbum** (y la versión/edición si hay varias) y adjunta o pega el archivo `.ttml` codificado en **UTF-8**.

#### 📋 Reglas y control de calidad

Todo envío se revisa antes de entrar al repositorio siguiendo estas normas:

- **⏱️ Sincronización precisa:** *Timing* palabra a palabra limpio y sin desfases evidentes, comprobado frente a una fuente fiable (`FLAC` / `CD` / máster oficial).
- **📝 Letra y *romaji*:** Sin erratas groseras ni lecturas sacadas de la manga.
- **🌐 Traducción natural:** Castellano fluido y coherente; nada de traducciones automáticas pegadas tal cual sin revisión humana.
- **🔥 Cero censura y fidelidad al original:** A diferencia de otros repositorios que censuran o suavizan el contenido, aquí **se permite el lenguaje soez, malsonante, explícito u oscuro** en las traducciones siempre que la canción original contenga ese lenguaje. Esta política defiende la **libertad de expresión** y el **respeto absoluto a la visión original del artista** *(no se censura nada, pero tampoco se aceptan insultos o vulgaridades gratuitas que no existan en la obra original)*.
- **🏷️ Créditos y transparencia:** Si has tomado como base un `.ttml` o sincronización previa de otro autor para pulirla o traducirla, indícalo en el Issue para acreditar correctamente el trabajo original.
- **📄 Formato válido:** Código XML/TTML limpio, bien estructurado y guardado en `UTF-8`.

> 🐛 **¿Hay algún error?** Si notas algún desfase, errata o fallo en alguna letra o traducción, abre un **[Issue](https://github.com/synakuno/ttml-archive-es/issues)** y coméntamelo para solucionarlo. Después de todo, soy humano y puedo cometer algún error.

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
- **🎤 Multi-singer & background vocals:** Native support for duets (`v1` / `v2`) and background vocals, keeping overlapping lines visually distinct.
- **🌐 Built-in translations & readings:** Keeps original lyrics, *romaji*, and translations inside a single cleanly structured file.

### ✨ What's Inside

- **🎵 Word-by-word `TTML` sync:** Carefully timed lines and words aligned to follow vocals and phrasing.
- **🛠️ Creation & refinement:** Tracks authored from scratch or polished over existing drafts to fix timing, lyric, or reading issues.
- **🌐 Spanish translations:** Translations crafted to sound natural and stay true to each song's tone.
- **🗂️ Clean structure:** Files organized by artist or series/franchise and album (such as *MALICE MIZER* —*La Meilleur Selection*, *Bara no Seidou*— and additional releases).

### 📖 How to Use

1. Open the desired `.ttml` file in this repository and click **Download raw file** (or right-click `Raw` → *Save link as...*).
2. **For local players:** Place the `.ttml` file in the same folder as your audio track (`.flac`, `.alac`, `.wav`, etc.) using the **exact same filename**.
3. **For visualizers (such as BetterLyrics):** Set your local lyrics directory in the app's settings so your local `.ttml` files take priority over online sources.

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

If you create or improve `.ttml` files in Spanish and want to share them here, open an **[Issue](https://github.com/synakuno/ttml-archive-es/issues)** stating the **artist**, **song**, **album** (plus the specific version/edition if applicable), and attach or paste the `.ttml` file encoded in **UTF-8**.

#### 📋 Rules & Quality Control

Every submission is reviewed before being merged into the repository under these guidelines:

- **⏱️ Accurate synchronization:** Clean word-by-word timing with no obvious drift, verified against a reliable audio source (`FLAC` / `CD` / official master).
- **📝 Lyrics & *romaji*:** No major typos or fabricated readings.
- **🌐 Natural translation:** Fluent, consistent Spanish—unedited machine translations will not be accepted.
- **🔥 Zero censorship & artistic fidelity:** Unlike other repositories that censor or sanitize lyrics, **profanity, explicit, dark, or mature language is fully allowed** in translations whenever it is present in the original song. This policy stands for **freedom of expression** and **respecting the artist's original vision** *(nothing is censored, though gratuitous profanity not present in the original lyrics will not be accepted)*.
- **🏷️ Credits & transparency:** If you built upon an existing `.ttml` or timing file from another author to refine or translate it, please mention it in the Issue so proper credit can be given.
- **📄 Valid format:** Clean, well-formed `TTML`/XML encoded in `UTF-8`.

> 🐛 **Found an error?** If you spot any timing drift, typo, or translation mistake, please open an **[Issue](https://github.com/synakuno/ttml-archive-es/issues)** and let me know so I can fix it. After all, I'm only human and I can make mistakes too.

### ⚖️ Rights Notice

This repository **does not host audio files** and does not claim ownership of the original songs, which belong to their respective composers, performers, and labels. Terms apply to the synchronization and translation work collected here.

---
<a name="apps"></a>

## 📱 Apps compatibles / Compatible Apps

<details open>
<summary><b>🇪🇸 Español — Ver apps compatibles (PC y Android)</b></summary>
<br>

#### 💻 PC (Windows / macOS / Web)

| App / Plugin | ✅ Pros | ⚠️ Contras | Repo |
| :--- | :--- | :--- | :---: |
| **BetterLyrics** *(Recomendado)* | Soporte nativo para `.ttml` locales, traducciones y animaciones fluidas estilo Apple Music (WinUI3/Win2D). | Exclusivo de Windows; requiere apuntar manualmente tu carpeta local de letras. | [GitHub](https://github.com/jayfunc/BetterLyrics) |
| **Apple Music-like Lyrics (AMLL)** | Renderizado fidelísimo (palabra a palabra, duetos y coros); adaptable a múltiples clientes y plataformas. | Más enfocado a plugins/integraciones que a una app de "instalar y listo"; configuración algo más técnica. | [GitHub](https://github.com/amll-dev/applemusic-like-lyrics) |
| **Klyrics (`foo_klyrics`)** | Integración directa en **foobar2000** con `.ttml` locales, resaltado karaoke y líneas bilingües. | Solo sirve para usuarios de foobar2000; estética más clásica que los visualizadores modernos. | [GitHub](https://github.com/hehelp/klyrics) |
| **Better Lyrics (Extension)** | Muy cómoda en navegador para YouTube Music con sincronización palabra a palabra y traducciones. | Limitada a YouTube Music en navegador; no está pensada para bibliotecas locales (`FLAC` / `CD`). | [GitHub](https://github.com/better-lyrics/better-lyrics) |

#### 🤖 Android

| App | ✅ Pros | ⚠️ Contras | Repo |
| :--- | :--- | :--- | :---: |
| **AirLyrics** | Ventana flotante (*overlay*) compatible con casi cualquier app de música; importa `.ttml` locales palabra a palabra, traducciones y ajuste de *offset*. | No es un reproductor independiente; requiere permisos de superposición y notificaciones (puede variar según la capa de Android). | [GitHub](https://github.com/AirLyrics/AirLyrics) |
| **Gramophone** | Reproductor local ligero, diseño Material 3 muy cuidado y soporte nativo para `.ttml` palabra a palabra. | Solo reproduce archivos locales almacenados en el teléfono (no compatible con *streaming*). | [GitHub](https://github.com/FoedusProgramme/Gramophone) |
| **Booming Music** | Reproductor offline Material 3 muy completo y personalizable, compatible con `.ttml` y traducciones. | Solo para música local; más centrado en gestionar la biblioteca que en efectos visuales avanzados. | [GitHub](https://github.com/mardous/BoomingMusic) |
| **Lyricify (Android)** | Visor `.ttml` palabra a palabra que además incluye editor de etiquetas e incrustación en archivos. | Pensada más como herramienta de letras y tags que como reproductor principal de uso diario. | [GitHub](https://github.com/AmanRajAryan/Lyricify) |

</details>

<details open>
<summary><b>🇬🇧 English — View compatible apps (PC & Android)</b></summary>
<br>

#### 💻 PC (Windows / macOS / Web)

| App / Plugin | ✅ Pros | ⚠️ Cons | Repo |
| :--- | :--- | :--- | :---: |
| **BetterLyrics** *(Recommended)* | Native support for local `.ttml` files, translations, and smooth Apple Music-style animations (WinUI3/Win2D). | Windows-only; requires manually pointing the app to your local lyrics folder. | [GitHub](https://github.com/jayfunc/BetterLyrics) |
| **Apple Music-like Lyrics (AMLL)** | Highly accurate rendering (word-by-word, duets, and background vocals); adaptable to multiple clients and platforms. | More geared toward plugins/integrations than a plug-and-play app; slightly more technical setup. | [GitHub](https://github.com/amll-dev/applemusic-like-lyrics) |
| **Klyrics (`foo_klyrics`)** | Direct integration with **foobar2000** supporting local `.ttml`, karaoke highlighting, and bilingual lines. | Only for foobar2000 users; more traditional look compared to modern visualizers. | [GitHub](https://github.com/hehelp/klyrics) |
| **Better Lyrics (Extension)** | Very convenient browser extension for YouTube Music with word-by-word sync and translations. | Limited to YouTube Music on web browsers; not meant for local libraries (`FLAC` / `CD`). | [GitHub](https://github.com/better-lyrics/better-lyrics) |

#### 🤖 Android

| App | ✅ Pros | ⚠️ Cons | Repo |
| :--- | :--- | :--- | :---: |
| **AirLyrics** | Floating overlay compatible with almost any music app; imports local `.ttml` with word-by-word sync, translations, and offset adjustment. | Not a standalone music player; requires overlay and notification permissions (behavior can vary by Android skin). | [GitHub](https://github.com/AirLyrics/AirLyrics) |
| **Gramophone** | Lightweight local player with clean Material 3 design and native word-by-word `.ttml` support. | Local files stored on the device only (no streaming support). | [GitHub](https://github.com/FoedusProgramme/Gramophone) |
| **Booming Music** | Feature-rich, customizable offline Material 3 player with `.ttml` and translation support. | Local music only; more focused on library management than advanced lyric visuals. | [GitHub](https://github.com/mardous/BoomingMusic) |
| **Lyricify (Android)** | Word-by-word `.ttml` viewer that also includes a tag editor and lyric embedding tools. | Designed more as a lyrics/tagging utility than a daily-driver music player. | [GitHub](https://github.com/AmanRajAryan/Lyricify) |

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
<sub>Maintained by <a href="https://github.com/synakuno">synakuno</a> · Also check out <a href="https://github.com/synakuno/cover-art-archive">cover-art-archive</a></sub>
</div>
