# <img src="mark.svg" width="32" alt=""> Which screen version does a Manba One V2 have?

OpenManba is a hobby project for custom firmware on the screen of the Manba One V2 controller: your own startup logo, idle animations and a few small games. It is not by Manba and not released yet.

| Games menu | Stack | Own animation as the idle screen |
|---|---|---|
| ![Games menu on the controller](photos/menu.jpg) | ![The game Stack on the controller](photos/stack.jpg) | ![A colourful pattern and the battery level on the controller](photos/idle.jpg) |

So far we have seen one version of the official screen firmware, 2.0.4. This page asks owners of other controllers which version they have. People who said yes get a link of their own.

## What the page does

1. It connects to the controller over Bluetooth, in Chrome or Edge. You choose the device yourself, in the browser's own list.
2. It reads a few short pieces of the screen firmware and compares them with 2.0.4.
3. Only if they differ, it reads the whole screen firmware, twice, to be sure.
4. It sends the result to the server it came from, encrypted. Only the owner of the project can open it.

**Always sent:** the version, and what you fill in: when you bought the controller, whether you ever updated it, whether you want a message later, and an address for a coffee. What you fill in is optional.
**Sent only if the version is new:** a copy of the screen firmware.
**Never read:** your settings and paired devices. They are stored at `0x700000` and above; the page reads nothing above `0x200000`.

## Can it change the controller?

The page has no command for it. The list `ALLOWED` in [`index.html`](index.html) names all it can send: `storage`, `base`, `version` and `readFlash`. There is no command to erase, write or install.

The controller has to be in its upgrade mode, because the screen firmware can only be read there. To leave it, switch the controller off. Do not press LB, RB or X together with the four buttons that open it: the controller could reset its settings.

## Why does each person get a link of their own?

So that a result can be matched to the person who sent it, and so that nobody else can fill the server. A link takes one result. The server keeps the time and the result, not your IP address. The page is delivered through Cloudflare.

## Is this the same page?

`index.html` is the file that the server sends, byte for byte. To compare, with your own link:

```
curl -s YOUR-LINK | sha256sum
sha256sum index.html
```

The long lines in it are the photos and the typeface. The program is at the end, and the page shows it too, under "Show the code".

## Licence

The page is under the [MIT licence](LICENSE), the typeface [Inter](https://github.com/rsms/inter) under the [SIL Open Font License](OFL.txt), the icons from Google's [Material Icons](https://github.com/google/material-design-icons) under the [Apache License 2.0](Apache-2.0.txt).
