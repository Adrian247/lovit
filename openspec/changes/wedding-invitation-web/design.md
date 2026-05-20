## Context

Proyecto greenfield basado en `docs/requeriments/0001-concept.md`. No existe código previo. Los invitados accederán principalmente desde móvil; la pareja necesita desplegar sin infraestructura compleja.

**Restricciones:** un solo archivo `index.html`, sin Node.js ni build, dependencias solo vía CDN, hosting estático (Vercel/Netlify).

## Goals / Non-Goals

**Goals:**
- Entregar `index.html` production-ready con todas las secciones del concepto.
- Mobile-first, accesible y visualmente pulido con placeholders listos.
- Facilitar personalización (nombres, fechas, URLs de mapas) mediante constantes o bloques comentados al inicio del HTML/JS. Formspree ya configurado con ID `xlgvjjgn`.

**Non-Goals:**
- Backend propio, base de datos o panel de administración.
- Multi-idioma automático o PWA.
- Galería de fotos con upload de invitados.
- Integración de pagos en línea (solo enlaces/CLABE informativos).

## Decisions

### 1. Monolito en `index.html`
**Decisión:** Todo el markup, estilos (Tailwind utility classes) y JS (contador) en un archivo.

**Alternativas:** Vite + HTML parcial; descartado por requisito explícito de cero build.

**Rationale:** Despliegue trivial, edición simple para la pareja.

### 2. Tailwind vía CDN (Play CDN)
**Decisión:** `<script src="https://cdn.tailwindcss.com">` con configuración inline opcional (`theme.extend` para colores de marca).

**Alternativas:** CSS custom completo; descartado para velocidad de desarrollo y consistencia responsive.

### 3. Tipografía y paleta
**Decisión:** Playfair Display (títulos) + Inter (cuerpo); fondo `#FBFBFA`, texto `#2C2C2C`, acento verde salvia `#708238`.

**Alternativas:** Cormorant + Montserrat, o acento rosa empolvado; dejar comentario en HTML para cambiar acento sin reescribir secciones.

### 4. Contador regresivo
**Decisión:** Vanilla JS al final del documento; fecha de boda en variable `const WEDDING_DATE = 'YYYY-MM-DDTHH:mm:ss'`.

**Alternativas:** Librería externa; innecesaria para un solo timer.

### 5. RSVP con Formspree
**Decisión:** `<form action="https://formspree.io/f/xlgvjjgn" method="POST">` con campos nombrados (`name`, `attendance`, `message`).

**Estado:** ID de formulario definido en `docs/requeriments/0001-concept.md` e integrado en la propuesta.

**Alternativas descartadas:** Placeholder `YOUR_ID`; enlace WhatsApp como canal principal (Formspree es el canal acordado).

### 6. Imágenes
**Decisión:** Hero con `background-image` Unsplash + `overlay` semitransparente; imágenes decorativas opcionales en historia.

**Mitigación:** URLs de Unsplash documentadas para reemplazo por fotos propias (misma estructura CSS).

### 7. Estructura de secciones (orden de scroll)
1. Hero (+ contador)
2. La historia
3. Agenda (ceremonia / recepción)
4. Código de vestimenta
5. Mesa de regalos
6. RSVP
7. Footer (fecha, hashtag opcional, créditos mínimos)

**Navegación:** anclas opcionales en header sticky solo en `md+` para no saturar móvil.

### 8. Despliegue
**Decisión:** Raíz del repo = `index.html`; compatible con Vercel/Netlify por defecto.

## Risks / Trade-offs

| Riesgo | Mitigación |
|--------|------------|
| Tailwind CDN en producción (tamaño, sin purge) | Aceptable para una página; tráfico bajo de invitación |
| Formspree mal configurado o límite de envíos | Validar envío de prueba antes de compartir invitación; revisar panel Formspree |
| URLs de Google Maps incorrectas | Placeholders claros; validar antes de enviar invitaciones |
| Contenido en español hardcodeado | Alineado con audiencia; extensión futura fuera de scope |
| Imágenes Unsplash rotas o lentas | Usar URLs estables; pareja reemplaza con fotos propias |

## Migration Plan

1. Generar `index.html` completo.
2. Pareja sustituye: nombres, fecha, lugares, enlaces Maps, registry. RSVP ya apunta a `xlgvjjgn`.
3. `git push` → Vercel/Netlify auto-deploy.
4. Probar en iOS/Android Safari/Chrome antes de compartir link.

**Rollback:** Revertir commit o redeploy versión anterior en hosting.

## Open Questions

- ¿Acento final: verde salvia o rosa empolvado? (por defecto: verde salvia)
- ¿Política de niños aplicable? (placeholder genérico hasta confirmación de la pareja)
- ~~¿Formspree vs WhatsApp como canal principal de RSVP?~~ **Resuelto:** Formspree `xlgvjjgn`.
