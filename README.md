# Asma Allah Al-Husna (أسماء الله الحسنى)

An Arabic, right-to-left web app to read and listen to the Names of Allah, with meanings and short explanations, a tasbih counter, and a kids corner with games.

**Live:** https://ahmedsobhy28.github.io/Asma-Allah-Husna-Interactive/

| Desktop | Phone |
| --- | --- |
| ![Desktop](docs/desktop.svg) | ![Phone](docs/phone.svg) |

## Features

- **Name of the day:** one name shown at the top each day, changing at local midnight
- **Listen view:** play the recording and the current name highlights in time with it
- **List view** of all names with search by name, meaning or explanation
- Tasbih counters
- **Kids corner:** a map quiz and a galaxy game
- Light and dark theme and font size controls (saved in your browser)

## Run it

It is plain HTML, CSS and JavaScript. Open `index.html` in a browser, or serve the folder with any static server.

## Files

- `index.html`, `style.css`, `script.js`: the app
- `data.js`: the names, meanings, explanations and the audio timing for each name
- the `.mp3` file: the recording used by the listen view, kept in the repo

## Notes

The audio is a local file, nothing is loaded from other sites except the fonts (Google Fonts) and the screenshot library used by the share feature. Meanings and explanations are written in `data.js` and should be reviewed by a knowledgeable person before being relied on.

## License

MIT for the code. The recording is not covered by this license.
