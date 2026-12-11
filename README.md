# Devin for Solo Founders

Interactive slide deck for **"Devin for Solo Founders"**, presented by **Josué López** at **Devin Meetup El Salvador**.

The deck is a single HTML file (`index.html`) with all images, fonts, and styles embedded. Slide 10 ("Demos in action") embeds **3 recorded demo videos** of Devin, stored in the `videos/` folder next to `index.html`:

| Clip | File | Length |
| --- | --- | --- |
| 01 DeepWiki | `videos/02-deepwiki.mp4` | 0:46 |
| 02 Devin Review + Autofix | `videos/03-devin-review.mp4` | 0:45 |
| 03 Computer Use | `videos/01-devin-computer-use.mp4` | 0:30 |

The slide is an interactive player: click a card to switch clips (it autoplays), and the video pauses automatically when you leave the slide. The clips have no audio, so the speaker narrates over them. To use the deck offline, keep `index.html` and the `videos/` folder together.

## Live demo

https://devin-meetup-presentation.vercel.app

## Controls

| Key | Action |
| --- | --- |
| `→` / `Space` / `Page Down` / `Enter` | Next slide |
| `←` / `Page Up` / `Backspace` | Previous slide |
| `Home` / `End` | First / last slide |
| `F` | Toggle fullscreen |
| `S` | Toggle speaker notes |

On slide 10, `Space` toggles play/pause when the video is focused, while `←` / `→` still change slides.

You can also jump directly to a slide by adding its number to the URL, e.g. `#5`.

## Deploy

The site is static and needs no build step. On Vercel, import this repository with the framework preset set to **Other** and leave the build command empty.
