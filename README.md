# Community Science Museum

![Community Science Museum front page](assets/readme/screenshot.jpg)

A responsive website for the Community Science Museum in Oslo, a fictional hands-on science
museum for children, families, schools and researchers.

Live site: https://soreng95.github.io/semester_project/

## Description

This is my Semester Project 1 from the first year of Front-end Development at Noroff. The
assignment was to plan, design and build a website for the museum, from the Figma design to a
deployed site.

- Five pages: home, exhibitions, visit, events, and contact with a booking form
- Clean, folder-based URLs (`/visit/`, `/events/` and so on)
- One shared stylesheet, `globals.css`, with colours, fonts, spacing and radii defined once as
  custom properties
- Responsive layouts for mobile, tablet and desktop, and a CSS-only mobile menu
- No frameworks and no JavaScript

### Improvements since submission

- Fixed the heading order so no page skips from `h1` to `h3`
- Moved the menu's accessible name from the `<label>` elements to the menu toggle itself
- Removed two empty pages that were left over from early planning
- Darkened the secondary colour so text on it meets the WCAG AA contrast ratio of 4.5:1

The W3C validator went from 13 errors to 0 across the five pages.

## Built With

- HTML
- CSS

## Getting Started

### Installing

1. Clone the repo:

   ```bash
   git clone https://github.com/Soreng95/semester_project.git
   ```

2. There are no dependencies to install.

### Running

Open the project folder with any static server, for example the Live Server extension in
VS Code, and open `index.html`.

## Contributing

This is a personal course project, so I am not looking for contributions. Feedback is welcome
as an issue in this repository.

## Contact

[My GitHub profile](https://github.com/Soreng95)

[My LinkedIn page](https://www.linkedin.com/in/emilsoreng/)

## Acknowledgments

The images were supplied by Noroff as part of the Semester Project 1 brief.
