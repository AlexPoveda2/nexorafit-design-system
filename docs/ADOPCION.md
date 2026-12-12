# Adopción en nexora-fit

Este repositorio es dueño del **único juego de tokens** ([`tokens.json`](../tokens.json): nombres, valores y fuentes) y de las specs visuales y de experiencia. [nexora-fit](https://github.com/AlexPoveda2/nexora-fit) es dueño de la **única implementación**: los componentes React viven en su `src/shared/ui/` (shadcn/ui + Radix + Tailwind v4) y en el `ui/` de cada feature. No hay un repositorio de paquetes: nexora-fit toma los tokens con un paso de sincronización y los componentes los construye siguiendo las specs.

## Cómo llegan los tokens

```text
tokens.json ──npm run tokens──► targets/nexora-fit/globals.tokens.css ──npm run sync──► nexora-fit/src/app/globals.css
            └──────────────────► tokens.css · visor/tokens.css · visor/tokens.js (referencia y visor)
```

- `npm run tokens` genera todo desde `tokens.json`. Ningún archivo generado se edita a mano; `npm run verify` falla si alguno no coincide.
- `targets/nexora-fit/globals.tokens.css` es el bloque exacto que necesita `globals.css`: la paleta en `@theme`, los semánticos claros en `:root`, los oscuros en `.dark` y las utilidades en `@theme inline`. Va entre los marcadores `<nexorafit-design-system:tokens>`.
- Solo se emiten los tokens con `source: "nexora"`. Los que tienen `source: "tailwind"` (espaciado, breakpoints, sombras, duraciones, tamaños de `xs` a `xl`) son los valores por defecto de Tailwind v4: se documentan y los usa el visor, pero en nexora-fit ya existen como utilidades (`p-4`, `shadow-lg`, `duration-150`).
- Fuera del bloque, y propios de nexora-fit, quedan los `@import` (`tailwindcss`, `tw-animate-css`, `shadcn/tailwind.css`), `@custom-variant dark (&:is(.dark *))` y `@layer base`.

```sh
# Desde este repositorio, con nexora-fit clonado al lado:
npm run sync -- ../nexora-fit            # comprueba; no escribe. Sale con 1 si los valores difieren
npm run sync -- ../nexora-fit --write    # reemplaza el bloque en src/app/globals.css
```

### Tema y fuentes

- El tema oscuro es la clase `dark` en un contenedor (`<section className="dark bg-background text-foreground">`, la raíz del layout `(student)`, el `Header` y el `Footer`). No hay selector de tema ni `next-themes`.
- Las fuentes se cargan en `src/app/layout.tsx` con `next/font/google`, que crea las variables que usa el bloque (`--font-bebas-neue`, `--font-inter`):

```tsx
const bebasNeue = Bebas_Neue({ weight: "400", subsets: ["latin"], variable: "--font-bebas-neue", display: "swap" });
const inter = Inter({ subsets: ["latin"], variable: "--font-inter", display: "swap" });
// <html lang="es-CO" className={`${bebasNeue.variable} ${inter.variable}`}>
```

- Los `.woff2` de [`fonts/`](../fonts/README.md) son solo para el visor sin conexión.

## Primera adopción (hecha)

[nexora-fit#108](https://github.com/AlexPoveda2/nexora-fit/pull/108) (rama `chore/adoptar-design-system`) hizo la primera adopción junto con esta rama del design system (`docs/ajustes-adopcion`):

- `npm run sync -- <nexora-fit> --write` agregó los marcadores al bloque de `globals.css` (antes respondía «mismos tokens; faltan los marcadores») y el token nuevo `destructive-foreground`. Desde ahí `npm run sync -- ../nexora-fit` sin `--write` debe salir con 0.
- `docs/webSite/design-system.md` es el puntero de abajo; la §8.1 de `guia-desarrollo-front.md` y `CLAUDE.md` apuntan a este repositorio; los comentarios de `src/shared/ui/` citan las specs.
- Las [diferencias conocidas](#diferencias-conocidas) quedaron resueltas: las de accesibilidad e idioma en el código de nexora-fit y las menores en las specs de aquí.
- **Sin paso de CI todavía.** Este repositorio pasa a privado, así que la CI de nexora-fit no puede clonarlo sin una credencial (deploy key o token de solo lectura). Cuando exista, un job que clone este repositorio y corra `npm run sync -- <nexora-fit>` sin `--write`.

Los pasos que siguió, por si hay que repetirlos en otro consumidor:

1. Desde este repositorio: `npm run sync -- ../nexora-fit` (debe salir con 0) y luego `npm run sync -- ../nexora-fit --write`.
2. `git diff src/app/globals.css` debe mostrar **solo** los marcadores (y los tokens nuevos, si los hay). Si muestra algo más, alguien cambió tokens a mano: ese cambio va primero a `tokens.json`.
3. Reemplazar la copia local de la spec por un puntero (plantilla abajo) y cambiar las referencias en la guía, `CLAUDE.md` y los comentarios.
4. `make check`, revisión en el navegador a 360, 768 y 1280 px y PR contra `develop`.

Plantilla para `docs/webSite/design-system.md`:

```markdown
# Design system: frontend

El design system de Nexora Fit vive en el repositorio
[nexorafit-design-system](https://github.com/AlexPoveda2/nexorafit-design-system): tokens (`tokens.json`),
dirección visual, reglas de UX, una spec por componente y un visor que se abre sin servidor.

- Tokens: no se editan en `src/app/globals.css`; se cambian allá y se sincronizan (`docs/ADOPCION.md`).
- Componentes: se implementan aquí, en `src/shared/ui/`, siguiendo `components/<Nombre>/README.md`.
- Checklist de UI para cada PR: `docs/UX.md` de ese repositorio.
```

## Cambiar un token

1. PR en este repositorio: editar `tokens.json`, `npm run tokens`, `npm run verify` (incluye el contraste) y revisar el visor en los dos temas. Si cambia una regla, actualizar [VISUAL.md](VISUAL.md).
2. Tras el merge, PR en nexora-fit con `npm run sync -- ../nexora-fit --write`. El diff de `globals.css` muestra exactamente el cambio. `make check` y capturas a 360, 768 y 1280 px de las pantallas afectadas.
3. Un token nuevo que nexora-fit necesita como utilidad lleva `source: "nexora"`; si Tailwind ya lo trae, `source: "tailwind"`.

## Ciclo de un componente

| Estado | Dónde | Qué significa |
|---|---|---|
| **Draft** | Este repositorio | Spec en `components/<Nombre>/README.md` con `**Estado:** Draft`, vista previa en `visor/c/<Nombre>.html`, entrada en el catálogo y en la lista `drafts` del visor (sale marcado «Borrador»). Aún no existe en nexora-fit |
| **Build** | nexora-fit | Issue y rama en nexora-fit que lo implementa en `src/shared/ui/` (o en el `ui/` de su feature) con shadcn/Radix, los tokens y todos los estados de la spec; pruebas por rol y texto; revisión a 360 px. La spec pasa a `**Estado:** Build` con la ruta del archivo |
| **Shipped** | nexora-fit `develop` | Mergeado. La spec pasa a `**Estado:** Shipped` y sale de `drafts`. La vista previa queda como referencia de los estados |

- Un cambio a un componente Shipped empieza aquí (spec y vista previa) y luego va a nexora-fit en un PR que la cite. Si nexora-fit necesita un ajuste urgente, se hace allá y en el mismo día se actualiza la spec aquí.
- Nombres genéricos, como shadcn: `Button`, `Badge`, `Card`, `Dialog`. El aspecto de Nexora va en `variant` y `size`, nunca en el nombre (`ButtonNexora`).
- `className` en nexora-fit es para layout (ancho, márgenes, rejilla); no para recolorear un componente. Si hace falta otro aspecto, es una variante nueva y empieza aquí.

## Ajustes históricos a la guía del front

Decisiones tomadas al crear el design system (HUF-2) que cambiaron la §8.1 de `guia-desarrollo-front.md`:

| # | Antes | Ahora | Por qué |
|---|---|---|---|
| 1 | `--primary: var(--color-rojo)` | `--primary` negro en claro y blanco en oscuro; el rojo es `--cta` | shadcn usa `primary` en casillas, progreso, pestañas y botones por defecto: todo saldría rojo y el rojo dejaría de vender |
| 2 | `--color-gris` para texto secundario | `acero` en claro; `gris` en oscuro y bordes de campos | El gris da 3,45:1 sobre blanco y no pasa AA |
| 3 | Un solo rojo | `rojo-vivo` para texto rojo sobre negro y `rojo-oscuro` para el hover | El rojo base da 3,96:1 sobre negro |
| 4 | Solo tema claro | Tema oscuro con `.dark` por sección y por área | La landing alterna fondos y el área del alumno es oscura |
| 5 | `@theme` con las fuentes | Fuentes en `@theme inline` | Las utilidades usan la variable que crea `next/font` |

## Diferencias conocidas

Una abierta: la insignia «Ahorra X %» (abajo, en la segunda ronda). Las que había entre la spec original (`docs/webSite/design-system.md` de nexora-fit) y el código se resolvieron en la primera adopción:

| Diferencia | Se resolvió en | Resultado |
|---|---|---|
| `Tabs`: lista de 32 px y activa en `background` con sombra | Código | Pestañas de 44 px (`min-h-11`); activa en `primary` ([Tabs](../components/Tabs/README.md)) |
| `Header`: 64 px siempre, `z-50`, botón `sm` en celular, logo en mayúsculas | Código | 56 px en celular y 64 px desde `md`, `z-40`, botón de 44 px, logo «Nexora Fit» ([Header](../components/Header/README.md)) |
| `Header`: fondo sólido en vez de `bg-background/95` con desenfoque | Spec | Fondo sólido; la variante transparente es de la landing |
| Error de campo en `destructive` | Código | Borde y anillo `danger` en todos los controles con `aria-invalid` |
| Botón de cerrar en inglés («Close») | Código | «Cerrar» en `Dialog`, `Sheet` y `DialogFooter` |
| `destructive` con `text-white` | Código y token | Token `destructive-foreground` |
| `Toaster`: error con `OctagonX` | Código | `CircleAlert` |
| Campos en `rounded-lg` (8 px) · `Dialog` y `AlertDialog` en `rounded-xl` (12 px) | Spec | [VISUAL.md](VISUAL.md#bordes-radios-y-elevación) |
| Overlays en 100 ms (`Dialog`, `AlertDialog`) y 200 ms (`Sheet`) | Spec | [Movimiento](VISUAL.md#movimiento) y token `duration-overlay` |
| Sombras en oscuro (`Header`, `Sheet`) | Spec | Excepción documentada: no se agregan sombras nuevas en oscuro |
| Foco shadcn (borde `ring` + anillo de 3 px al 50 %) | Spec | [VISUAL.md](VISUAL.md#bordes-radios-y-elevación) |
| `Checkbox` con `rounded-[4px]` | Spec (y `rounded-sm` en código, mismo valor) | 4 px |
| Interlineados de Inter | Spec | Los de Tailwind v4 ([Tipografía](VISUAL.md#tipografía)) |
| Sin token para la sombra de `BuyBar` | Spec (segunda ronda) | `BuyBar` no lleva sombra: `border-t` y fondo `background/95` con desenfoque |
| Sin token para la capa de texto sobre fotos | Pendiente | Hoy es la capa de [Texto sobre fotos](VISUAL.md#imágenes) con utilidades de la paleta |

### Segunda ronda: landing y página del deporte

Diferencias que nexora-fit anotó al construir la landing y `/planes/[deporte]` (TF-12 a TF-15, en su `docs/webSite/design-system.md`, «Diferencias pendientes de llevar al design system»):

| Componente | La spec decía | El código hace | Se resolvió en | Resultado |
|---|---|---|---|---|
| `PriceTag` | Tachado con `aria-label` | Texto oculto (`sr-only`) «Antes … , ahora» | Spec | [COMPONENTES.md](COMPONENTES.md#compartidos) y [Precios](UX.md#precios): los lectores ignoran `aria-label` en `<s>` |
| `PackBanner` | Tachado en blanco al 70 % | Blanco al 100 % | Spec | Al 70 % sobre rojo da ≈ 2,9:1 y no pasa AA para texto de 18 px |
| `SampleDayPreview` | Relleno con `blur-sm` | `blur-xs` (4 px) | Spec | [Contenido bloqueado](UX.md#contenido-bloqueado): en Tailwind v4 `blur-sm` son 8 px |
| `PlanHeader` | `priority` solo en el hero | `priority` también en la foto de `/planes/[deporte]` | Spec | [Imágenes](VISUAL.md#imágenes): `priority` en la imagen del LCP de cada página |
| `BuyBar` | Sombra hacia arriba (pendiente de token) | `border-t` y `background/95` con desenfoque, sin sombra | Spec | [Elevación](VISUAL.md#bordes-radios-y-elevación): la marca es plana y no se agregan sombras sin token |
| `BuyBar`, enlace al pack | `link` (subrayado solo en hover) | Subrayado siempre, se quita en hover; 44 px de alto | Spec | Fuera de un párrafo, sin subrayado no se distingue del texto |
| `PriceTag` y `PackBanner` | Insignia `cta` «Ahorra X %» cuando hay tachado | No la muestra | **Código (abierta)** | La spec se queda; nexora-fit la agrega derivando el porcentaje de `price_cop` y `full_price_cop` ([nexora-fit#115](https://github.com/AlexPoveda2/nexora-fit/issues/115)) |

Nota de implementación, no de la spec: `cn()` de nexora-fit (`src/shared/lib/utils.ts`) registra los tamaños propios (`text-hero`, `text-display-*`, `text-price-lg`) como tamaños de fuente. Sin eso, `tailwind-merge` los toma por colores y `cn("text-display-3", "text-price")` borra el tamaño. Un token de tamaño nuevo con `source: "nexora"` se agrega también ahí.

Al fusionar esto, nexora-fit quita la sección «Diferencias pendientes de llevar al design system» de su `docs/webSite/design-system.md` (o la deja solo con la insignia, apuntando aquí).

### Tercera ronda: landing del video, `/acceder` y vista del plan

Cambios que nexora-fit hizo primero en código, por pedido de Alex (issues #187, #188 y #189; PR #191, #192 y #193), y que la spec adopta:

| Área | La spec decía | El código hace | Se resolvió en | Resultado |
|---|---|---|---|---|
| Ritmo de la landing | 10 secciones con Deportes oscuro y el pack como sección roja | Vistas del video de referencia: catálogo en `muted`, Contenido oscuro, Precios con la tarjeta roja del pack, Contacto en carbón | Spec | [Ritmo de la landing](VISUAL.md#ritmo-de-la-landing) |
| `Hero` | `secondary` «Quiero un plan personalizado» | `outline` «Cómo funciona»; antetítulo y «Hola, querido atleta» con la última palabra en rojo | Spec | [Reglas del rojo](VISUAL.md#reglas-del-rojo-siempre): dos acentos que no venden, documentados y cerrados |
| `About`, `DirectAccessCta` | Secciones de la landing | Ya no existen: la bienvenida pasó al hero y «Soy Sam» a `CustomPlan` | Spec | [COMPONENTES.md](COMPONENTES.md#sitio-público-catalog) |
| `SportCards` | Tarjetas de la landing | En la landing, `PlanCatalog` + `LevelPanel`; `SportCards` queda en `/pack-completo` | Spec | [COMPONENTES.md](COMPONENTES.md#sitio-público-catalog) |
| `Header` | Desde `md`: «Planes» y «Ya tengo código» | Desde `lg`, las cinco secciones de la landing; también en el menú del celular | Spec | [Header](../components/Header/README.md) y su vista previa |
| `Footer` | Una fila: Instagram, legales y el año | Dos franjas: marca y secciones; legales, Instagram y el año | Spec | [Footer](../components/Footer/README.md) y su vista previa |
| `/acceder` | Claro, formulario solo; el footer quedaba a media pantalla | Pantalla dividida con `AccessPanel`, `CodeHelp` y el footer siempre abajo | Spec | [Temas](VISUAL.md#temas-por-área) y [COMPONENTES.md](COMPONENTES.md#acceso) |
| `LevelTabs`, `WeekAccordion` | Pestañas de nivel y una semana por ítem de acordeón | `LevelPicker`, `WeekDayNav` (todas las semanas y días a la vista), `DayPager` y `PlansProgress` | Spec | [COMPONENTES.md](COMPONENTES.md#área-del-alumno-tema-oscuro) |

Pendiente de las fotos de Sam: las tarjetas del catálogo, el plan personalizado y el panel de `/acceder` usan las fotos provisionales de `src/shared/ui/images`.

Una diferencia nueva se anota aquí con su decisión (código o spec) y se cierra en el PR que la resuelve.

## Próximos pasos

- **Contratos de pantalla** (`docs/ui-contracts/`): landing, página del deporte, checkout, resultado del pago, acceder, «Mis planes», día de rutina, inicio del panel, listas y detalle del panel, editor de rutinas.
- Specs y vistas previas de `Command`, `DropdownMenu` e `InputGroup`, y de los componentes de producto que se repiten (`PriceTag`, `AccessCodeCard`, `PlanCard`, `BuyBar`, `AdminShell`).
- Etiqueta de versión (`v1.0.0`) al fusionar la primera adopción, para citar la versión en cada PR de sincronización.
- Credencial de solo lectura para que la CI de nexora-fit compruebe el bloque de tokens.
- Spec de `InputGroup` (hoy mide 32 px, por debajo del objetivo táctil).
