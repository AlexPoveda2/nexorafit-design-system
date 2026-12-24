# Nexora Fit · Contratos de componentes

Qué debe cumplir cada componente y dónde vive. Cada componente base tiene una spec en `components/<Nombre>/README.md` y una vista previa en el [visor](../visor/index.html); el aspecto general está en [VISUAL.md](VISUAL.md) y el comportamiento en [UX.md](UX.md).

## Dónde vive cada cosa

- **Aquí:** la spec (props, variantes, estados, reglas «No») y una vista previa en HTML y CSS plano que reproduce las clases de Tailwind con los tokens. La vista previa es una referencia: no es el componente de producción ni prueba su accesibilidad.
- **En nexora-fit:** la implementación de producción, en `src/shared/ui/` (shadcn/ui + Radix + Tailwind v4) para los componentes base y en el `ui/` de cada feature para los de producto. Los componentes base **no reciben lógica de negocio**; si uno se repite en tres features, sube a `shared/ui`.
- Ningún componente define colores propios: usan los tokens semánticos.

El ciclo Draft → Build → Shipped y la forma de llevar los cambios a nexora-fit están en [ADOPCION.md](ADOPCION.md).

## Comportamiento obligatorio

- Resolver los estados que apliquen: normal, hover, foco, presionado, deshabilitado, cargando, error y éxito.
- **Botones:** texto verbo + objeto, `type` explícito, estado de carga sin cambiar de tamaño y sin doble envío. La API sigue protegiéndose de duplicados.
- **Campos:** etiqueta visible, ayuda y error asociados (`aria-describedby`), `aria-invalid`, 16 px y 44 px. Los grupos de casillas o radios van en `fieldset` + `legend`.
- **Overlays** (`Dialog`, `AlertDialog`, `Sheet`, `Select`): atrapan el foco, tienen nombre accesible, cierran con Esc y devuelven el foco al disparador. Las listas y menús se abren en un portal, por encima de todo, sin recortarse.
- **Estados de datos:** carga con `Skeleton`, vacío con `EmptyState`, error con `ErrorState`; nunca ceros inventados.
- **Íconos:** decorativos con `aria-hidden`; botones de solo ícono con `aria-label`. El estado nunca depende solo del color.
- **Objetivos táctiles:** 44 px como mínimo en todo lo que se toca; `sm` (36 px) solo en tablas del panel en escritorio.

## Componentes base

Todos están **Shipped** en `nexora-fit/src/shared/ui/`.

| Grupo | Componentes |
|---|---|
| Acciones | [Button](../components/Button/README.md) |
| Formularios | [Label](../components/Label/README.md) · [Input](../components/Input/README.md) · [Textarea](../components/Textarea/README.md) · [Select](../components/Select/README.md) · [Checkbox](../components/Checkbox/README.md) · [RadioGroup](../components/RadioGroup/README.md) |
| Navegación | [Tabs](../components/Tabs/README.md) |
| Visualización | [Badge](../components/Badge/README.md) · [Card](../components/Card/README.md) · [Table](../components/Table/README.md) · [Accordion](../components/Accordion/README.md) · [Separator](../components/Separator/README.md) |
| Overlays | [Dialog](../components/Dialog/README.md) · [AlertDialog](../components/AlertDialog/README.md) · [Sheet](../components/Sheet/README.md) |
| Feedback | [Toaster](../components/Toaster/README.md) · [Progress](../components/Progress/README.md) · [Skeleton](../components/Skeleton/README.md) · [EmptyState](../components/EmptyState/README.md) · [ErrorState](../components/ErrorState/README.md) |
| Layout | [Header](../components/Header/README.md) · [Footer](../components/Footer/README.md) |

**Sin spec todavía** (existen en `src/shared/ui/` pero no en el visor): `Command` (buscador de videos y alumnos), `DropdownMenu` (menú de sesión y acciones de fila) e `InputGroup`. Se agregan con el mismo proceso.

## Componentes de producto

Viven en el `ui/` de su feature y se arman con los componentes base y los tokens. Aún no tienen spec propia ni vista previa: esta es su referencia hasta que la tengan. Los que estén en `shared/ui` se marcan.

