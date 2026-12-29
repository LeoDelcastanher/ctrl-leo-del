<p align="center">
  <img src="logo.svg" alt="Ctrl Leo Del logo" width="160">
</p>

# Ctrl Leo Del — logo screen

The Ctrl Leo Del logo, full screen, for leaving open on a monitor or TV in the background while filming.
Every so often it does something: a neon-style **flicker**, a short **glitch**, or a **key press** (the tile dips like a key being hit).
When the page opens, the letters switch on one by one.

Plain HTML, CSS and JavaScript. No build step, nothing to install.

## Styles

The logo comes in different styles. Pick one with `?style=` in the link, with <kbd>S</kbd>, or in the menu.

| Style | Link | Looks like |
|---|---|---|
| Basic | [the plain link](https://leodelcastanher.github.io/ctrl-leo-del/) | The logo as it is: grey tile, white letters, dark background |
| Retro | [`?style=retro`](https://leodelcastanher.github.io/ctrl-leo-del/?style=retro) or [`/retro/`](https://leodelcastanher.github.io/ctrl-leo-del/retro/) | An 80s/90s tube TV: VCR-blue tile, scanlines, colour fringes, static and curved glass |

`/retro/` is a short link: it opens the page with `?style=retro`.
Styles work together with every other option and preset, for example `/retro/?every=20` or `?style=retro&fx=glitch`.
A style name that doesn't exist shows the basic logo.

In the retro style the effects behave like an old TV:

- **Intro:** the TV switches on, from a bright line that opens into the picture.
- **Flicker:** the whole picture dims, like a weak signal.
- **Glitch:** bad tracking, with torn strips under a band of static. Now and then the picture rolls once.
- **Key press:** the same as in the basic style.

## Using it

Open the page and click anywhere (or press <kbd>F</kbd>) for fullscreen.
The cursor, help text and menu fade out after a few seconds without mouse movement, so they never end up on camera.

| Key | Does |
|---|---|
| <kbd>F</kbd> or click | Fullscreen on/off |
| <kbd>M</kbd> | Menu on/off |
| <kbd>S</kbd> | Next style |
| <kbd>1</kbd>–<kbd>9</kbd> | Switch to that preset |
| <kbd>←</kbd> <kbd>→</kbd> | Previous / next preset |
| <kbd>G</kbd> | Glitch now |
| <kbd>L</kbd> | Flicker now |
| <kbd>P</kbd> | Key press now |
| <kbd>B</kbd> | Play the switch-on intro now |
| <kbd>Space</kbd> | A random effect now |

Pressing a key doesn't bring the cursor or help text back, so you can cue an effect on camera.

### Menu and presets

Press <kbd>M</kbd> or the **Menu** button in the bottom-right corner.
Pick one of the presets, or change the effects, timing, size and background yourself.

| # | Preset | What it does |
|---|---|---|
| 1 | Default | All effects, every ~12 s |
| 2 | Calm | All effects, every ~25 s |
| 3 | Busy | All effects, every ~5 s |
| 4 | Flicker only | Just the neon flicker |
| 5 | Glitch only | Just the glitch |
| 6 | Key press only | Just the key press |
| 7 | Still | No effects on their own; cue them with the keys |
| 8 | Black background | All effects, on pure black |
| 9 | Long display | Calm, with slow drift for OLED TVs |

Presets don't change the style, the logo size or the intro setting.
Whatever you choose is written into the page's link straight away, so you can bookmark it, or use **Copy link** and open the same setup on another screen.

While the page is open on the hosted site, it keeps the screen from going to sleep.
Browsers don't allow this when `index.html` is opened straight from the disk.

## Link options

The menu fills these in for you. You can also add them to the end of the link by hand, for example `?fx=glitch,flicker&every=20&bg=000000`.

| Option | Default | What it does |
|---|---|---|
| `style` | `basic` | How the logo looks: `basic` or `retro`. See [Styles](#styles). |
| `fx` | `all` | Which effects run on their own: any of `flicker`, `glitch`, `press` separated by commas, or `none`. |
| `every` | `12` | Average seconds between effects. The exact gap is random, between half and one and a half times this. |
| `bg` | `0c0f10` | Background colour as a hex code, without `#`. |
| `size` | `60` | Logo size, as a percentage of the screen's shorter side. |
| `boot` | `1` | `0` skips the letters switching on when the page opens. |
| `drift` | `0` | `1` makes the logo wander very slowly to protect OLED screens from burn-in. It's off by default because the movement shows up between jump cuts. |

## Filming tips

- **Bands or flicker on camera that isn't the effect:** that's the camera's shutter against the screen's refresh rate. Set the shutter to 1/50 or 1/60 (match your country's mains frequency) and it goes away.
- **Too bright or washed out:** turn the screen's brightness down rather than changing the colours. The dark background holds up better on camera.
- **Wavy patterns over the retro style:** the camera is picking up the scanlines. Move the camera a little, or put the screen slightly out of focus.
- **OLED TV left on for hours:** add `?drift=1`.

## Running it locally

```sh
python -m http.server 8000
```

Then open <http://localhost:8000/>. Opening `index.html` directly works too, except for keeping the screen awake.

## Adding a style

Take `neon` as an example name:

1. Add `{ id: 'neon', name: 'Neon' }` to `STYLES` in `screen.js`. That gives it `?style=neon`, a button in the menu and a place in the <kbd>S</kbd> order.
2. Create `styles/neon.css` and link it in `index.html`. Start every rule with `[data-style="neon"]`, so it can't change the other styles.
3. Optional: to replace an effect, add your own version under `neon` in `STYLE_EFFECTS` in `screen.js`. Any effect you leave out works as in the basic style.
4. Optional: for a short link, copy `retro/index.html` to `neon/index.html` and change `retro` to `neon` inside it.
5. Add it to the [Styles](#styles) table above.

## Updating

When you change `screen.js`, `screen.css` or a file in `styles/`, bump the `?v=` number on their links in `index.html`.
Browsers keep the old files for a few minutes otherwise, and a screen that already had the page open would mix old and new.
