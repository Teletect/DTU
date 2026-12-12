# Changelog

Teletect Darkroom Timer firmware. Newest first. The browser installer shows each version's entry next to it, so write them for the people installing.

## 0.7.5 - 2026-12-11

- Test strips: new `REVEAL` method for uncovering one strip before each exposure. The add-on times now come first and the long exposure last, so the middle strip lands on the target. The old cumulative method is now called `COVER`.
- Test strips: the main screen counts down the strip Start will run next, and moves on to the next strip as soon as one finishes. The target (the exposure you expect to be right) is edited on its own `Target:` row, and `Strip:` shows the total the current strip ends up with.
- Test strips: pausing shows the time left instead of the target.
- F-stop increments down to 1/16 of a stop: 1/16, 1/12 and 1/8 are new. Offsets reach up to 8 stops either way.
- The selected field on the main screen is now shown inverted instead of blinking. While it is being edited it flashes.
- All blinking is slower (half a second on, half off), so it reads clearly on the LCD.

## 0.7.4 - 2026-12-10

- The darkroom timer is now its own firmware, separate from the film processor.

## 0.7.2 - 2026-12-06

- First version on the browser installer.
