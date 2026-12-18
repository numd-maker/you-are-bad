# ⏳ Focus Reminder (도파민 분쇄기)

A playful focus timer switches from a quiet quote to a deliberately blunt reminder when a 15-second countdown runs out.

[Open the live demo](https://hellofsaid.netlify.app/)

<img src="docs/screenshots/app.png" width="860" alt="A quote in the quiet view, with the countdown active and spoken reminders switched off.">

*A quote in the quiet view, with the countdown active and spoken reminders switched off.*

## ✨ Features

* Refresh the quote to restart the countdown, or trigger a reminder immediately.
* Watch the progress bar shift from green to amber to red as time runs down.
* Browse reminders and hold the confirmation button for about three seconds to return to the quote.

## 🛠️ Built With

JavaScript, Tailwind CSS, Web Audio API and speech synthesis.

## How it works

A timer controls the switch between the two views. A second timer measures how long the button stays pressed. Letting go early resets the hold progress.

## Try it

Lower the volume before starting. Toggle **음성 읽기** to control speech, trigger the reminder, then open the confirmation dialog and hold its red button. Releasing it early lets you test the reset.

The alert uses sound, flashing effects and blunt Korean language. The countdown runs inside the page and does not monitor other apps.

## Run locally

From the repository folder, start a local web server with Python 3.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) with an internet connection to load the external libraries.
