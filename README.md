# Solar Calendar

A self-contained, offline-ready calendar concept featuring 12 fixed 30-day months, a 10-day orbital week, and intercalary days at the end of each year. It also includes a Gregorian date converter and locally saved custom events.

## Run it

Open [`index.html`](index.html) in a browser. No build step, dependencies, or network connection are required.

To publish with GitHub Pages, open the repository's **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/(root)`, and save. The site will be available at `https://shiveloper.github.io/Solar-Calendar-/`.

## Calendar rules

- Each month has exactly 30 days (three 10-day weeks).
- Common years have five intercalary days; leap years have six.
- Intercalary days are outside the week, so the chosen home-planet weekday starts every year.
- Negative years represent BCE; year zero is not used. Leap-year calculations map BCE years to astronomical year numbering.
- The converter maps Gregorian day-of-year to this conceptual calendar; it is not an astronomical or official civil calendar conversion.
- Custom events are stored only in the current browser's local storage.

## Use

Choose a year and home planet to explore the calendar. Convert a Gregorian date, select dates to view their weekday and events, or pin your own event. Built-in events are examples; custom events can be removed from the event list.
