# PIXELCLEAN

**Limpieza de metadatos de imágenes, directamente en tu navegador.**

PIXELCLEAN es una herramienta web bilingüe (español e inglés) para eliminar bloques de metadatos compatibles de imágenes JPEG, PNG y WebP. El procesamiento se realiza localmente en el navegador: las imágenes seleccionadas no se envían a un servidor.

## Características

- Interfaz en español e inglés.
- Selección de una o varias imágenes.
- Compatibilidad con JPEG, PNG y WebP.
- Arrastrar y soltar archivos.
- Eliminación de bloques de metadatos reconocidos por el limpiador.
- Descarga de una copia procesada, conservando el archivo original.
- Avisos sobre marcas como SynthID cuando se reconocen declaraciones relacionadas en los datos encontrados.
- Diseño adaptable a móviles y escritorio.
- Sin backend, cuenta de usuario ni instalación.

## Privacidad

El procesamiento de imágenes se ejecuta en el dispositivo del usuario mediante JavaScript. El sitio no necesita subir las imágenes a un servidor para realizar su función principal.

Si en el futuro se añaden funciones de inteligencia artificial, análisis remoto, almacenamiento o sincronización, deberán explicarse por separado y solicitar consentimiento claro antes de transmitir cualquier archivo.

## Formatos y límites

- **JPEG:** se eliminan determinados segmentos de metadatos reconocidos. Si se detecta orientación EXIF, el archivo puede volver a codificarse para conservar la orientación visual.
- **PNG:** se eliminan determinados bloques de texto, EXIF y bloques reconocidos relacionados con manifiestos.
- **WebP:** se eliminan determinados bloques EXIF, XMP, IPTC y bloques reconocidos relacionados con manifiestos.
- No es un validador universal de todos los formatos propietarios ni de todas las variantes de C2PA.
- Una marca de agua integrada directamente en los píxeles, como SynthID, no es un bloque de metadatos y no se elimina al limpiar el archivo.
- No procesa vídeos.

La detección de declaraciones como “Created by Google Generative AI”, `trainedAlgorithmicMedia` o SynthID depende de que esos textos estén presentes en los bloques que el limpiador puede inspeccionar. La ausencia de una declaración no demuestra que una imagen no haya sido generada o modificada con IA.

## Publicar con GitHub Pages

1. Crea un repositorio en GitHub llamado `pixelclean` (o el nombre que prefieras).
2. Sube `index.html` a la raíz del repositorio.
3. Abre **Settings → Pages**.
4. En **Build and deployment**, selecciona **Deploy from a branch**.
5. Elige la rama `main` y la carpeta `/ (root)`.
6. Guarda los cambios y espera a que GitHub Pages publique el sitio.

La dirección tendrá una forma parecida a:

`https://TU-USUARIO.github.io/pixelclean/`

En GitHub Free, GitHub Pages requiere que el repositorio sea público. El sitio publicado será accesible públicamente, así que no subas secretos, claves API ni credenciales.

## Estructura

```text
pixelclean/
├── index.html
├── README.md
├── LICENSE
├── .gitignore
└── docs/
    └── AI_APP_ROADMAP.md
```

## Desarrollo futuro

Consulta [`docs/AI_APP_ROADMAP.md`](docs/AI_APP_ROADMAP.md) para una propuesta de evolución hacia una aplicación con funciones de inteligencia artificial, manteniendo separada la limpieza local de cualquier función que requiera servicios externos.

## Licencia

Este proyecto incluye una licencia MIT. Consulta el archivo [`LICENSE`](LICENSE).

---

**PIXELCLEAN** · Herramienta independiente de privacidad para imágenes.
