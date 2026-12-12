# Footer

Pie siempre oscuro (`class="dark"`), con borde superior.

- **Estado:** Shipped · `nexora-fit/src/shared/ui/footer.tsx` · [vista previa](../../visor/c/Footer.html)
- **Anatomía:** dos franjas.
  - **Arriba:** «Nexora Fit» en `font-display text-2xl tracking-wide uppercase` con la línea «Entrenamiento online · desde cualquier lugar» en `text-sm text-muted-foreground`, y una `nav` «Secciones» con las cinco secciones de la landing (`LANDING_SECTIONS`, las mismas de la [barra](../Header/README.md)) más «Ya tengo código». En celular, una columna; desde `md`, marca a la izquierda y secciones a la derecha.
  - **Abajo**, separada con `border-t`: `nav` «Legal» con Términos, Privacidad, Reembolsos, Aviso de salud e Instagram, y «© año Nexora Fit». En celular, una columna; desde `sm`, una fila con los extremos separados.
- **Variante legal** (`variant="legal"`, en `/acceder`): solo la franja de abajo, sin la marca ni las secciones, porque es una vista para entrar con el código. El borde superior lo pone el `<footer>`.
- Todo el texto en `text-sm text-muted-foreground` con hover a `foreground`. Cada enlace es un objetivo de 44 px (`inline-flex min-h-11 items-center`).
- Enlaces externos con `target="_blank" rel="noopener noreferrer"`.
- **No:** formularios en el pie, rojo, información que no esté también en otra parte del sitio.
