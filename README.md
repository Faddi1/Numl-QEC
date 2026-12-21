# NUML QEC Survey Auto Fill

A small Chrome extension (Manifest V3) that saves time on the NUML QEC survey forms. Choose an answer in the popup (default: **Agree**), click **Fill survey**, and every question on the page is answered. You then review the form and submit it yourself.

> The extension never submits anything. It only changes the answers on the page you are viewing, so you can check or change any answer before you press Submit.

## Features

- **Popup with answer picker**: Strongly Agree, Agree, Neutral, Disagree or Strongly Disagree. Your last choice is remembered.
- **Exact matching**: choosing "Agree" never selects "Strongly Agree" or "Disagree".
- **Radio buttons and dropdowns** are both supported, including inside iframes.
- **Highlights unfilled questions** with a red outline when no matching option exists, so you can answer those by hand.
- **Status message** in the popup: how many questions were filled, and how many were not.
- **Page check**: only works on `https://v2portals.numl.edu.pk/*`. On other sites it asks you to open the survey page.
- **Private**: no data collection, no network requests, no external dependencies. It runs only when you click the button (`activeTab` permission).

## Project structure

```
Numl-QEC/
├── manifest.json        Extension manifest (MV3)
├── src/
│   ├── popup.html       Popup UI
│   ├── popup.css        Popup styles (light and dark)
│   ├── popup.js         Popup logic: settings, injection, status
│   └── fill.js          Page script that finds and selects the answers
├── icons/               16, 48 and 128 px icons
├── LICENSE
└── README.md
```

## Installation

1. Download this repository (**Code → Download ZIP**) or clone it, and extract it.
2. Open Chrome (or Edge or Brave) and go to `chrome://extensions`.
3. Turn on **Developer mode** (top-right).
4. Click **Load unpacked** and select the project folder (the one that contains `manifest.json`).
5. Optional: pin the extension from the puzzle-piece menu.

## Usage

1. Sign in to the NUML portal and open the survey page.
2. Click the extension icon and pick the answer you want.
3. Click **Fill survey**.
4. Check the form, fix anything that is highlighted or that you want to change, then submit it yourself.

## How it works

1. `popup.js` checks that the current tab is the NUML portal, then injects `fill.js` into it (all frames).
2. `fill.js` groups radio inputs by `name`, reads each option's label and picks the one whose text matches your chosen answer exactly. It does the same for `<select>` elements.
3. It clicks the option so the site's own event handlers run. If that fails, it sets the value and dispatches `input` and `change` events.
4. Questions without a matching option are counted and, if enabled, outlined in red.

## Limitations

- Only exact option text is matched. If the portal uses different wording, those questions are skipped and highlighted.
- If the portal changes its page layout, the script may need updating.
- Not published on the Chrome Web Store, so it has to be loaded manually.

## Responsible use

Survey feedback helps the university improve teaching quality. This tool is a convenience for when your honest answer really is the one you pick. Always review the form and change any answer that doesn't reflect your real opinion before submitting.

## Disclaimer

This is an unofficial student project. It is not affiliated with or endorsed by NUML. Use it at your own risk and follow your university's policies.

## License

[MIT](LICENSE)
