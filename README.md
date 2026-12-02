# COIN-OP.PY: arcade showcase site

A single-page, retro arcade showcase for ten native Python arcade translations.
Everything is in `index.html`: no build step and no dependencies (fonts load from Google Fonts).

## Publish it on GitHub Pages

1. Create a repo named **`milkeybabes.github.io`** (this exact name gives you the root URL).
2. Add `index.html` (and this README) and push to `main`.
3. Go to **Settings → Pages**, set *Source* to **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. After a minute or two the site is live at **https://milkeybabes.github.io/**.

Custom domain later: add it under *Settings → Pages → Custom domain*, point a CNAME (or A records)
at GitHub as instructed there, and tick **Enforce HTTPS**.

## Turning on a PLAY button

Each game's browser build lives on its own Pages URL, `https://milkeybabes.github.io/<repo>/`.
When one is live, add the repo name to the `LIVE` list near the top of the script in `index.html`:

```js
const LIVE = ['Centipede', 'asteroids'];
```

The card's "COMING SOON" changes to **▶ PLAY**.

## Making each game run in the browser (pygbag)

Install the tool once with `pip install pygbag`. Then, per game:

### Changes every game needs

1. **Entry file.** pygbag starts `main.py` in the folder you give it. Add a small `main.py` that starts the game,
   or rename the launcher (Space Invaders already has one).
2. **Async main loop.** Turn the top-level loop into `async def main()`, put `await asyncio.sleep(0)`
   straight after `pygame.display.flip()`, and finish with `asyncio.run(main())`. Only the outer loop
   needs this; inner `while True:` loops that finish within a frame can stay as they are.
3. **Keys the browser takes.** F5 reloads the page, F11 and F12 belong to the browser, and **Ctrl+W closes the tab**.
   For the web build, map pause to `P`, drop the F11/F12 features, and use **Space** for fire.
   This matters most where WASD is combined with Ctrl to fire (Asteroids Deluxe, Star Wars, Scramble).
4. **Sound.** Convert WAV to **OGG** (it is much smaller and plays reliably in browsers), and don't play sound
   until the first key press. The arcade "insert coin" flow handles this naturally.
5. **No desktop-only extras.** Switch off AVI recording, screenshot saving, `subprocess`, Windows `ctypes` calls
   and command-line options in the web build. Check with `if sys.platform == "emscripten":`.
6. **Saved files.** High-score files are written to browser memory and are lost when the page reloads.
   That's fine for a demo.
7. **Test, then publish.** Run `pygbag .` and open http://localhost:8000. To publish, push the generated
   `build/web` folder to a `gh-pages` branch, or to a `/docs` folder that Pages serves.

### Per-game notes (from a scan of each repo)

| Game | Size | Things to watch | Effort |
|---|---|---|---|
| Centipede | 0.5 MB | No sound files (sound is generated), no extra libraries. **Best first pilot.** | Low |
| Asteroids | 0.3 MB | `mame_compatible_avi` is imported at startup, so make it optional. 10 small WAVs → OGG. | Low |
| Space Invaders | 3.9 MB | Windows DPI `ctypes` call in `main.py`; skip it on the web. | Low |
| Space Invaders Part II | 2.7 MB | Same `ctypes` call, and `subprocess` is imported at the top of `part2_play.py`. Leave `tests/`, `docs/`, `archive/` and `tools/` out of the web build. | Low |
| Galaxian | 1.4 MB | Uses **numpy** (pygbag supports it). `requirements.txt` says `pygame`, so switch it to `pygame-ce`. The launcher scripts aren't needed. | Low–medium |
| Asteroids Deluxe | 4.3 MB | Pillow is only used for artwork; keep the web build artwork-free. Thrust on W plus Ctrl to fire, so remap fire. 16 WAVs → OGG. | Medium |
| Galaga | 1.7 MB | Leave out the two MAME-captured WAVs (your own README says not to publish them). | Medium |
| Scramble | 6.8 MB | Uses **Pillow** in `scramble_assets.py`. Pre-render those images to PNG, or load them with `pygame.image`. | Medium |
| Star Wars | 21 MB | 18 MB of WAV sound, so convert to OGG. Mouse yoke works, but keep the keyboard fallback. | Medium |
| Marble Madness | 39 MB | 38 MB of sound (51 WAV + 20 OGG). `marble_levels.py` imports **Pillow** at startup. Biggest download. | High |

Pillow support in pygbag is limited, so it is safest to keep it out of the runtime path completely.

## Previews

Each cabinet's animated screen is a small canvas sketch in the page itself, not real game footage.
To use real gameplay instead, record a short clip of each game (F12 screenshots or AVI recordings,
converted to a looping GIF or WebM), save them in an `media/` folder, and swap the `<canvas>` in each card for an
`<img>` or `<video autoplay muted loop playsinline>`.
