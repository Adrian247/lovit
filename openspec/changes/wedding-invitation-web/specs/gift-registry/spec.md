## ADDED Requirements

### Requirement: Gift registry section
The page SHALL include a dedicated "Mesa de regalos" section with elegant buttons or cards linking to gift options.

#### Scenario: Guest finds registry
- **WHEN** the guest scrolls to the gift registry section
- **THEN** they see clearly labeled options to give a gift

### Requirement: Multiple registry channels
The section SHALL support at least one of: Amazon wishlist/link, Liverpool (or similar store) link, and/or bank transfer via CLABE for cash gifts. Links SHALL open in a new tab where external.

#### Scenario: Open store registry
- **WHEN** the guest selects an Amazon or Liverpool (or configured store) button
- **THEN** the external registry page opens in a new tab

#### Scenario: Bank transfer information
- **WHEN** the couple configures a CLABE or bank details
- **THEN** the guest can read or copy transfer information from the page

### Requirement: Visual consistency with invitation
Registry cards or buttons SHALL match the minimalist invitation design (typography, colors, spacing).

#### Scenario: Registry matches theme
- **WHEN** the guest views the registry section
- **THEN** buttons/cards use the same color palette and font families as the rest of the page
