# Copilot Instructions for AI Coding Agents

## Project Overview
This project is a single-page HTML infographic titled **"The World of Words: A Global Language Learning Infographic"**. It visualizes global language statistics and trends for 2025 using interactive charts and modern UI components.

## Key Files & Structure
- `infograg.html`: The main and only source file. Contains all markup, styles, and scripts.
- No build system, backend, or external configuration files are present.

## Technologies Used
- [Tailwind CSS](https://cdn.tailwindcss.com) for utility-first styling (loaded via CDN)
- [Chart.js](https://cdn.jsdelivr.net/npm/chart.js) for interactive data visualizations (loaded via CDN)
- [Google Fonts: Inter](https://fonts.googleapis.com/css2?family=Inter:wght@400;700;900&display=swap)

## Patterns & Conventions
- **All logic is inlined in the HTML file**: JavaScript for charts and UI is embedded in `<script>` tags at the bottom of the file.
- **Styling**: Uses both Tailwind utility classes and custom CSS in `<style>` tags. Prefer extending via Tailwind classes for new UI elements.
- **Charts**: Chart.js is used for all data visualizations. Chart configuration objects (type, data, options) are defined in-place. Use the existing `PALETTE` and chart options for color and style consistency.
- **Responsiveness**: Layout adapts via Tailwind grid and custom media queries. Maintain mobile-first design.
- **Fonts**: All text uses the 'Inter' font family for consistency.
- **No external data loading**: All data is hardcoded in JavaScript objects. If updating data, modify the relevant chart config directly.

## Developer Workflow
- **Edit and preview `infograg.html` directly** in a browser. No build or test commands are required.
- **Debugging**: Use browser DevTools for inspecting layout, styles, and JavaScript errors.
- **Adding new charts**: Use the existing Chart.js initialization pattern. Place new `<canvas>` elements in the markup and instantiate charts in the main `<script>` block.
- **Extending UI**: Use Tailwind classes and follow the grid/card layout patterns already present.

## Integration Points
- No backend, API, or external data sources.
- All dependencies are loaded via CDN; ensure network access for full functionality.

## Example Patterns
- Chart.js initialization:
  ```js
  new Chart(document.getElementById('chartId'), {
    type: 'bar',
    data: { ... },
    options: { ... }
  });
  ```
- Responsive grid layout:
  ```html
  <div class="grid grid-cols-1 md:grid-cols-2 gap-8"> ... </div>
  ```

## Recommendations for AI Agents
- Focus on editing `infograg.html` for all changes.
- Maintain consistency in color palette, font, and layout.
- When adding new features, follow the existing markup and script structure.
- Document any new patterns or conventions in this file for future agents.

---
If any aspect of the project is unclear or missing, please request clarification or additional documentation from the user.
