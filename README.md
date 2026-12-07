# Recursos Públicos — Gravicon S.A

Imágenes, logos, documentos y videos públicos de Gravicon S.A, usados por la página web y las plantillas de AppSheet.

- **Repositorio:** `Sys-Tic-GraviconSA/Recursos-Publicos-Gravicon-S.A` (rama `main`)
- **Publicado en Cloudflare Pages:** https://recursos-gravicon.pages.dev (proyecto `recursos-gravicon`)

Cada archivo se sirve en la misma ruta que tiene en el repositorio. Los espacios se escriben `%20` en la URL.

## Enlaces más usados

| Recurso | URL |
|---|---|
| Logo AppSheet (PNG) | https://recursos-gravicon.pages.dev/logos/gravicon_logo.png |
| Imagen llantas AppSheet | https://recursos-gravicon.pages.dev/AppSheets/ot_llanta.png |
| Logo azul (PNG) | https://recursos-gravicon.pages.dev/Pagina%20Gravicon/logos/gravicon-logo-azul.png |
| Logo azul (WebP) | https://recursos-gravicon.pages.dev/Pagina%20Gravicon/logos/gravicon-logo-azul.webp |
| Logo blanco (PNG) | https://recursos-gravicon.pages.dev/Pagina%20Gravicon/logos/gravicon-logo-blanco.png |
| Logo blanco (WebP) | https://recursos-gravicon.pages.dev/Pagina%20Gravicon/logos/gravicon-logo-blanco.webp |
| Logo principal (PNG) | https://recursos-gravicon.pages.dev/Pagina%20Gravicon/logos/gravicon-logo.png |
| Video hero inicio | https://recursos-gravicon.pages.dev/Pagina%20Gravicon/videos/video-hero/pagina-principal/hero-inicio-gravicon.mp4 |
| Video hero Cuncia | https://recursos-gravicon.pages.dev/Pagina%20Gravicon/videos/video-hero/pagina-cuncia/video-hero-cuncia.mp4 |

## Estructura

```
AppSheets/                 imágenes para AppSheet
logos/                     logo PNG para plantillas AppSheet (ruta sin espacios)
Pagina Gravicon/
  documentos/
    certificados/          certificado ISO 9001:2015 (PDF)
    fichas-tecnicas/
      fichas-tecnicas-agregados/
      fichas-tecnicas-concretos/
    politicas/             políticas corporativas (PDF)
  images/                  una carpeta por sección de la web (WebP)
  logos/                   logos en WebP y PNG, e ícono .ico
  videos/video-hero/
    pagina-principal/
    pagina-cuncia/
_headers                   caché de 7 días y CORS abierto en Cloudflare
```

## Convenciones

- Imágenes de la web en **WebP**. Los logos también se publican en PNG.
- Nombres en minúsculas, con guiones, sin espacios, tildes ni `:`.
- Fotos con nombre descriptivo (por ejemplo `cuncia-cargador-cat-tractomula.webp`), no por fecha.
- **No renombrar ni mover archivos ya publicados**: rompe las URLs que usan la web y AppSheet.

## Cómo actualizar Cloudflare

Subir a GitHub **no** actualiza Cloudflare (el proyecto se creó por carga directa). Después de hacer push:

```bash
rm -rf /tmp/deploy && mkdir /tmp/deploy
git archive main | tar -x -C /tmp/deploy
npx wrangler@3 login            # solo la primera vez
npx wrangler@3 pages deploy /tmp/deploy --project-name recursos-gravicon --branch main
```

## Límites del plan gratuito de Cloudflare Pages

| Concepto | Límite |
|---|---|
| Tráfico | Ilimitado |
| Archivos por publicación | 20.000 |
| Tamaño por archivo | **25 MB** (el video hero de inicio pesa 24,3 MB) |
| Publicaciones | 500 al mes |

Archivos de más de 25 MB (videos largos) deben ir comprimidos o en otro servicio (Cloudflare R2, YouTube).

## Pendientes

- La carpeta `Pagina Gravicon` todavía tiene un espacio en el nombre (aparece como `%20` en las URLs).
- Fichas técnicas de concretos: falta la número 07 y hay dos con el número 10 (Tremie y Plásticos).
- Sin dominio propio por ahora (se puede agregar en Cloudflare → Workers & Pages → recursos-gravicon → Dominios personalizados).