### Compartidos

| Componente | Anatomía y reglas |
|---|---|
| `PriceTag` | Precio en `font-display text-price-lg text-price` con `formatCop()`. Si hay precio tachado, va antes, en `text-lg text-muted-foreground line-through`, con texto oculto (`sr-only`) «Antes … , ahora» alrededor (no `aria-label`: los lectores lo ignoran en `<s>`). Si hay ahorro, insignia `cta` «Ahorra X %». `tone="on-cta"` sobre la sección roja: todo en `cta-foreground` |
| `Captcha` | Turnstile `managed`, ancho completo en celular, justo encima del botón de enviar. Tema según la sección |

### Sitio público (`catalog`)

| Componente | Anatomía y reglas |
|---|---|
| `Hero` | Pantalla completa menos la barra (`min-h-[calc(100svh-3.5rem)]`). Foto o video con capa (desde `md`, otra capa de izquierda a derecha bajo el texto). Antetítulo con borde «Entrena online · donde estés» (cabe en una línea a 360 px), título `text-hero` «Hola, querido atleta» con la última palabra en `text-cta`, bienvenida en `text-lg`, `cta` «Ver planes» con `ArrowRight` y `outline` «Cómo funciona»; apilados a todo el ancho en celular. Video `muted`, `loop`, `playsInline`, `poster`; sin autoplay con `prefers-reduced-motion` |
| `Eyebrow` | Antetítulo de cada sección de la landing: `text-xs font-semibold uppercase` con tracking amplio en `muted-foreground`, precedido de una raya `bg-cta` de 24 × 2 px con `aria-hidden` |
| `HowItWorks` | `Eyebrow` opcional y título. 3 pasos: ícono de 24 px en un cuadro `bg-primary` de 48 px, número grande en `font-display text-display-1 text-muted-foreground/40` (`aria-hidden`: el `<ol>` ya anuncia el orden), título `text-display-3` y una línea. Desde `md`, 3 columnas separadas por `divide-x`. `tone`: `muted` (por defecto, `/acceso-directo`) o `background` (landing) |
| `PlanCatalog` | Landing, `id="deportes"`: «Elige tu deporte» con una línea a la derecha desde `lg` y una tarjeta grande por plan (1 columna; 2 desde `md`) sobre `muted`. Tarjeta `card` con borde: foto 16:9 (la de Sam o la provisional del deporte en `grayscale`) con insignia «N videos» sobre `negro/85`, nombre en `text-display-2`, una línea, `LevelPanel`, precio `PriceTag sm` con «Incluye Básico + Intermedio», `cta lg` «Quiero este plan» al checkout del plan y el enlace subrayado de 44 px «Ver el plan completo». Ambos enlaces llevan el nombre del plan en `sr-only`. Sin producto activo: «Pronto a la venta» y sin botón |
| `LevelPanel` | Selector «Básico / Intermedio» (`role="group"` con nombre y botones `aria-pressed` de 44 px dentro de un borde con `p-1`; el activo en `primary`, nunca rojo) y lo del nivel elegido: el resultado (`outcome`) y una lista con `Check` («N videos de técnica», «Rutina escrita de N semanas», «N sesiones por semana», «N min por sesión»), en 2 columnas solo si la tarjeta es ancha, y «Necesitas: …» si hay equipo. Todo sale de `/plans/{slug}` |
| `TrainingContent` | Landing, `id="contenido"`, oscura. Arriba: el video de muestra gratis del primer plan que lo tenga (`VideoPlayer` con marco desplazado y pie «Así se ve una clase técnica: {título}») y, al lado desde `lg`, «N videos de técnica» con la lista por deporte (conteo e insignias `outline` por categoría). Abajo: «Rutinas escritas día a día» y una `Card` con el día de muestra: título, deporte y minutos, el primer bloque real y `Lock` + «N bloques más en el plan completo». Si la API no trae nada de esto, no se muestra |
| `Pricing` | Landing, `id="precios"`: «Un pago. Acceso al instante.», centrado. Dos tarjetas (`max-w-4xl`): un deporte (`card` con borde, el menor precio de los planes a la venta con «Desde» si no todos cuestan igual, viñetas `Check` y `outline` «Elegir mi deporte» que baja al catálogo) y el pack (`bg-cta`, insignia invertida «Mejor opción», `PriceTag tone="on-cta"` con tachado y «Ahorra X %», botón `default` en oscuro «Comprar pack completo» y el enlace «Qué incluye el pack») |
| `CustomPlan` | Landing, `id="plan-personalizado"`, `muted`. Foto de Sam 4:5 en `grayscale` con marco desplazado `bg-primary`; antetítulo, «¿Quieres algo a tu medida?», «Soy Sam…» y 3 pasos numerados en cuadros `bg-primary` separados por `divide-y`: «Plan general» (precio de un deporte), «Chat directo» (precio y días del acceso directo) y «Plan personalizado» (sin precio: se cotiza en el chat). Montos en `font-display text-price`. Un `cta` «Hablar con Sam». Solo si el acceso directo está a la venta |
| `PackBanner` | Encabezado de `/pack-completo` (en la landing, el pack es la tarjeta de `Pricing`). Sección `bg-cta text-cta-foreground`: «Llévate los 4 deportes», tachado en blanco al 100 % (al 70 % da ≈ 2,9:1 sobre rojo y no pasa AA), precio en blanco y botón `default` sobre oscuro «Comprar pack completo» |
| `SportCards` | Solo en `/pack-completo`, sin precios: foto 4:5 de borde a borde, nombre en `text-display-3`, una línea, insignia «Básico + Intermedio» y `outline` «Ver plan». Toda la tarjeta es el enlace |
| `Includes` | Solo en `/pack-completo`. 2 columnas desde `md`: ícono de 24 px + título + una línea |
| `Faq` | `id="preguntas-frecuentes"`. `Eyebrow` «Preguntas frecuentes» y título «Antes de empezar» a la izquierda (un tercio desde `lg`) y el `Accordion` a la derecha, con `border-t`. Las respuestas quedan en el HTML (`forceMount`) |
| `Contact` | Landing, `id="contacto"`, oscura en `muted` (carbón). «Escríbeme y damos el siguiente paso», una línea y, a la derecha desde `lg`, `default` «@nexorafit» (Instagram, otra pestaña, con `AtSign`) y `outline` «Chat directo con Sam» (`MessageCircle`, a `/acceso-directo`, solo si está a la venta). Sin botón rojo. El WhatsApp de Sam no es público |
| `PlanHeader` | Foto 3:2 / 21:9 con capa y `priority` (es el LCP de `/planes/[deporte]`), nombre en `text-display-1`, descripción de 2 o 3 líneas y viñetas «Para quién es» con `Check` |
| `LevelCards` | Dos tarjetas: nivel, fila «4 semanas · 3 días · 50 min» con íconos de 16 px y «Qué logras» |
| `Syllabus` | Lista por categoría (título `text-xl`) con títulos de video y `CirclePlay` en `muted-foreground`. Solo títulos |
| `SampleDayPreview` | Contenido bloqueado ([UX.md](UX.md#contenido-bloqueado)) |
| `EquipmentList` | Insignias `neutral` |
| `BuyBar` | Celular: barra fija abajo de 64 px con `PriceTag` y `cta` «Comprar», `border-t` y fondo `background/95` con `backdrop-blur`, sin sombra. Desde `lg`: tarjeta lateral `sticky top-20`. Debajo, enlace «o llévate el pack completo por $X» subrayado siempre (se quita en hover) y de 44 px de alto: fuera de un párrafo, sin subrayado no se distingue del texto |

### Checkout

| Componente | Anatomía y reglas |
|---|---|
| `CheckoutForm` | Tema claro, una columna `max-w-md`: nombre, correo, WhatsApp (opcional), términos, `Captcha` y `cta lg` «Pagar $ X» a todo el ancho. Debajo, `Lock` + «Pago seguro con Wompi». Con sesión de alumno, el correo va fijo (`read-only`, fondo `muted`) con la ayuda «Es el correo de tu cuenta: la compra se suma a tus planes» (y «se descuenta lo que ya pagaste» si hay crédito), y debajo una fila `text-sm` `muted`: «¿Comprar con otro correo?» + botón `link` «Cerrar sesión» (44 px de alto, subrayado). Si hay crédito, la fila añade «Sin tu sesión no se descuenta lo ya pagado.». Cierra la sesión sin confirmar y recarga el checkout como visitante; mientras se abre el pago está deshabilitado, y mientras cierra, «Pagar» también |
| `OrderSummary` | Tarjeta `muted` arriba en celular y a la derecha en `lg`: producto, qué incluye, duración del acceso, crédito en `success` y total en `PriceTag` |
| `PaymentResult` | Un estado por pantalla, centrado, ícono de 48 px: cargando (`LoaderCircle` + «Estamos confirmando tu pago…», `aria-live="polite"`), aprobado (`CircleCheck` + `AccessCodeCard`), pendiente (`TriangleAlert` + «Te enviaremos el código a tu correo apenas se apruebe»), rechazado o expirado (`CircleAlert` + `cta` «Intentar de nuevo») |
| `AccessCodeCard` | Código de acceso ([UX.md](UX.md#código-de-acceso)) |

### Acceso

| Componente | Anatomía y reglas |
|---|---|
| `AccessView` | `/acceder` en pantalla dividida que llena el alto entre la barra y el footer (el layout público es `flex min-h-svh flex-col` y el `main` crece, así que el footer siempre queda abajo). En celular, `AccessPanel` arriba como franja y el formulario debajo; desde `lg`, mitad y mitad. Formulario `max-w-md` centrado en su columna, título en `text-display-2` |
| `AccessPanel` | Decorativo (el h1 es el del formulario). Foto del hero con capa `from-negro via-negro/60 to-negro/10`, «Área del alumno» en antetítulo y «Tu plan te espera» en `text-display-2` (`lg:text-display-1`). Desde `lg` suma 3 ventajas con ícono en `muted-foreground` (`CalendarCheck`, `CirclePlay`, `TrendingUp`) y alinea el texto con el logo de la barra. En celular mide 176 px (`min-h-44`) y sin la lista, para dejar el formulario a la vista |
| `CodeHelp` | Solo en modo canjear, debajo del formulario: `<details>` «¿Dónde está mi código?» de 44 px con `ChevronDown` que gira (sin animación con `prefers-reduced-motion`). Dentro: una maqueta del correo «Tu acceso a Nexora Fit» con el código `NXF-XXXX-XXXX` en `font-mono`, y viñetas: el correo de recuperación, copiar y pegar el código, revisar Spam y Promociones, y que la referencia de la orden no es el código |
| `RedeemForm` | «Entra con tu código», campo de código en `font-mono text-xl tracking-widest uppercase`, `default lg` «Entrar» y enlace «¿Perdiste tu código?». El `Captcha` aparece solo si la API lo pide |
| `RecoverForm` | Correo, `Captcha` y «Enviarme el código». Siempre el mismo mensaje en `success`: «Si el correo tiene compras, te llegará un mensaje en unos minutos» |
| `MagicLinkHandler` | Carga centrada; si el enlace venció, `ErrorState` y el formulario de recuperar |
| `SessionMenu` | `ghost` con el nombre y `ChevronDown`: «Cerrar sesión» y «Cerrar sesión en otros dispositivos» (con `AlertDialog`) |

### Área del alumno (tema oscuro)

| Componente | Anatomía y reglas |
|---|---|
| `CustomPlanBanner` | Primera tarjeta de «Mis planes», a todo el ancho, borde `cta` de 2 px: «Tu plan personalizado» y `default` «Entrenar» |
| `PlanCard` | Foto 16:9, nombre en `text-display-3`, `Progress` con «5 de 24 días», vencimiento en `text-sm text-muted-foreground` y `default` «Entrenar». Por renovar: insignia `warning` «Vence en N días» y `cta` «Renovar» |
| `LockedPlanCard` | Como `PlanCard` con la foto en gris, `Lock`, `PriceTag` y `cta` «Desbloquear». Después de los comprados |
| `UpgradeCard` | «Completa el pack por $ X» con `cta`. Solo si aplica |
| `DirectAccessCard` | `MessageCircle`, «Habla con Sam» y días restantes (insignia `warning` si quedan 3 o menos). `default` «Llenar cuestionario» o «Escribirle a Sam por WhatsApp» (otra pestaña) |
| Vista del plan | `/mis-planes/[plan]`: niveles y semanas a la izquierda, el día al centro y el progreso a la derecha. Rejilla de una columna (`minmax(0,1fr)`, para que nada desborde a 360 px); desde `lg`, `14rem` + día; desde `xl`, `14rem` + día + `17rem`. Entre `lg` y `xl`, `PlansProgress` va arriba del día. La columna izquierda es `sticky top-24` desde `lg` con alto máximo y scroll propio |
| `LevelPicker` | Grupo con nombre «Nivel» y botones `aria-pressed` de 44 px sobre `muted` con `p-1`: «Básico» e «Intermedio» con «4 sem · 3 días/sem» debajo. El activo en `background` con `shadow-sm`. Dos columnas en celular y una desde `lg`. Al cambiar de nivel, el foco no se pierde. Los personalizados no lo muestran |
| `WeekDayNav` | `nav` «Semanas». En celular, las semanas en tarjetas de 160 px con scroll horizontal (`snap-x`); desde `lg`, una lista vertical. Cada semana: «Semana N» y «x/y» días completados (`sr-only` «días completados»). Cada día es un botón de 44 px con ícono (`CircleCheck` en `success` si está hecho, `Moon` si es descanso, `Circle` si no), «Día N» y su título; el elegido lleva `aria-current="step"` y fondo `accent`. Al abrir, la lista se desplaza sola al día elegido sin mover la página |
| `DayPager` | `nav` «Otros días» debajo del día: dos botones `outline` de 44 px, «Anterior» y «Siguiente» con `ArrowLeft` / `ArrowRight` y «Semana N · Día M». Cruza de semana. Con el día ya completado, «Siguiente» pasa a `default`. Al cambiar de día, el foco va al título del día |
| `PlansProgress` | Tarjeta «Tu progreso» (antetítulo en h2). El plan abierto en grande: nombre y porcentaje en `text-display-3`, `Progress` (`primary` sobre `secondary`, nunca rojo) y «x de y días» con `CircleCheck` si terminó. Debajo, «Tus otros planes»: un enlace de 44 px por plan con nombre, porcentaje, barra de 6 px y días (2 columnas; una desde `xl`). Siempre muestra todos los planes del alumno; el personalizado suma el suyo. Cargando: `Skeleton` con `role="status"`. Si falla, no se muestra |
| `DayRoutine` | Tarjeta `card` con borde: antetítulo «Semana N», título h2 «Día 1 · Guardia y recto» en `text-display-3` y «50 min»; bloques en h3 `text-xl` con su lista de `ExerciseRow`; al final, el botón de día completado ([UX.md](UX.md#día-completado)). Día sin bloques: «Día de descanso». Semana o nivel vacío: su propio `EmptyState` |
| `ExerciseRow` | Nombre en `font-medium`, datos en `text-sm text-muted-foreground` separados por «·», notas en `text-sm` itálica y un `outline` de 44 px por video (`Play` + título corto) que abre `VideoModal` |
| `TechniquesGrid` | Posters 16:9 por categoría con título y duración (`text-xs`, `tabular-nums`) |
| `QuestionnaireForm` | Una columna: deportes y equipo con `Checkbox`, nivel con `RadioGroup`, días con `Select` (1 a 7), lesiones con `Textarea` y «Solo Sam ve esta información». `default lg` «Enviar cuestionario» |

### Reproductor

| Componente | Anatomía y reglas |
|---|---|
| `VideoPlayer` | 16:9 `bg-negro rounded-lg overflow-hidden`, `poster`, `playsInline`. Antes de reproducir, botón ▶ centrado de 64 px (`rounded-full bg-negro/60`) con `aria-label="Reproducir {título}"`. Cargando: `Skeleton` 16:9. Error: `ErrorState` en el mismo contenedor |
| `Watermark` | Correo del alumno en `font-mono text-xs` (`md:text-sm`), `text-blanco/30`, `pointer-events-none select-none`, `aria-hidden`. Cambia de posición cada 30 s; sin animación con `prefers-reduced-motion` |
| `VideoModal` | `Dialog` con título, `VideoPlayer` y descripción. En celular ocupa todo el ancho |

### Panel de admin (tema claro)

| Componente | Anatomía y reglas |
|---|---|
| `AdminShell` | Desde `lg`: barra lateral oscura de 240 px con «Nexora **Fit**» («Fit» en `cta`). Por debajo: barra superior con una raya `cta` y el título, y navegación inferior de 5 destinos de 44 px (Inicio, Ventas, Alumnos, Videos, Más en un `Sheet`). Ícono + etiqueta siempre; el activo en `cta` (barra lateral) o en `price` con raya `cta` arriba (barra inferior), con `aria-current="page"`. Lleva la clase `area-panel` (radio de 12 px, [VISUAL.md](VISUAL.md#bordes-radios-y-elevación)) |
| `AdminScreen` | Pantalla del panel del alto visible (entre las barras en celular, todo el alto desde `lg`, mínimo 384 px). La página no se desplaza: título y filtros fijos, y la lista en un cuadro `min-h-0 flex-1 overflow-auto` con el encabezado de la tabla `sticky` y la paginación debajo. La usan Ventas y Alumnos |
| `LoginForm` · `OtpForm` | Centrados `max-w-sm`. OTP de 6 dígitos con `inputMode="numeric"` y `autoComplete="one-time-code"` |
| `KpiTiles` | Ventas de hoy, semana y mes en `font-display text-display-2 tabular-nums`; el monto en `text-price` (único rojo del inicio) y la cantidad en `text-sm text-muted-foreground` |
| Listas del panel | `RecentPayments`, `OrdersTable`, `KeySearch`, `DirectAccessList`, `CustomPlansList`, `VideosTable`, `ProductsTable`: tabla desde `md` dentro de un cuadro `rounded-lg border` con el encabezado en `muted`; en celular, tarjetas (o filas dentro de un cuadro en `OrdersTable` y `KeySearch`); filtros en una fila con scroll horizontal en celular |
| `OrderDetail` | Referencia en `font-mono` e insignia de estado; datos en `dl` de dos columnas desde `md`; acciones abajo, las irreversibles con `AlertDialog` |
| `KeyDetail` | Desde `lg`, dos columnas. Izquierda: un cuadro con avatar (iniciales sobre `cta`), nombre, ID, insignia e «Información personal» en `dl`, y un cuadro «Acciones» (botones a todo el ancho, «Regenerar código» en `destructive`). Derecha: un cuadro por «Accesos», «Dispositivos», «Órdenes», «Créditos» y «Cuestionario», con su ícono en pastilla `cta/10`, el contador en `muted` y filas separadas por `divide-y`. En celular, una columna en ese orden |
| `CategoryManager` | Un cuadro por deporte (código en pastilla `cta`, nombre, «N categorías», `outline` «Nueva» y la lista con código, nombre, orden y editar). Selector «Vista» (`role="group"`, botones `aria-pressed`, activo en `primary`): «Cuadrícula» de a dos por fila desde `md` y «Carrusel» en una fila con *scroll snap* y botones «Deporte anterior» / «Deporte siguiente» que se apagan en los extremos. La vista se recuerda en `localStorage` |
| `CustomPlanForm` | Buscador de alumno (`Command`), precio y crédito en `success`. Al crear el link: `cta` «Copiar link de pago» y `outline` «Enviar por WhatsApp» |
| `VideoForm` · `UploadProgress` | ID en `font-mono` validado con el formato `BOX-GOL-001`. `Progress` con porcentaje y «No cierres esta pestaña»; si falla, «Reanudar» |
| `PlanTree` | Nivel → semana → día como `Accordion` anidado; en celular, tocar un día abre `DayEditor` a pantalla completa |
| `DayEditor` · `ExerciseEditor` | Editor de rutinas ([UX.md](UX.md#editor-de-rutinas-en-el-celular)) |
| `ImportRoutineDialog` | `Textarea` con la rutina y vista previa a la derecha (abajo en celular). IDs desconocidos marcados con `danger` |
