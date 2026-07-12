# Portfolio Site

A simple, responsive one-page portfolio template for showcasing work, an about section, and contact info.

## Features

- Single-page layout: hero, selected work, about/skills, and contact
- Fully responsive — collapses to a mobile hamburger menu under 700px
- Placeholder content and project entries ready to swap for your own
- Accessible: visible keyboard focus states, `prefers-reduced-motion` respected
- No frameworks or build step — plain HTML, CSS, and JS

## Project Structure

```
.
├── index.html      # Page markup and content
├── styles.css      # Design tokens, layout, responsive rules
└── script.js       # Mobile nav toggle
```

## Getting Started

1. Clone or download this repository.
2. Open `index.html` directly in your browser — no installation or build step required.

## Customizing

- **Your info**: replace the name, role, bio, and email in `index.html` (currently placeholder content for "Jordan Reyes").
- **Projects**: each project is a `.project` block inside the `#work` section — duplicate one to add another, and swap the `--thumb-a` / `--thumb-b` gradient colors or replace the `.project-thumb` div with a real image.
- **Skills**: edit the list items inside `.skills`.
- **Links**: update the `mailto:` address and social links in the `#contact` section, and the placeholder `#` links on each project's "View case study" link.
- **Colors and type**: defined as CSS custom properties at the top of `styles.css` under `:root` — change them once and they apply site-wide.

## Design Notes

- **Palette**: warm off-white background, near-black ink text, single cobalt-blue accent for links and hover states.
- **Type**: [Bricolage Grotesque](https://fonts.google.com/specimen/Bricolage+Grotesque) for headings, [Inter](https://fonts.google.com/specimen/Inter) for body text, [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) for metadata (project year/category, skill tags).
- Fonts load from Google Fonts via CDN — an internet connection is needed for them to render (falls back to system fonts otherwise).

## Browser Support

Works in all modern browsers (Chrome, Firefox, Safari, Edge). Uses standard CSS Grid, Flexbox, and CSS custom properties.

## License

Feel free to use and modify this project for personal or educational purposes.
