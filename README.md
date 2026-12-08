# Olympic Countdown Display

A full-screen countdown display for the **Los Angeles 2028 Olympic Games**, designed to run on a TV or display screen in a club, federation office or training centre.

**Live demo:** https://aminebenjebli.github.io/olympic-countdown-display/

![Preview of the countdown display](docs/preview.png)

## Context

Sports organizations preparing athletes for the Olympics want a constant, visible reminder of the goal. This project turns any screen into a countdown board: a large clock showing the current time, a red LED-style counter showing the days left until the Opening Ceremony, and motivational messages in French.

## Who it's for

- Sports clubs, federations and national Olympic committees
- Training centres and gyms with athletes preparing for LA 2028
- Any venue that wants an Olympic countdown on a lobby or wall screen

## Features

- **Days remaining** on a 7-segment LED-style counter, also repeated in the bottom message
- **Live analogue clock** with hour, minute and second hands
- **Accurate daily countdown**: decreases by exactly 1 at midnight (Tunis time) and stops at 0 on the target date
- **Fits any screen**: designed at 1920×1080 and scales automatically to any 16:9 display
- **Kiosk-ready**: hidden mouse cursor and a safety auto-reload every 6 hours
- **No internet dependencies**: runs from a single file, online or offline

## Tech stack

| Layer      | Technology                                   |
|------------|----------------------------------------------|
| Markup     | HTML5                                        |
| Styling    | CSS3                                         |
| Graphics   | Inline SVG (clock, LED digits, illustrations) |
| Logic      | Vanilla JavaScript (`Intl.DateTimeFormat`)   |
| Hosting    | GitHub Pages                                 |

No frameworks, no build step and no external libraries: the whole project is a single `index.html`.

## Configuration

Edit the `CONFIG` block near the bottom of `index.html`:

```js
const CONFIG = {
  targetDate: "2028-07-14",       // day the counter reaches 0 (LA 2028 Opening Ceremony)
  timeZone:   "Africa/Tunis",     // time zone used for the clock and the day change
  eventName:  "Jeux Olympiques",  // yellow text, top left
  clockTitle: "LOS ANGELES 2028"  // text in the centre of the clock
};
```

## Run locally

Open `index.html` in any modern browser, or serve the folder:

```bash
git clone https://github.com/aminebenjebli/olympic-countdown-display.git
cd olympic-countdown-display
python3 -m http.server 8000   # then open http://localhost:8000
```

For a display screen, open the page in full-screen or kiosk mode (for example `F11` in most browsers). Make sure the device's clock syncs its time automatically.

## Deployment

The site is deployed with **GitHub Pages** from the `main` branch. Every push to `main` updates the live demo within a minute or two.

## Disclaimer

This is an independent project and is not affiliated with the International Olympic Committee (IOC) or LA28. The Olympic rings and related names are trademarks of the IOC.
