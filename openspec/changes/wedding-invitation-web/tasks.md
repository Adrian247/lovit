## 1. Estructura base y CDN

- [x] 1.1 Crear `index.html` con `<head>`: meta viewport, Tailwind CDN, Google Fonts (Playfair Display + Inter), FontAwesome CDN
- [x] 1.2 Configurar tema Tailwind inline (colores `#FBFBFA`, `#2C2C2C`, `#708238`) y clases base en `<body>`
- [x] 1.3 Definir bloque de configuración (nombres, fecha boda, URLs) comentado al inicio del archivo o en `<script>`

## 2. Página e invitación (invitation-page)

- [x] 2.1 Implementar estructura semántica: `<header>`, `<main>`, `<section>`, `<footer>`
- [x] 2.2 Construir sección hero: nombres, subtítulo, fecha, ubicación, imagen/overlay Unsplash
- [x] 2.3 Añadir contador regresivo en vanilla JS con fecha configurable
- [x] 2.4 Implementar sección "La historia" con texto de bienvenida placeholder
- [x] 2.5 Implementar sección código de vestimenta y nota de política de niños (placeholder)
- [x] 2.6 Ajustar layout mobile-first y breakpoints `md:` para escritorio

## 3. Detalles del evento (event-details)

- [x] 3.1 Crear tarjetas o timeline para ceremonia y recepción (hora, lugar)
- [x] 3.2 Añadir botones "Ver en Google Maps" con `target="_blank"` y URLs placeholder

## 4. Mesa de regalos (gift-registry)

- [x] 4.1 Crear sección "Mesa de regalos" con tarjetas/botones elegantes
- [x] 4.2 Enlazar placeholders Amazon, Liverpool y bloque CLABE (texto copiable)

## 5. RSVP (rsvp)

- [x] 5.1 Implementar formulario Formspree (`action="https://formspree.io/f/xlgvjjgn"`) con campos: nombre, asistencia (radio), mensaje opcional
- [x] 5.2 Estilar inputs y botón submit acorde al design system
- [x] 5.3 Configurar endpoint Formspree con ID `xlgvjjgn` (definido en requisitos y propuesta)

## 6. Pulido y despliegue

- [x] 6.1 Revisar que no haya overflow horizontal en viewport 375px
- [x] 6.2 Validar enlaces externos y atributos `rel="noopener noreferrer"` en tabs nuevas
- [x] 6.3 Verificar que el sitio funciona abriendo `index.html` localmente y listo para Vercel/Netlify
