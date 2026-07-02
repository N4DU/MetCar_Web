# Bitácora de iteraciones de mejora integral (sitio completo)

Registro por iteración del loop de mejora continua. Cada entrada: qué se auditó,
qué se corrigió (verificado), y qué queda en el backlog priorizado.

## Iteración 2026-07-02 — Auditoría integral + lote de correcciones

**Auditoría:** dos pasadas paralelas (código/seguridad JS y SEO/a11y/perf sobre las
11 páginas) + revisión de textos + render real con Chromium (Playwright) en 7 anchos.
Los textos del sitio ya están a buen nivel (tono rioplatense, información concreta,
sin marcas de IA); no se reescribieron.

### Corregido y verificado en esta iteración
- **Hero del home recortado (P0 visual):** `MANGUERAS HIDRÁULICAS` se cortaba en
  TODOS los anchos (texto 752px en caja de 544px; en móvil peor). Tamaños ahora
  fluidos `min(px, calc((100vw − pad)/ratio))` con ratios medidos (l1≈14×fs,
  l2≈17×fs) y contenedor a 760px. Verificado 320→1920px: entra siempre.
- **Open-redirect/XSS por `?next=`** en login/registro: ahora solo acepta un
  HTML relativo del sitio (whitelist por regex). Verificado con
  `?next=javascript:alert(1)` → cae al home.
- **auth.js:** eliminado fallback que guardaba la contraseña EN CLARO cuando no
  hay `crypto.subtle` (ahora rechaza con mensaje claro); eliminado email personal
  hardcodeado duplicado (queda solo en config.js — **cambiarlo antes de publicar**).
- **Configurador Guiado:** no cargaba `auth.js` → botón "Ingresar" muerto (ahora
  cableado); estado restaurado de localStorage se valida (ids inexistentes ya no
  dejan la página en blanco); + noscript + h1 sr-only.
- **Carrito:** "Editar" solo aparece si el ítem tiene config editable (los del
  Guiado no la guardan y el botón duplicaba el ítem); CTA del carrito vacío ahora
  pasa por `configurador.html` (entrada única A/B); guard en catálogo ante código
  inexistente; registro ahora valida teléfono y dirección (el form es novalidate).
- **SEO:** bloque Open Graph del home estaba DUPLICADO con valores contradictorios
  (2×og:title/description/image…) → un solo bloque coherente; `noindex` en
  carrito/login/registro/mi-cuenta y en las DOS variantes del configurador con
  canonical a `configurador.html`; `robots.txt` + `sitemap.xml` nuevos; JSON-LD
  LocalBusiness con image/logo/priceRange/hasMap.
- **Rendimiento:** `heroBackground.webp` 1.7 MB → 190 KB (es el LCP del home) y
  `FondoConfigurador.webp` 624 KB → 19 KB, sin artefactos visibles (verificado);
  `historia-*.png` → WebP (727 KB → 54 KB); `width/height` en imágenes de contenido
  (CLS); preload del LCP en sobre-nosotros.
- **Accesibilidad:** contraste del Guiado subido a AA (muted .55→.66, muted2
  .4→.58); focus visible real en campos de formulario (5 páginas); aria-label en
  largo del Guiado y cantidad/buscador de mi-cuenta; chips del catálogo dejan de
  ser tabs falsas (aria-pressed); contraste del contador del chip activo.
- **Consistencia:** footers sincronizados (mi-cuenta recupera Gatos/Prensas/Giras;
  footer del Visual con deep-links `?cat=`); comentarios que mentían sobre
  sessionStorage corregidos.
- **Imágenes (dirección de arte):** carpeta `img/prompts-ia/` con prompts
  detallados para las 2 fotos que faltan en la galería de sobre-nosotros
  (fachada y equipo — hoy placeholders) y plantilla para fotos de producto del
  catálogo a partir de las crudas de `Imagenes/Catalogo raw/`.

### Backlog priorizado (próximas iteraciones)
1. **`defer` en los scripts del head** (~67 KB bloqueando el primer render en
   todas las páginas). Requiere revisar los scripts inline del body que usan
   MCCart/MCAuth en parse-time — hacerlo con verificación página por página.
2. **Extraer CSS compartido** (navbar/footer/tokens repetidos ~20 KB por página)
   a un `shared.css` cacheable; ídem helpers JS duplicados (`esc()`, focus-trap,
   hamburguesa) a un `common.js`.
3. **Catálogo indexable:** JSON-LD `ItemList`/`Product` generado desde
   catalog-data.js (hoy el grid es 100 % JS y Google no ve productos).
4. **Vendorizar React local** en el Configurador Visual (hoy depende de unpkg.com
   en runtime: sin CDN la página queda en blanco).
5. **Datos de mangueras duplicados** entre Guiado y Visual → `hoses-data.js`
   compartido (ya divergen a mano).
6. **admin.html `?dev=1`:** puerta sin credencial (es prototipo sin backend; todo
   gating cliente es simbólico — resolver cuando haya backend real).
7. Cambiar la casilla FormSubmit de config.js por la corporativa antes de publicar
   (requiere activar el endpoint nuevo en FormSubmit).
8. WhatsApp/celular hardcodeado como fallback en 5 archivos (unificar en config.js).
9. Generar las fotos reales de los prompts de `img/prompts-ia/`.
