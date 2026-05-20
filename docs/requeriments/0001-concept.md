# Especificación: Invitación web de boda minimalista

## 1. Resumen del proyecto
Crear un sitio web de invitación de boda de una sola página y responsive. El diseño debe ser elegante, minimalista y optimizado para dispositivos móviles (ya que la mayoría de los invitados lo abrirán desde el teléfono).

## 2. Stack tecnológico y arquitectura
- **Framework:** HTML5 vanilla (un solo archivo `index.html`).
- **Estilos:** Tailwind CSS vía CDN (sin Node.js, sin pasos de build).
- **Iconos:** FontAwesome vía CDN.
- **Destino de despliegue:** Vercel / Netlify (listo para hosting estático).

---

## 3. Sistema de diseño y tema
- **Estilo:** Elegante, limpio, romántico, minimalista.
- **Tipografía (Google Fonts vía CDN):**
  - Títulos: 'Playfair Display' o 'Cormorant Garamond' (serif, elegante).
  - Cuerpo: 'Inter' o 'Montserrat' (sans-serif, muy legible).
- **Paleta de colores:**
  - Fondo: blanco roto suave / crema (`#FBFBFA`).
  - Primario / acentos: verde salvia (`#708238` o oliva oscuro) O rosa empolvado / champagne, combinado con carbón oscuro (`#2C2C2C`) para el texto.

---

## 4. Estructura y secciones (una sola página)

### Sección hero
- Imagen de fondo de alta calidad o diseño minimalista limpio con un desvanecido sutil.
- Título principal: nombres de la pareja (p. ej., "Nombre & Nombre").
- Subtítulo: "¡Nos casamos!" o "Save the Date".
- Fecha y ubicación resumidas de forma clara.
- Contador regresivo con scroll suave (opcional pero recomendable, JavaScript simple).

### La historia / mensaje de bienvenida
- Un texto de bienvenida breve, emotivo y elegante de la pareja.

### Agenda / detalles del evento
- Dos tarjetas limpias o una línea de tiempo que muestre:
  - **Ceremonia:** hora, nombre del lugar y botón "Ver en Google Maps" (enlace con `target="_blank"`).
  - **Recepción:** hora, nombre del lugar y botón "Ver en Google Maps".

### Código de vestimenta y detalles
- Indicación clara del código de vestimenta (p. ej., "Formal / traje de noche").
- Notas sobre política de niños (p. ej., "Solo adultos" o "Evento familiar"), si aplica.

### Mesa de regalos
- Sección con enlaces directos a Amazon, Liverpool o cuenta bancaria (CLABE) para regalos en efectivo.
- Botones o tarjetas elegantes y limpios.

### Formulario RSVP / confirmación
- Formulario embebido limpio o formulario bien estilizado conectado a un endpoint de Formspree (`https://formspree.io/f/xlgvjjgn`) o un botón que redirija a WhatsApp / Google Form.
- Campos requeridos:
  - Nombre completo (input de texto).
  - Asistencia (radio: "Sí, asistiré" / "No podré asistir").
  - Restricciones alimentarias o mensaje adicional (textarea, opcional).

---

## 5. Requisitos técnicos para Cursor

1. **Autocontenido:** Todo debe vivir dentro de `index.html` (estilos vía CDN de Tailwind, JavaScript vanilla simple al final para contador/interactividad si hace falta).
2. **Mobile-first:** Asegurar padding, tamaños de texto y layouts flex/grid bien ajustados para viewports móviles (utilidades `md:` para ajustes en escritorio).
3. **Placeholders de imágenes:** Usar placeholders elegantes de Unsplash (p. ej., `https://images.unsplash.com/photo-...` con motivos de boda) para que el layout se vea terminado de inmediato.
4. **Código limpio:** Usar etiquetas semánticas HTML5 (`<header>`, `<main>`, `<section>`, `<footer>`).

---

## 6. Prompt para generación

> "Con base en la especificación anterior, genera el archivo `index.html` completo. Incluye en el `<head>` los enlaces CDN de Tailwind, Google Fonts y FontAwesome. Entrega una landing pulida, lista para producción y bella, que no requiera ninguna configuración para desplegar."
