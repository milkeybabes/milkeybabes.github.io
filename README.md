# Michael Archer’s Arcade Memories

A single-page, retro arcade showcase for twenty-seven native Python arcade translations from the golden era of the arcades.
Everything is in `index.html`: no build step and no dependencies (fonts load from Google Fonts).

## Publish it on GitHub Pages

1. Create a repo named **`milkeybabes.github.io`** (this exact name gives you the root URL).
2. Add `index.html` (and this README) and push to `main`.
3. Go to **Settings → Pages**, set *Source* to **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. After a minute or two the site is live at **https://milkeybabes.github.io/**.

Custom domain later: add it under *Settings → Pages → Custom domain*, point a CNAME (or A records)
at GitHub as instructed there, and tick **Enforce HTTPS**.

## Adding another game

All the games are in the `G` list near the top of the script in `index.html`. Copy an existing line and change it:

```js
{r:'Xevious', t:'XEVIOUS', y:1982, m:'Namco', cpu:'Z80', c:'#9be34f', k:'xev', loc:1459,
 d:'One or two sentences about the game.',
 keys:['5 coin','1 start','Arrows move','Z zapper']},
```

| Field | Meaning |
|---|---|
| `r` | Repo name exactly as on GitHub (builds the source link) |
| `t` | Title on the marquee |
| `y`, `m`, `cpu` | Year, maker and original CPU (the CPU must be one of the filter buttons: 8080, 8085, Z80, 6502, 6809, 68010) |
| `c` | The cabinet's neon colour |
| `k` | Which animated preview to show (`inv`, `inv2`, `ast`, `gx`, `phx`, `mc`, `bz`, `astd`, `cen`, `def`, `sg`, `gg`, `scr`, `tem`, `tem2`, `gorf`, `xev`, `dd`, `rob`, `sd`, `mil`, `cc`, `sw`, `sf`, `mm`, `esb`, `bb`); reuse the closest one, or ask for a new one |
| `loc` | Lines of Python, used for the high-score table |

Cards appear in the order of the list, so keep it in date order. Also update the counts in the hero
(arcade games, lines of Python and the HI-SCORE number).

## Previews

Each cabinet's animated screen is a small canvas sketch in the page itself, not real game footage.
To use real gameplay instead, record a short clip of each game (F12 screenshots or AVI recordings,
converted to a looping GIF or WebM), save them in a `media/` folder, and swap the `<canvas>` in each card for an
`<img>` or `<video autoplay muted loop playsinline>`.

## Coffee link

The "Thanks for playing" section and the footer both link to https://buymeacoffee.com/mikeybabes. Search `index.html` for `buymeacoffee` to change it.
