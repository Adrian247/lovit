## ADDED Requirements

### Requirement: Single-page wedding invitation
The system SHALL deliver a single HTML document (`index.html`) that contains all invitation content and requires no build step or server-side rendering.

#### Scenario: Guest opens invitation URL
- **WHEN** a guest navigates to the deployed site URL
- **THEN** the full invitation loads in one page without additional routes or assets beyond CDN resources

### Requirement: Mobile-first responsive layout
The layout SHALL be optimized for mobile viewports first and SHALL adapt gracefully on larger screens using responsive utilities (e.g., Tailwind `md:` breakpoints).

#### Scenario: View on phone
- **WHEN** the page is viewed on a viewport width typical of a smartphone
- **THEN** text remains readable, sections stack vertically without horizontal overflow, and touch targets are comfortably sized

#### Scenario: View on desktop
- **WHEN** the page is viewed on a viewport width at or above the desktop breakpoint
- **THEN** content uses wider layout adjustments without breaking the minimalist aesthetic

### Requirement: Design system consistency
The page SHALL use an elegant minimalist theme: cream/off-white background (`#FBFBFA`), dark charcoal text (`#2C2C2C`), and accent colors (sage green or dusty rose/champagne). Headings SHALL use a serif Google Font (Playfair Display or Cormorant Garamond); body text SHALL use a sans-serif Google Font (Inter or Montserrat).

#### Scenario: Visual identity
- **WHEN** a guest scrolls through the page
- **THEN** typography and color palette remain consistent across all sections

### Requirement: Semantic HTML structure
The document SHALL use semantic HTML5 landmarks: `<header>`, `<main>`, `<section>`, and `<footer>` for major regions.

#### Scenario: Document structure
- **WHEN** the HTML is inspected
- **THEN** each major content block is wrapped in appropriate semantic elements

### Requirement: Hero section
The hero section SHALL display the couple's names, a subtitle (e.g., "¡Nos casamos!" or "Save the Date"), a clear date and location summary, and SHALL use either a background image or a minimalist layout with subtle fade.

#### Scenario: First impression
- **WHEN** the page loads
- **THEN** the guest immediately sees couple names, wedding date, and location snippet above the fold on mobile

### Requirement: Countdown timer
The system SHALL include a simple vanilla JavaScript countdown to the wedding date that updates on page load, and SHALL allow disabling it via a configuration flag in the script.

#### Scenario: Countdown visible
- **WHEN** the countdown is enabled and the wedding date is in the future
- **THEN** the guest sees remaining time until the event in the hero or nearby section

#### Scenario: Countdown disabled
- **WHEN** the countdown is disabled in configuration
- **THEN** the countdown UI is not rendered and the hero layout remains intact

### Requirement: Welcome message section
The page SHALL include a short, elegant welcome message from the couple ("La historia" or equivalent).

#### Scenario: Read welcome text
- **WHEN** the guest scrolls to the story section
- **THEN** a concise emotional welcome message is displayed with readable typography

### Requirement: Dress code and event notes
The page SHALL state the dress code clearly and SHALL include a children policy note section (content configurable, including "not applicable").

#### Scenario: Guest checks dress code
- **WHEN** the guest views the dress code section
- **THEN** formal attire expectations and any children policy are clearly stated

### Requirement: CDN-based styling and icons
Styles SHALL load via Tailwind CSS CDN; icons SHALL load via FontAwesome CDN. No Node.js build pipeline is required.

#### Scenario: Zero local build
- **WHEN** the project is deployed to static hosting
- **THEN** only `index.html` (plus optional static assets) is required without `npm run build`

### Requirement: Image placeholders
Until final photos are provided, the page SHALL use high-quality Unsplash placeholder images with wedding-related motifs so the layout appears complete.

#### Scenario: Placeholder images load
- **WHEN** the page renders before custom photos are added
- **THEN** placeholder images display without broken image icons in hero or decorative areas
