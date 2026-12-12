# Header

Barra superior fija y siempre oscura (`class="dark"`), sobre cualquier tema de sección.

- **Estado:** Shipped · `nexora-fit/src/shared/ui/header.tsx` · [vista previa](../../visor/c/Header.html)
- **Anatomía:** contenedor `max-w-6xl px-4`, 56 px de alto en celular y 64 px desde `md` (`h-14 md:h-16`), `fixed` en `z-40` (diálogos, `Sheet` y menús, en `z-50`, quedan encima). Logo «Nexora Fit» escrito en minúsculas normales, en `font-display text-2xl tracking-wide uppercase whitespace-nowrap` (Bebas Neue ya lo muestra en mayúsculas; `uppercase` lo sostiene mientras carga la fuente) a la izquierda.
- **Desde `lg`:** las secciones de la landing en `ghost` (`px-3`), en este orden: «Cómo funciona» (`/#como-funciona`), «Planes» (`/#deportes`), «Contenido» (`/#contenido`), «Precios» (`/#precios`) y «Preguntas» (`/#preguntas-frecuentes`), y después «Ya tengo código» (`outline`). Llevan `/` delante para servir desde cualquier página pública. La lista sale de `LANDING_SECTIONS` (`src/shared/lib/site-links.ts`), la misma del footer.
- **Entre `md` y `lg`:** solo «Planes» (`ghost`) y «Ya tengo código» (`outline`): las cinco secciones no caben.
- **Celular:** «Ya tengo código» siempre visible, `outline` de 44 px (tamaño `default` con `px-3` para caber a 320 px; nunca `sm`), y un botón `ghost` `icon` con `Menu` («Abrir menú») que abre un `Sheet` oscuro desde la derecha con las cinco secciones (`ghost` a todo el ancho, cada una cierra el menú).
- La página compensa la barra: `pt-14 md:pt-16` en el `main` del sitio público y `scroll-pt-14 md:scroll-pt-16` en `html`.
- Fondo sólido siempre; al hacer scroll suma `shadow-sm` (es oscura, así que la sombra apenas se nota: es la excepción documentada a «sin sombras en oscuro»). La variante transparente sobre el hero es de la landing, no de este componente.
- **No:** `cta` en la barra (los enlaces a secciones son navegación, no acciones: nunca rojos), más de dos acciones, ocultar «Ya tengo código» en celular.
