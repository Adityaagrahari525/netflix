# Netflix India Landing Page Clone

A responsive static clone of the **Netflix India** landing page built using **pure HTML5 and CSS3** — with no JavaScript, frameworks, or backend.

## Features

- **Hero & Navigation Bar:** Full-bleed background collage with a dark gradient vignette, Netflix SVG logo, language selector (`English` / `हिन्दी`), Sign In button, and email signup form.
- **Curved Arch Divider:** Pure-CSS curved red-to-magenta gradient divider with a subtle blue glow transitioning into the dark body.
- **Trending Now:** Horizontal poster showcase with hover zoom and large outlined rank numbers (`1`–`5`).
- **More Reasons to Join:** Responsive 4-card grid featuring dark gradient cards and custom inline SVG icons.
- **Interactive FAQ (CSS-only):** Expandable and collapsible Frequently Asked Questions built with native HTML `<details>` and `<summary>` elements and rotating `+` icons.
- **Bottom CTA & Footer:** Centered email signup bar, helpline number, 4-column responsive link grid, and language selector.
- **Responsive Design:** Adapts cleanly across desktop, tablet (`<= 1024px`), and mobile (`<= 600px`) viewports.

## Project Structure

```text
netflix clone/
├── index.html          # Main landing page HTML
├── style.css           # Main stylesheet
├── README.md           # Project documentation
└── assets/
    ├── index.html      # Mirror copy inside assets/
    ├── style.css       # Mirror stylesheet inside assets/
    └── img/            # Logos, hero background, and show posters
```

## Getting Started

1. Clone this repository:
   ```bash
   git clone https://github.com/Adityaagrahari525/netflix.git
   ```
2. Open `index.html` directly in any web browser (or run with VS Code **Live Server**).

## Tech Stack

- **HTML5**
- **CSS3** (Flexbox, CSS Grid, custom properties, responsive media queries, native `<details>`/`<summary>`)
