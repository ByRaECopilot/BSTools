# Learning — Pandoc: el prefijo de --extract-media se aplica después del filtro Lua

[Error] Word2MD: la imagen salía como `![](Nombre con espacios_media/...)`, que es un enlace roto en CommonMark; codificar los espacios como `%20` en un filtro `Image` no hizo nada.
→ [Causa raíz] Durante el filtro, `img.src` todavía vale `media/image1.png`: Pandoc antepone la carpeta de `--extract-media` después de los filtros. Además, el estilo *Título* de docx se va a `meta.title`, y el escritor `gfm` sin `-s` lo descarta.
→ [Solución] Crear la carpeta de imágenes sin espacios (`%~n1_media` con los espacios cambiados por `_` en el .cmd) y, en el filtro, insertar `meta.title` como H1 y vaciar `img.attr` para que no salga `<img style>`.
