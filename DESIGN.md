# kodalibre design

The shared look of kodalibre projects. [index.html](index.html) is the reference. Projects don't have to copy it exactly, they should feel like the same family: navy text, blue accents, square corners, thin lines and a sky.

## Variables

Copy this block, then use the variables instead of raw colours. Dark mode follows the system setting.

```css
:root {
  color-scheme: light dark;
  --bg: #fbfaff;           /* page */
  --surface: #ffffff;      /* cards, fields, panels */
  --text: #131c36;
  --muted: #55607c;        /* secondary text */
  --line: #dfe3f0;         /* card borders, dividers */
  --accent: #2850b8;       /* links, hover, focus */
  --solid: #131c36;        /* main button */
  --on-solid: #ffffff;

  /* For apps, not used on the landing page */
  --control-line: #7c87a6; /* borders of fields and buttons in long forms */
  --danger: #a8283a;       /* destructive buttons, errors */
  --sky: #1a41a0;          /* banner background, with white text */
  --sky-bands: #2355bf 0 25%, #3a70d6 0 50%, #6a9cec 0 75%, #a5c4f7 0;
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg: #0a0e1d;
    --surface: #131930;
    --text: #e7ebfa;
    --muted: #a2acc9;
    --line: #262f4d;
    --accent: #9dbcff;
    --solid: #e7ebfa;
    --on-solid: #0a0e1d;

    --control-line: #6b779c;
    --danger: #ff9ba6;
    --sky: #101c4a;
    --sky-bands: #182a66 0 25%, #263c86 0 50%, #4250a0 0 75%, #7361ad 0;
  }
}
```

## Type

System fonts only, nothing to download.

- Text: `1rem/1.6 system-ui, -apple-system, "Segoe UI", Roboto, sans-serif`
- Code: `0.9em ui-monospace, "Cascadia Mono", Consolas, monospace`

| Use | Size | Weight |
| --- | --- | --- |
| Page title | `clamp(2rem, 5.5vw, 3.1rem)`, line height 1.12, letter spacing -0.03em | 500 |
| Section title | 1.35rem | 500 |
| Site or app name | 1.15rem | 600 |
| Card title | 1.1rem | 600 |
| Small text | 0.875rem | 400 |

## Space and shape

- Corners are square: no `border-radius`.
- Borders are 1px. There are no soft shadows.
- Content is at most 68rem wide, or 52rem for reading, with 1.5rem at the sides.
- Use 1rem between cards, 1.4rem inside them and 3rem above the main content.

## Components

- **Header:** a plain bar with the name on the left and a `--line` border below.
- **Main button:** `--solid` background, `--on-solid` text, weight 500, padding `0.55rem 1.1rem`. Use one per screen.
- **Other buttons:** same shape, `--text` on a transparent or `--surface` background, with a border.
- **Button hover:** the border turns `--accent`.
- **Cards:** `--surface` background and `--line` border. On hover, the border turns `--accent` and a hard shadow appears: `6px 6px 0 var(--line)`. The whole card is clickable.
- **Links:** `--accent` and underlined in text. Card titles and the site name keep the text colour, without underline.
- **Focus:** `outline: 3px solid var(--accent); outline-offset: 3px`, white on the sky. Never remove it without a replacement.

## Sky

The animated pixel landscape belongs to the landing page. Apps can use a flat banner that ends in bands of lighter sky:

```css
.banner {
  padding-bottom: calc(2rem + 32px);
  background: linear-gradient(var(--sky-bands)) bottom / 100% 32px no-repeat var(--sky);
  color: #ffffff;
}
```

## In every project

Link back to the landing page from the header or footer, and hide the link when printing:

```html
<a href="https://kodalibre.github.io">A kodalibre project</a>
```
