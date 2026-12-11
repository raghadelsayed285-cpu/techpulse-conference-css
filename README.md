# TechPulse Conference

This is my CSS assignment for **TechPulse Conference** (`index.html`), done using pure CSS (Lessons **#01 – #16**) without Flexbox, Grid, or `position`.

## Files
- `index.html`: The HTML page for the conference.
- `style.css`: The external CSS file linked in `<head>`.
- `README.md`: Project notes, property mapping table, and bonus details.

## CSS Properties Table (Bonus #1)

| Lesson(s) | Property / Concept | Where I Used It |
| :--- | :--- | :--- |
| **#01 – #03** | External CSS & Syntax | Linked external CSS file in `<head>` with no inline styles. |
| **#04** | Class Naming | Used class names like `.form-group`, `.attendee-info`, `.form-actions`, and `.spacer-hidden`. |
| **#05 – #06** | `background` (`color`, `image`, `repeat`, `position`, `size`, `attachment`) | Added background styling to `#hero` (`cover`, `center`) and a fixed background on `#about`. |
| **#07** | `padding` | Used inner spacing on `header`, `section`, speaker cards, form groups, and buttons. |
| **#08** | `margin` | Added spacing around elements and centered sections and footer content with `auto` left/right margins. |
| **#09** | `border` | Added borders to speaker cards, form groups, and footer, plus side borders on `blockquote` and `aside`. |
| **#10** | `outline` | Highlighted the middle speaker card without changing its box size. |
| **#11** | `display` (`inline-block`, etc.) | Made nav links and speaker cards sit side by side using `inline-block`. |
| **#12** | `display: none` vs `visibility: hidden` | Added a note in CSS and used both to show the difference. |
| **#13** | Grouping Selectors | Grouped speaker card selectors together with commas. |
| **#14** | Nesting (Descendant Selectors) | Styled inner elements like `nav ul li a`, `#speakers article h3`, and `footer p`. |
| **#15** | Dimensions (`width`, `height`, `min/max`) | Used `max-width` on containers and `min-width` / `min-height` on speaker cards. |
| **#16** | `overflow` (`overflow-y: auto`) | Made `#schedule dl` scroll vertically when content is taller than the box. |

## Extra Bonus (`fit-content` + `border-bottom`)
- Applied `width: fit-content` with `border-bottom` on `section h2` so the underline matches the width of the heading text.

## Before & After Screenshots
- Before CSS: screenshot of `index.html` without the CSS stylesheet active.
- After CSS: screenshot of `index.html` with all pure CSS styles applied.

## Before & After Screenshots

### Before CSS
![Before 1](<screenshots/Before 1.png>)
![Before 2](<screenshots/Before 2.png>)
![Before 3](<screenshots/Before (3).png>)
![Before 4](<screenshots/Before 4.png>)
![Before 5](<screenshots/Before5.png>)

### After CSS
![After 1](<screenshots/After1.png>)
![After 2](<screenshots/After (2).png>)
![After 3](<screenshots/After (3).png>)
![After 4](<screenshots/After (4).png>)
![After 5](<screenshots/After (5).png>)
![After 6](<screenshots/After (6).png>)
![After 7](<screenshots/After (7).png>)