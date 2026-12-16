# scroll-progress

a thin bar fixed to the bottom of the viewport that shows how far the page has been scrolled. it reads the window scroll position, so it works with native scrolling and with smooth-scroll libraries.

## use it

copy the `src/` folder into your project, then:

```jsx
import ScrollProgress from "./ScrollProgress.jsx";

<ScrollProgress />
```

## styling

set these custom properties on `:root` or on the component's parent:

- `--scroll-progress-color`: bar color. default `currentColor`.
- `--scroll-progress-height`: bar thickness. default `6px`.
- `--scroll-progress-z`: stacking order. default `1200`.

## notes

- the bar is `aria-hidden` and does not take pointer events.
- the progress is recalculated on scroll, resize and whenever the body changes size.

## license

mit
