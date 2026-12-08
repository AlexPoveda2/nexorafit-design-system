# Tabs

Pestañas de Radix: selector de nivel Básico | Intermedio. La activa nunca va en rojo.

- **Estado:** Shipped · `nexora-fit/src/shared/ui/tabs.tsx` · [vista previa](../../visor/c/Tabs.html)
- **Partes:** `Tabs` (`value`, `onValueChange`, `orientation`), `TabsList` (`variant` `default` sobre `muted` · `line` con subrayado `foreground`), `TabsTrigger`, `TabsContent`.
- **Estados:** activa (`default`: fondo `primary` con texto `primary-foreground`, también en hover · `line`: texto `foreground` y subrayado de 2 px), hover (`foreground`), foco (borde `ring` + anillo de 3 px al 50 %), deshabilitada.
- Cada pestaña mide al menos 44 px de alto (`min-h-11`); la lista no tiene alto fijo (`p-[3px]` alrededor) y va en `rounded-lg`.
- En celular, las pestañas ocupan todo el ancho (`className="w-full"` en `TabsList`). Los planes personalizados no muestran pestañas.
- Teclado: flechas, Inicio y Fin.
- **No:** pestañas para navegar entre páginas (usa enlaces), pestaña activa en `cta`, más de 4 pestañas en celular.
