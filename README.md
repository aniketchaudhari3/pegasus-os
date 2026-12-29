# Pegasus OS

A desktop operating system that runs in a browser tab, written in plain JavaScript.

**[Try it live](https://pegasus-os.netlify.app)** · [Watch v2 (2017)](https://youtu.be/5xMvzAlqb28) · [Watch v1 (2016)](https://www.youtube.com/watch?v=eJ5SAL0HZWk)

![Pegasus OS lock screen with the time, a user icon and a password field](screenshot.jpg)

I started this in 2016, put it on GitHub in 2019, and have kept it running since. The source code for v1 is lost. This is v2.

## What's inside

- A lock screen, windows, themes and settings
- A terminal (type `help` for the commands), notepad, calculator, calendar and drawing app
- A small browser and three games

On first run it tells you the default password. Your name and password are kept in this browser's local storage, so don't use a real password.

## Run it

There is nothing to build or install. Clone the repository and open `index.html`, or serve the folder:

```bash
git clone https://github.com/aniketchaudhari3/pegasus-os.git
cd pegasus-os
python3 -m http.server 8000
```

## Where things live

| Path | What it does |
| --- | --- |
| `index.html` | The desktop |
| `res/js/window_manager.js` | Opening, moving and closing windows |
| `res/js/app_manager.js` | Launching apps |
| `res/js/terminal.js` | Terminal commands |
| `res/apps/` | Apps and games that run in their own page |

Thanks to everyone who sent pull requests in October 2020.

Made by [Aniket Chaudhari](https://aniketchaudhari.com). Licence: [LICENSE.md](LICENSE.md).
