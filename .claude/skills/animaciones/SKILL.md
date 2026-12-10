---
name: animaciones
description: Nivel de animación estándar de las páginas de Santiago (el del portfolio). Usar SIEMPRE que se cree o rediseñe una página, landing o sección, aunque no se pidan animaciones explícitamente.
---

# Animaciones: el nivel del portfolio

Toda página nueva o rediseño lleva este nivel de animación por defecto, sin que haga falta
pedirlo. Referencia viva: el portfolio (`santiagomoralesmarek01-creator/portfolio`): `gota.js`,
`intro3d.js`, `animaciones.js`, `scroll.js`, `main.js` (riel). Copiar de ahí, no reinventar.

## En A Mano (recetario)

La identidad y el plan por fases están en `docs/marca-a-mano.md`: las animaciones son una fase
propia (no mezclar con nombre, colores, textos o íconos) y usan los colores de `css/estilos.css`
(`--aji`, `--hierba`, `--maiz`…). No tocar `data/` ni las fotos de las recetas.

## Qué lleva una página

1. **Entrada de carga con identidad.** Una animación corta (1,5–3 s) que termina convirtiéndose
   en un elemento real de la página (en el portfolio, la esfera cae y queda como el punto de
   "Marek."). En escritorio puede ser 3D (three.js recortado, `vendor/three.min.js`); en el
   celular, versión CSS liviana. Solo en la primera visita de la sesión.
2. **Un hilo conductor que recorre toda la página con el scroll.** Un elemento con vida propia
   que acompaña la lectura (la gota: sale del nombre, fluye por adentro de las letras como
   líquido, pasa a ser la bola del riel lateral y le tira gotitas a cada título para llenarlo de
   color). Adaptarlo a la marca de cada página, no copiar la gota tal cual.
3. **Scroll suave** con Lenis (sólo con mouse: `hover` y `pointer: fine`).
4. **Entradas al hacer scroll** con GSAP + ScrollTrigger: textos que se revelan, tarjetas en
   tanda (`batch`), un parallax suave en alguna imagen.
5. **Microinteracciones:** hover en proyectos con clip o movimiento, riel/índice lateral
   arrastrable que marca la sección actual.

El tono lo pone la marca de cada sitio: en uno sobrio, el mismo nivel técnico pero con
movimientos más cortos y menos color. Nunca tapar ni hacer esperar el contenido.

## Reglas que no se negocian (aprendidas en el portfolio)

- **Fluidez:** animar sólo `transform` y `opacity`, y sobre capas chicas (SVG o divs del tamaño
  del elemento). Nada de escalar/opacar imágenes o figuras grandes (cuesta segundos de raster).
- **Sin lecturas de layout por cuadro:** medir (`getBoundingClientRect`, `getComputedStyle`) al
  cargar y al cambiar el tamaño (`resize`, `ResizeObserver`, fuentes), guardar en coordenadas del
  documento y en cada cuadro sólo calcular con `scrollY`. Primero leer, después escribir.
- `requestAnimationFrame` sólo mientras algo se mueve; parar cuando llega.
- Filtros SVG (desenfoque, "gooey") sólo en capas chicas y recortadas a la zona activa.
- **Seguir al scroll sin quedarse atrás:** si se baja rápido, el elemento acelera según cuánto le
  falta y saltea tramos que quedaron fuera de pantalla. Nunca un "retroceso" (que suba y después
  baje): los caminos que unen tramos quedan fijos en la pantalla o se sincronizan con el scroll.
- **Celular:** probar a 390 px. Sin three.js. Nada pegado al borde (mínimo ~14 px). Tamaños
  proporcionales al texto (una gota grande deforma letras chicas).
- **Colores:** sólo variables CSS del sitio, en modo claro y oscuro; lo 3D tiene que dar el mismo
  tono que el plano (en three, sumar `emissive` y medir el píxel).
- **Accesibilidad:** con `prefers-reduced-motion` no se carga nada de esto y todo queda visible y
  usable. El contenido nunca depende de que corra el JS.
- Sitios sin build: librerías vendorizadas (`vendor/animacion.min.js` = GSAP 3.13 +
  ScrollTrigger + Lenis; `vendor/three.min.js`), módulos ES, sin CDNs en producción.

## Cómo verificar antes de publicar

Con Playwright (Chromium ya instalado) y `python3 -m http.server`:

- Cuadros de la animación a 1440, ~1300 y 390 px (celular emulado), claro y oscuro.
- Tiempos de cuadro con CPU frenada x4 (`Emulation.setCPUThrottlingRate`): p95 ≈ 16,7 ms.
- Bajada rápida: el hilo conductor tiene que llegar a su lugar en < 0,5 s.
- Ruedita: registrar la posición por cuadro y comprobar que no hay subidas inesperadas.
- `prefers-reduced-motion: reduce`: sin animaciones y sin errores.
- Sin errores en consola.
