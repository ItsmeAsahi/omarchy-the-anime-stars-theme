# The Anime Stars

A dark midnight-purple theme for [Omarchy OS](https://omarchy.org), crafted for anime fans who love a crisp amethyst aesthetic. Designed around a 4K shonen crossover centerpiece featuring **Asta** (*Black Clover*), **Tanjiro Kamado** (*Demon Slayer*), **Monkey D. Luffy** (*One Piece*), **Naruto Uzumaki** (*Naruto*), **Izuku Midoriya / Deku** (*My Hero Academia*), and **Kaiju No. 8**, paired with matching 4K purple anime wallpapers.

![The Anime Stars Preview](preview-images/wallpaper1.png)
![The Anime Stars Preview](preview-images/wallpaper2.png)
![The Anime Stars Preview](preview-images/preview-1.png)
![The Anime Stars Preview](preview-images/preview-2.png)



## Installation

### Via CLI

```bash
omarchy theme install https://github.com/<your-github-username>/omarchy-the-anime-stars-theme.git
```

### Via the Omarchy Menu

1. Press `Super + Alt + Space` to open the Omarchy menu.
2. Navigate to **Install > Style > Theme**.
3. Paste the repository URL:
   ```text
   https://github.com/<your-github-username>/omarchy-the-anime-stars-theme
   ```

Once installed, switch to it anytime with:

```bash
omarchy theme set "The Anime Stars"
```

## Included Wallpapers

All four wallpapers in `backgrounds/` are **4K (`3840x2160`)**:

| File | Description | Resolution |
| --- | --- | --- |
| `1-shonen-crossover-4k.jpg` | Midnight-purple crossover featuring Asta, Tanjiro, Luffy, Naruto, Deku, and Kaiju No. 8 (upscaled to 4K with Real-ESRGAN `realesrgan-x4plus-anime`) | `3840x2160` |
| `2-black-asta.jpg` | Dark violet anti-magic Asta (*Black Clover*) | `3840x2160` |
| `3-tanjiro-violet.jpg` | Orchid-purple Tanjiro Kamado (*Demon Slayer*) | `3840x2160` |
| `4-deku-twilight.jpg` | Indigo-violet twilight Deku (*My Hero Academia*) | `3840x2160` |

## Color Palette

Mode: **dark** — Omarchy automatically generates terminal, Hyprland, Neovim, VS Code, shell, and app colors from [`colors.toml`](colors.toml).

| Role | Hex |
| --- | --- |
| Background | `#141021` |
| Dark Background | `#0f0c1a` |
| Darker Background | `#090710` |
| Lighter Background | `#221b38` |
| Selection | `#36285a` |
| Muted | `#5e4e82` |
| Accent | `#b78bff` |
| Icon Mark | `#c9a4ff` |
| Foreground | `#e6def5` |
| Dark Foreground | `#9183b0` |
| Light Foreground | `#f0eaff` |
| Bright Foreground | `#f7f3ff` |

### ANSI / Semantic Colors

| Color | Normal | Bright |
| --- | --- | --- |
| Red | `#ff6b8b` | `#ff8ca5` |
| Yellow | `#f5cb6e` | `#ffde8f` |
| Green | `#72dfa8` | `#95edc0` |
| Cyan | `#66d9ef` | `#8be7f7` |
| Blue | `#8ab4ff` | `#a9c8ff` |
| Magenta | `#d68fff` | `#e4b3ff` |
| Orange | `#ff9966` | — |
| Brown | `#8c6d62` | — |

### Contrast Highlights

- Foreground on Background: **14.33:1**
- Foreground on Selection: **10.03:1**
- Accent on Background: **7.24:1**
- Dark Foreground on Background: **5.40:1**

## Repository Structure

```text
.
├── backgrounds/
│   ├── 1-shonen-crossover-4k.jpg
│   ├── 2-black-asta.jpg
│   ├── 3-tanjiro-violet.jpg
│   └── 4-deku-twilight.jpg
├── colors.toml
├── preview.png
└── README.md
```

## Notes & Credits

- Color palette and theme configuration generated for Omarchy OS using only `colors.toml` (no custom Lua, terminal overrides, or `vscode.json`).
- `1-shonen-crossover-4k.jpg` was AI-generated and enhanced to `3840x2160` using [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) (`realesrgan-x4plus-anime`).
- `2-black-asta.jpg`, `3-tanjiro-violet.jpg`, and `4-deku-twilight.jpg` were sourced from [Wallhaven](https://wallhaven.cc). All anime characters and artwork remain the property of their respective creators and rights holders.
