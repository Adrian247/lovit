## Why

Los invitados a una boda necesitan una invitación digital clara, elegante y fácil de abrir desde el móvil, con toda la información del evento y un canal simple para confirmar asistencia. Un sitio de una sola página, estático y sin build, permite desplegar rápido en Vercel/Netlify y mantener el proyecto simple para la pareja.

## What Changes

- Crear `index.html` autocontenido: landing de boda minimalista, responsive y mobile-first.
- Integrar Tailwind CSS, Google Fonts y FontAwesome vía CDN (sin Node.js ni pasos de build).
- Implementar secciones: hero (nombres, fecha, ubicación, contador opcional), mensaje de bienvenida, agenda (ceremonia y recepción con enlaces a Google Maps), código de vestimenta, mesa de regalos y formulario RSVP.
- Configurar RSVP con Formspree en producción: endpoint `https://formspree.io/f/xlgvjjgn` (ID `xlgvjjgn`).
- Usar placeholders de Unsplash para imágenes hasta que la pareja sustituya las definitivas.
- Dejar el sitio listo para hosting estático (Vercel/Netlify) sin configuración adicional.

## Capabilities

### New Capabilities

- `invitation-page`: Estructura de página única, sistema de diseño (tipografía, paleta, semántica HTML), secciones hero y bienvenida, código de vestimenta y requisitos técnicos (mobile-first, placeholders).
- `event-details`: Tarjetas o timeline de ceremonia y recepción con hora, lugar y botón "Ver en Google Maps".
- `gift-registry`: Sección de mesa de regalos con enlaces a tiendas y/o CLABE.
- `rsvp`: Formulario de confirmación de asistencia (nombre, asistencia sí/no, mensaje opcional) vía Formspree (`https://formspree.io/f/xlgvjjgn`).

### Modified Capabilities

- _(ninguna — proyecto greenfield)_

## Impact

- **Código nuevo:** `index.html` en la raíz del repositorio.
- **Dependencias externas (CDN):** Tailwind CSS, Google Fonts, FontAwesome.
- **Servicio externo (RSVP):** Formspree (`xlgvjjgn`) — formulario activo, sin placeholder.
- **Sin backend:** hosting estático únicamente.
- **Fuente de requisitos:** `docs/requeriments/0001-concept.md`.
