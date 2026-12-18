# Flow Theory — Home + Catálogo

Este zip se descomprime **encima** de tu proyecto Next.js (el de `create-next-app`),
en la raíz, donde están `package.json` y la carpeta `src/`. Acepta reemplazar archivos.

## Pasos

1. Descomprime en la raíz del proyecto (`FlowTheory/`), reemplazando los archivos existentes.
2. Borra `src/app/favicon.ico` (el ícono ahora es `src/app/icon.png`).
3. Copia `.env.example` como `.env.local` y pon tu número real de WhatsApp
   (formato internacional, sin + ni espacios: 57300...).
4. `npm install zod` (si no lo hiciste ya).
5. `npm run dev` y abre http://localhost:3000 y http://localhost:3000/catalogo

## Ojo

- `src/data/products.json` y `src/data/collections.json` son de EJEMPLO.
  Si ya editaste los tuyos, NO los reemplaces (o respáldalos antes).
- `public/products/` y `public/collections/` traen imágenes de relleno (placeholders).
  Reemplázalas por las fotos reales con los mismos nombres, o cambia las rutas en los JSON.
- Si usas OneDrive, mueve el proyecto fuera de OneDrive o pausa la sincronización
  (node_modules y .next dan problemas de archivos bloqueados).

## Qué incluye

- Base: globals.css (tokens), layout, Header, Footer, Marquee, BrandLogo, ButtonLink, Sticker, SectionHeading
- Home: Hero, Novedades, Colecciones
- Catálogo: filtros en la URL, FilterPanel/Drawer, ActiveFilters, SortSelect, PriceSlider,
  ProductGrid, ProductCard, loading.tsx
- Datos: validación con Zod (src/lib/schema.ts), capa de acceso, filtros (src/lib/filters.ts)
- Marca: logo, og.jpg/og.png (1200x630), icon.png, apple-icon.png

## Provisional

- Azul de marca #055BF5 (una línea en globals.css: --color-electric)
- Textos de la marquesina y descripción (src/lib/site.ts)
- Nombre de la tienda, Instagram y tagline en src/lib/site.ts
