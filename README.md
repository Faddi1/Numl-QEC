# NUML QEC Survey Auto-Agree

A tiny Chrome extension (Manifest V3) that saves time on the NUML QEC survey forms. With one click on the extension icon, it selects **"Agree"** for every question on the page. You then review the form and submit it yourself.

> The extension never submits anything. It only changes the answers on the page you are viewing, so you can check or change any answer before you press Submit.

## Features

- One-click filling: click the toolbar icon and every question is answered "Agree".
- Exact matching: only options labelled exactly `Agree` are chosen, never "Strongly Agree", "Somewhat Agree" or "Disagree".
- Supports both radio-button questions and dropdown (`<select>`) questions.
- Works inside iframes on the page.
- Shows a summary alert with the number of questions filled and any questions that had no "Agree" option.
- Runs only on `https://v2portals.numl.edu.pk/*` and only when you click the icon (uses `activeTab`).
- No data collection, no network requests, no external dependencies.

## Repository contents

| File | Purpose |
| --- | --- |
| `numl-autofill.zip` | The packaged extension (unzip before installing) |
| `numl-autofill/manifest.json` | Extension manifest (MV3, permissions, host access) |
| `numl-autofill/background.js` | Service worker. Injects `fill.js` when the icon is clicked |
| `numl-autofill/fill.js` | Finds the radio groups and dropdowns and selects "Agree" |

## Installation

1. Download `numl-autofill.zip` and extract it. You should get a folder called `numl-autofill`.
2. Open Chrome (or any Chromium browser such as Edge or Brave) and go to `chrome://extensions`.
3. Turn on **Developer mode** (top-right).
4. Click **Load unpacked** and select the extracted `numl-autofill` folder.
5. Optional: pin the extension from the puzzle-piece menu so the icon is always visible.

## Usage

1. Sign in to the NUML portal and open the survey page.
2. Click the **NUML Survey Auto Agree** icon in the toolbar.
3. A popup tells you how many questions were filled.
4. Look through the form, change any answers you want, then submit it yourself.

## How it works

1. `background.js` listens for a click on the extension icon and injects `fill.js` into the current tab, including all frames.
2. `fill.js` groups all radio inputs by their `name`.
3. For each group it reads the label text of every option and picks the one that is exactly "Agree" (case-insensitive).
4. It clicks the option so the site's own event handlers run. If that doesn't work, it sets the option directly and dispatches `input` and `change` events.
5. It does the same for any `<select>` element that has an "Agree" option.

## Limitations

- Only the option text `Agree` is matched. If a question uses different wording, it is skipped and counted in the alert.
- If the portal changes its page layout or the wording of its options, the script may need updating.
- The extension is not published on the Chrome Web Store, so you have to load it manually.

## Responsible use

Survey feedback helps the university improve teaching quality. This tool is a convenience for people whose honest answer really is "Agree". Always read through the form and change any answers that don't reflect your real opinion before submitting.

## Disclaimer

This is an unofficial student project. It is not affiliated with or endorsed by NUML. Use it at your own risk and follow your university's policies.
