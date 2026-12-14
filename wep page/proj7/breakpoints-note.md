# Breakpoint note

The CSS is mobile-first: the base styles target 360px phones, and `min-width` queries add layout as space appears.

- **Base (360px+)**: one card column, stacked news and events (events first with `grid-template-areas`), hamburger menu, single footer column. Text stays readable at 360px without horizontal scrolling.
- **600px**: at about 600px two cards fit side by side with comfortable width (each over 250px), so the gallery moves to 2 columns and the "SCU" part of the logo appears.
- **900px**: at about 900px the full nav bar fits in one row without crowding, three cards fit per row, news and events sit side by side, and the footer uses three columns. This also covers 768px tablets (2 columns) and 1280px/1440px desktops, where `min(100% - 2rem, 72rem)` stops the content from stretching too wide.

I chose breakpoints where the content starts to look cramped or wasteful, not at specific device widths.

Fluid headings use `clamp()`. Hero image: `<picture>` serves a narrow image below 768px and a wide one above. All transitions and the hero animation are turned off under `prefers-reduced-motion`.
