# Marketing Digital para Emprendedores — landing page

Mini-sitio de una sola página para un taller presencial ficticio en Montería, Colombia.
Proyecto de portafolio: el evento, los invitados y las cifras son de ejemplo.

## Qué incluye

- Hero estilo afiche caribeño con cuenta regresiva en vivo
- Agenda en línea de tiempo vertical (sesiones y descansos diferenciados)
- Tarjetas de invitados con fotos en duotono
- Formulario de inscripción con validación en JavaScript y mensaje de éxito sin recargar
- Inscripción alternativa por WhatsApp con mensaje prellenado
- Mapa de Google embebido y botón "Agregar a Google Calendar"
- Preguntas frecuentes en acordeón nativo (`<details>`)
- Botones para compartir en WhatsApp y Facebook, botón flotante de WhatsApp y botón para volver arriba

## Tecnología

Un solo `index.html` con HTML, CSS y JavaScript puro, sin frameworks. Solo usa Google Fonts
(Big Shoulders Display e Instrument Sans).

- Diseño mobile first, 100 % responsive
- Paleta de tres colores (regla 60-30-10) definida en variables CSS
- Animaciones de aparición con `animation-timeline: view()` y respaldo con IntersectionObserver
- Respeta `prefers-reduced-motion`
- HTML semántico, metadatos SEO y Open Graph, datos estructurados `Event` de schema.org
- Lighthouse: 100 en Accesibilidad, Buenas prácticas y SEO

## Personalizar

- **Colores:** variables `--indigo`, `--purple` y `--amber` al inicio del `<style>`.
- **Datos del evento y WhatsApp:** objeto `EVENT` y constante `WA_NUMBER` al inicio del `<script>`.
  Con `WA_NUMBER` vacío, el botón abre WhatsApp y el visitante elige el contacto.
- **Formulario:** el envío es simulado; conéctalo a tu backend, Google Sheets o un servicio de formularios.

---

Sitio desarrollado por Maruel Pacheco.
