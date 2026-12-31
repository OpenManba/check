# <img src="mark.svg" width="32" alt=""> Which screen version does your controller have?

<p align="center"><a href="https://check.openmanba.dev/"><img src="start.svg" width="720" alt="Check my controller"></a></p>
<h2 align="center"><a href="https://check.openmanba.dev/">check.openmanba.dev</a></h2>
<p align="center">Open it in Chrome or Edge on a computer or Android phone with Bluetooth.<br>It takes less than 1 minute, or about 6 minutes if your version is new.<br>Nothing on the controller is changed.</p>

OpenManba is a hobby project for custom firmware on the screen of the Manba One V2 controller: your own startup logo, idle animations and a few small games. It is not by Manba and not released yet.
The page also accepts controllers that look like it, such as the Cyberwolf Vision Alpha, to find out whether they have the same screen firmware.

| Games menu | Stack | Own animation as the idle screen |
|---|---|---|
| ![Games menu on the controller](photos/menu.jpg) | ![The game Stack on the controller](photos/stack.jpg) | ![A colourful pattern and the battery level on the controller](photos/idle.jpg) |

So far two versions of the official screen firmware are known, 2.0.4 and 2.0.2. Every Manba One V2 helps: the more versions are known, the more controllers OpenManba can support.

## What the page does

1. It connects to the controller over Bluetooth, in Chrome or Edge. You choose the device yourself, in the browser's own list.
2. It reads a few short pieces of the screen firmware and compares them with the known versions, 2.0.4 and 2.0.2.
3. Only if they differ, it reads the whole screen firmware, twice, to be sure.
4. It sends the result to the server it came from, encrypted. Only the owner of the project can open it.

**Always sent:** the version, and what you fill in: which controller you have, when you bought it, whether you ever updated it, whether you want a message later, your user name, and an address for a coffee. What you fill in is optional.
**Sent only if the version is new:** a copy of the screen firmware.
**Sent only if you click Send report or It does not open:** a short report for a controller that does not fit. It contains your answers and the log of the page, but no firmware.
**Never read:** your settings and paired devices. They are stored at `0x700000` and above; the page reads nothing above `0x200000`.

## Can it change the controller?

The page has no command for it. The list `ALLOWED` in [`index.html`](index.html) names all it can send: `storage`, `base`, `version` and `readFlash`. There is no command to erase, write or install.

The controller has to be in its upgrade mode, because the screen firmware can only be read there. To leave it, switch the controller off. Do not press LB, RB or X together with the four buttons that open it: the controller could reset its settings.

## Who can use it?

Everybody with a Manba One V2 or a controller that looks like it. On another controller, the four buttons may do something else. Some people got a link of their own, which takes one result. The open page takes 20 results a day, so that nobody can fill the server. If yours is refused, try again the next day.

The server keeps the time and the result, not your IP address. The page is delivered through Cloudflare.

## Is this the same page?

`index.html` is the file that the server sends, byte for byte. To compare:

```
curl -s https://check.openmanba.dev/ | sha256sum
sha256sum index.html
```

The long lines in it are the photos and the typeface. The program is at the end, and the page shows it too, under "Show the code".

## Licence

The page is under the [MIT licence](LICENSE), the typeface [Inter](https://github.com/rsms/inter) under the [SIL Open Font License](OFL.txt), the icons from Google's [Material Icons](https://github.com/google/material-design-icons) under the [Apache License 2.0](Apache-2.0.txt).
