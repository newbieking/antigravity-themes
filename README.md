# Antigravity Themes

A multi-plugin collection of custom UI themes for **Google Antigravity**.

Each directory under `plugins/` is an independent Antigravity theme plugin — install only the themes you like, or enable several and switch anytime under **Settings > Appearance > Preset**.

> **Disclaimer:** Unofficial, fan-made theme collection. Not affiliated with or endorsed by Google. Visual character artwork and motion clips were created with AI-assisted generation tools.

---

## Included Themes

| Plugin | Display Label | Mode | Wallpapers | Bundle Size |
| :--- | :--- | :---: | :--- | :---: |
| [`plugins/gemini-daybreak-theme`](plugins/gemini-daybreak-theme) | **Gemini Daybreak** | Light | Animated WebP — Home (`1280×720`, 46-frame seamless loop) + Chat bottom-right safe area (`1600×1000`, 48-frame seamless loop, zero text overlap) | ~2.78 MiB |
| [`plugins/gemini-starlight-theme`](plugins/gemini-starlight-theme) | **Gemini Starlight** | Dark | Animated SVG — Home hero + starry Chat backdrop + bottom-peeking Chat column layer (CSS `@keyframes`, `prefers-reduced-motion` aware) | ~188 KiB |

### Preview — Gemini Daybreak (Light)

| Home | Chat |
| :---: | :---: |
| ![Gemini Daybreak Home](plugins/gemini-daybreak-theme/assets/gemini-daybreak-home.webp) | ![Gemini Daybreak Chat](plugins/gemini-daybreak-theme/assets/gemini-daybreak-chat.webp) |

### Preview — Gemini Starlight (Dark)

| Home | Chat Backdrop |
| :---: | :---: |
| ![Gemini Starlight Home](plugins/gemini-starlight-theme/assets/gemini-home.svg) | ![Gemini Starlight Chat](plugins/gemini-starlight-theme/assets/gemini-chat.svg) |

---

## Installation

Copy any desired plugin folder from `plugins/` into your global Antigravity plugins directory:

- **Windows (PowerShell):**
  ```powershell
  git clone https://github.com/newbieking/antigravity-themes.git
  Copy-Item -Recurse "antigravity-themes\plugins\gemini-daybreak-theme" "$HOME\.gemini\config\plugins\"
  ```
- **macOS / Linux:**
  ```bash
  git clone https://github.com/newbieking/antigravity-themes.git
  cp -r antigravity-themes/plugins/gemini-daybreak-theme ~/.gemini/config/plugins/
  ```

After copying:
1. Open the plugin in Antigravity's **Plugins Manager** (files refresh automatically).
2. Click **Apply** on the theme card under **Themes**.
3. Switch themes or revert to `Default` anytime via **Settings > Appearance > Preset**.

---

## Repository Structure

```text
antigravity-themes/
  README.md
  LICENSE
  .gitignore
  plugins/
    gemini-daybreak-theme/
      plugin.json
      themes/gemini-daybreak.json
      assets/
        gemini-daybreak-home.webp
        gemini-daybreak-chat.webp
    gemini-starlight-theme/
      plugin.json
      themes/gemini-starlight.json
      assets/
        gemini-home.svg
        gemini-chat.svg
        gemini-chat-column.svg
```

---

## Authoring Standards (for future themes)

- Keep each theme as a self-contained plugin under `plugins/<plugin-name>/` with `plugin.json`, `themes/<id>.json`, and `assets/`.
- Respect Antigravity wallpaper limits:
  - `.svg`: `<= 512 KiB`, well-formed UTF-8 XML with `<svg xmlns="http://www.w3.org/2000/svg">` and no DTD.
  - `.webp` (static or animated), `.png`, `.jpg`, `.jpeg`: `<= 4 MiB`.
- Meet **WCAG AA** contrast ratios: `>= 4.5:1` for body & primary control text, `>= 3:1` for accents, links, status tokens, and code comments.
- Prefer non-overlapping safe-area layouts for chat wallpapers so reading clarity stays intact across window sizes.

## License

MIT License — applies to the theme JSON configurations, repository scripts, and documentation. See [LICENSE](LICENSE).
