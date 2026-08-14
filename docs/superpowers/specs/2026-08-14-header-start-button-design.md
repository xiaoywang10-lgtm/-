# Header Start Button Design

## Goal

Add a persistent `开始游戏` button to the header of the existing snake game while preserving every current control and game behavior.

## Design

- Place the new primary button at the right side of the title area.
- Reuse the existing `start()` function so the header button has the same behavior as the overlay and bottom start buttons.
- Keep the current overlay start button, bottom controls, pause/restart buttons, keyboard controls, and touch controls unchanged.
- On screens narrower than 520px, allow the button to flow with the existing vertical header layout without overflow.

## Verification

- Confirm the page parses without JavaScript syntax errors.
- Confirm the header button exists, has the primary style, and starts the game when clicked.
- Start a local web server and inspect the page at desktop and mobile viewport widths.
