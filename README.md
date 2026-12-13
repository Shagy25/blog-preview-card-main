# Frontend Mentor - Blog preview card solution

This is a solution to the [Blog preview card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
- [The challenge](#the-challenge)
- [Screenshot](#screenshot)
- [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)

## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Screenshot

![Screenshot of the blog preview card](./Screen.png)

### Links

- Solution URL: [Add solution URL here](https://github.com/Shagy25/blog-preview-card-main)
- Live Site URL: [Add live site URL here](https://shagy25.github.io/blog-preview-card-main/)

## My process

- Preparation. Reviewed `style-guide.md` (colors, Figtree font, font weights 500 and 800, layout widths of 375px and 1440px) and the images in the `design/` folder. Linked the font and the favicon.
- HTML structure. `main` element containing a card: an image, a "Learning" tag, a `time` element with the date, an `h1` heading with a link, a paragraph, and a card footer (containing an avatar and a name). Below this, a separate `footer` for attribution.
- Basic CSS.
  - Defined color variables in `:root`.
  - Reset margins and applied `box-sizing: border-box` to all elements.
  - `body`: set to a flex column, `min-height: 100vh`, yellow background, and applied the font.
  - `.container`: set to `flex: 1` to center the card.
- Card. Set `max-width: 384px` and `width: 100%`, added padding, border-radius, and a shadow.
- Internal elements. Image set to `display: block`, tag set to `inline-block`, plus the date, heading, and paragraph. Card footer uses flexbox with `gap` and `align-items: center`, including the avatar.
- Initial hover effect implemented for the heading.

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Fluid layout (max-width + width: 100%)

### What I learned

- `margin` does not work on inline elements (like `time`);
- a hover effect on an `h1` does not change the color of a link nested inside it;
- the `transition` property should be defined in the element's base (non-hover) state;
- when using Google Fonts, you must request the same font weights that you use in your CSS.

### Useful resources

- [MDN Web Docs](https://developer.mozilla.org/ru/) always check for properties for some classes.
- [PX to REM converter](https://nekocalc.com/px-to-rem-converter) - just a PX to REM converter

### AI Collaboration

- Mainly using Claude for checking my code. Asking for hints
