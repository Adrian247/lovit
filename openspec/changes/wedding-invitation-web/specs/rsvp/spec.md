## ADDED Requirements

### Requirement: RSVP confirmation form
The page SHALL provide a guest confirmation mechanism via an embedded styled form posting to Formspree at `https://formspree.io/f/xlgvjjgn`.

#### Scenario: Guest confirms attendance via form
- **WHEN** the guest completes the RSVP form with valid required fields and submits
- **THEN** the submission is sent to the Formspree endpoint `https://formspree.io/f/xlgvjjgn`

### Requirement: Required form fields
When using an embedded form, it SHALL collect full name (text) and attendance choice (radio: "Sí, asistiré" / "No podré asistir"), and SHALL provide an optional textarea for dietary restrictions or extra message.

#### Scenario: Submit with attendance yes
- **WHEN** the guest enters their name, selects "Sí, asistiré", and submits
- **THEN** the response is recorded by the form backend

#### Scenario: Submit with attendance no
- **WHEN** the guest enters their name, selects "No podré asistir", and submits
- **THEN** the response is recorded by the form backend

#### Scenario: Optional dietary note
- **WHEN** the guest adds text in the optional message/dietary field and submits
- **THEN** the optional content is included in the submission payload

### Requirement: Form styling
The RSVP UI SHALL be visually integrated with the invitation (Tailwind-styled inputs, labels, and submit button consistent with the design system).

#### Scenario: Form on mobile
- **WHEN** the guest fills the form on a mobile device
- **THEN** inputs are full-width, legible, and the submit control is easy to tap

### Requirement: Formspree endpoint configuration
The form `action` URL SHALL be `https://formspree.io/f/xlgvjjgn` and SHALL use `method="POST"`.

#### Scenario: Production endpoint
- **WHEN** the guest submits the RSVP form
- **THEN** the HTTP POST targets `https://formspree.io/f/xlgvjjgn` with no placeholder ID
