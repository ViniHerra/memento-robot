# Memento Robot

Bitácora de ingeniería de Vinicio Hernández: proyectos, simulaciones y
ensayos. En línea en **[mementorobot.com](https://mementorobot.com)**.

Construido con [Pelican](https://getpelican.com) (generador de sitios
estáticos en Python) y un tema propio (`theme/rmc`):

- **Portada interactiva a pantalla completa**: la ilustración de Guadalupe
  Solís con una linterna que sigue al mouse, neón que titubea, ventanas de la
  ciudad y el ojo del robot. Los objetos del banco abren las secciones del
  sitio. En celular la escena se recorre deslizando el dedo.
- **Tema oscuro con modo día**: un interruptor físico de palanca en las
  páginas de lectura. Recuerda la elección del lector y, si no hay una,
  respeta la de su sistema.
- **Tipografía auto-hospedada**: Literata para leer, IBM Plex Sans Condensed
  para títulos, Chakra Petch para la marca y OCR-B para etiquetas.
- **Bilingüe**: los posts en inglés llevan `Lang: en` y viven en `/en/`.

> La ilustración de la portada es © Guadalupe Solís, usada con licencia.
> No se puede reutilizar fuera de este sitio.

---

## Puesta en marcha (primera vez)

```bash
# 1. Crea un entorno virtual aislado para el proyecto
python3 -m venv .venv
source .venv/bin/activate        # en Mac/Linux

# 2. Instala las dependencias
make install                     # equivale a: pip install -r requirements.txt

# 3. Levanta el servidor local con recarga automática
make serve                       # o: pelican --autoreload --listen
```

Abre `http://localhost:8000`. Cada vez que guardes un cambio, el sitio se
reconstruye solo; refresca el navegador. Para detener el servidor: `Ctrl + C`.

---

## Escribir un post nuevo

Crea un archivo `.md` en `content/` con este encabezado:

```
Title: Mi título
Date: 2026-07-04
Category: Ensayos
Tags: robots, ejemplo
Slug: mi-titulo
Summary: Una o dos frases que aparecen en la portada.

Aquí va el cuerpo en Markdown normal.

## Subtítulos con ##

> Citas con >
```

- **Slug** define la URL final: `mementorobot.com/mi-titulo/`.
- Para un **borrador** que no se publique aún, añade la línea `Status: draft`.
- Para un post **en inglés**, añade `Lang: en`. Queda en
  `mementorobot.com/en/mi-titulo/`.

### Insertar imágenes o videos

Pon el archivo en `content/images/` o `content/videos/` y en el post:

```markdown
![Descripción]({static}/images/mi-imagen.png)

<video controls loop muted src="{static}/videos/mi-video.mp4"></video>
```

El `{static}` hace que Pelican calcule la ruta correcta al publicar.

Las piezas interactivas (HTML con su propio JavaScript) van en
`content/interactivos/` y se insertan con un `<iframe>`.

---

## Cambiar el diseño

| Qué | Dónde |
|---|---|
| Colores, tipografías, todo el estilo | `theme/rmc/static/css/style.css` |
| Paleta de noche y de día | variables al inicio del CSS (`:root` y `:root[data-tema="dia"]`) |
| Puntos de la portada (secciones que abre cada objeto) | lista `PUNTOS` en `theme/rmc/templates/portada-escena.html` |
| Comportamiento de la portada (linterna, neón, ojo) | `theme/rmc/static/js/portada.js` |
| Interruptor día/noche | `theme/rmc/templates/interruptor.html` y `static/js/interruptor.js` |
| Temas de la cinta bajo la portada | lista `temas` en `theme/rmc/templates/index.html` |

**Importante:** cada vez que cambies el CSS o el JavaScript, sube el número de
`THEME_VERSION` en `pelicanconf.py`. Así los navegadores de los lectores
descargan la versión nueva en lugar de usar la que tenían guardada.

---

## Publicación

El sitio se publica solo: el flujo `.github/workflows/deploy.yml` construye
con `publishconf.py` y despliega en GitHub Pages en cada `push` a `main`.

```bash
git add -A
git commit -m "Agrega post sobre control en lazo cerrado"
git push
```

### Dominio

- **mementorobot.com** está registrado en Porkbun. Su DNS apunta a GitHub
  Pages: cuatro registros `A` (185.199.108–111.153) y un `CNAME` de `www`
  hacia `viniherra.github.io`.
- En GitHub, el dominio se configura en **Settings → Pages → Custom domain**.
  Como el sitio se publica con GitHub Actions, ese campo es el que manda; el
  archivo `content/extra/CNAME` queda solo como respaldo.
- **robotsmaycry.com** (el nombre anterior) redirige con un 301 permanente a
  mementorobot.com, desde el URL Forwarding de Porkbun.

---

## Estructura del proyecto

```
memento-robot/
├── content/                  # Contenido
│   ├── *.md                  #   posts
│   ├── pages/                #   páginas fijas (Acerca, Bitácora, Laboratorio)
│   ├── interactivos/         #   piezas HTML interactivas
│   ├── images/  videos/      #   archivos de los posts
│   └── extra/CNAME           #   dominio (respaldo)
├── theme/rmc/                # Tema propio
│   ├── templates/            #   plantillas HTML (base, portada, interruptor…)
│   └── static/
│       ├── css/style.css     #   todo el diseño
│       ├── js/               #   portada.js, interruptor.js
│       ├── images/portada/   #   ilustración y capas animadas
│       └── fonts/            #   tipografías con sus licencias
├── pelicanconf.py            # config de desarrollo (y THEME_VERSION)
├── publishconf.py            # config de producción (SITEURL)
├── requirements.txt          # dependencias fijadas
├── Makefile                  # atajos: make serve / build / publish
└── .github/workflows/        # despliegue automático
```

La carpeta `_originales/` (ilustraciones en máxima resolución, contrato,
archivos sin usar) existe solo en la computadora local y no se sube a GitHub.
