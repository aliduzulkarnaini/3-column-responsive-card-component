
### Project Summary
This is a **3-column responsive card component** showcasing three car types (Sedans, SUVs, Luxury). Each card includes an icon, a heading, descriptive text, and a "Learn More" button. The layout uses **Flexbox** to arrange cards horizontally on large screens and stack them vertically on smaller screens. Interactive effects include hover animations (lift, shadow, color shifts) and smooth entry animations on page load.



### What i learnt 

- **Layout:** Used `flex-wrap` + `min-width` for responsive behavior without media queries.
- **Animations:** Implemented staggered slide‑in effects with `@keyframes` and `animation-delay` (though I discovered missing keyframes — a good debugging lesson).
- **Interactivity:** Practiced pseudo‑classes (`:hover`, `:focus-visible`, `:focus-within`) to improve both mouse and keyboard accessibility.
- **Positioning:** Learned that `position: absolute` buttons require the parent container to have `position: relative` to anchor correctly.
- **Design consistency:** Matched button colors to card themes and used translucent text for better readability.
- **Code structure:** Organized CSS with clear class naming and separated card‑specific overrides for easier maintenance.

