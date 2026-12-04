# Debugging and validation practical

1. Open the webpage in Chrome/Firefox and open Developer Tools (F12).
2. **Console:** fix red JavaScript errors; check missing files and syntax warnings.
3. **Elements/Inspector:** inspect the element whose layout is wrong; check computed styles and box model.
4. **Network:** reload and look for failed requests (404), incorrect file paths and slow resources.
5. Check HTML basics: one `<!DOCTYPE html>`, correct nesting, quoted attributes, unique IDs, closed tags and meaningful `alt` text.
6. Check CSS basics: valid selectors, braces, colons and semicolons; confirm the stylesheet path is correct.
7. Validate HTML with https://validator.w3.org/ and CSS with https://jigsaw.w3.org/css-validator/.
8. Retest links, forms, keyboard navigation and small-screen layout.

## Common corrections
- Wrong: `<link rel="stylesheet" href="styles.css">` when the file is named `style.css`.
- Correct the `href` so it exactly matches the filename and folder.
- Wrong: `<a>Courses</a>`; correct: `<a href="courses.html">Courses</a>`.
- Wrong: `<img src="photo.jpg">`; better: `<img src="photo.jpg" alt="Students at an event">`.
- Avoid duplicate `id` values; use classes when styling multiple elements.
