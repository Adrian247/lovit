## ADDED Requirements

### Requirement: Ceremony and reception schedule
The page SHALL present ceremony and reception details in a clear layout (cards or timeline), each showing time and venue name.

#### Scenario: Guest reviews schedule
- **WHEN** the guest scrolls to the event details section
- **THEN** they see separate entries for ceremony and reception with time and location name for each

### Requirement: Google Maps links
Each event entry (ceremony and reception) SHALL include a "Ver en Google Maps" link that opens the map URL in a new tab (`target="_blank"`).

#### Scenario: Open ceremony location
- **WHEN** the guest taps "Ver en Google Maps" for the ceremony
- **THEN** Google Maps opens in a new browser tab with the configured venue link

#### Scenario: Open reception location
- **WHEN** the guest taps "Ver en Google Maps" for the reception
- **THEN** Google Maps opens in a new browser tab with the configured venue link

### Requirement: Configurable venue data
Event times, venue names, and map URLs SHALL be easy to update in `index.html` without changing layout structure.

#### Scenario: Couple updates venue
- **WHEN** the couple edits placeholder text and map URLs in the HTML
- **THEN** the schedule section reflects the new data without code changes beyond content edits
