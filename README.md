# Athena for T3 Code

A light and dark theme with a four-color pixel-art landscape, a translucent sidebar and a frosted composer. Both appearances and the wallpaper are embedded in [athena.json](athena.json).

| Dark | Light |
| --- | --- |
| [![Dark theme preview](Previews/Dark.png)](Previews/Dark.png) | [![Light theme preview](Previews/Light.png)](Previews/Light.png) |

[Reference design by Y3ssin](https://x.com/mohvmedyvssine/status/2137163892526575929) · [Dark reference](https://x.com/mohvmedyvssine/status/2137163892526575929/photo/2) · [Light reference](https://x.com/mohvmedyvssine/status/2137163892526575929/photo/1)

## Import

Open [athena.json](athena.json) on GitHub and select **Download raw file**. Then in T3 Code follow these steps.

1. Open **Settings → Appearance → Colors & themes → Add theme** in T3 Code.
2. Under **Theme file**, select **Choose files** and open **athena.json**. You can also drop the JSON on the file area.
3. Choose **Use for both light and dark** for Athena. Use **System** if you want T3 Code to follow macOS.

The JSON contains both palettes, the image and the CSS. It has no external image or font requests. You can move the other files after importing. Select a built-in theme to switch back.

### Install from a local clone

If the T3 CLI is installed, run this command from the repository root to set Athena as the environment theme.

```sh
t3 theme set ./athena.json
t3 theme show
```

## Match the reference layout

- Enable **Settings → Labs → Boring sidebar (group by project)** for the project rows in the post. Resize the sidebar to about 18% of the window. T3 Code moves **Thread details** into a popover when space is tight. You can also close it manually.
- The new-thread box follows **Settings → Appearance → Chat width**. The previews show **Comfortable**, which caps the box at 736 px with a 16 px interface. At the proportions in the post, **Wide** and **Full** both give the box the pictured narrow margins.
- Open a new thread without a project. Use a landscape window near 1.85 to 1. T3 Code positions the heading and controls according to the available space.
- The reference fits a 16 px interface and a 14 px prompt with 100% contrast. The theme puts T3 Code’s bundled Inter Variable first for the interface and prompt. The editor and terminal keep their existing fonts.
- If the app displays an independent light and dark selector, choose Athena in both. The theme does not change your project grouping, provider, model, permissions or system appearance.

## Files and design notes

Open [Preview.html](Preview.html) locally to try the appearance switch in the upper right. The sample projects, controls and model label illustrate the post. Only the appearance switch is interactive.

The standalone [dark wallpaper](Wallpapers/Athena%20Dark.png) and [light wallpaper](Wallpapers/Athena%20Light.png) are 3704 × 2000 PNGs. These are integer enlargements of the 926 × 500 pixel-art grid, preserving the hard edges. The theme uses the small grid directly and maps the same pixels to light shades in CSS.

The supplied JPEG matched the composition but softened the pattern. The dark screenshot supplied the visible dither and its four colors, `#07080A`, `#141821`, `#293143` and `#576581`. The obscured areas were reconstructed from the aligned JPEG. The light tones were estimated from the matching regions of the light screenshot. JPEG compression, resizing and font rendering prevent a guaranteed pixel match.

The sidebar tint is about 59% opaque. The composer uses 80% opacity with 16 px blur in dark mode and 12 px in light mode. The top gradient fades across the upper third. I added a subtle shadow to the access label and a translucent layer behind populated conversations for readability. Colors outside the screenshots, including code and terminal surfaces, follow the same palette and T3 Code’s native status colors.

Checked with T3 Code Nightly 0.1.19-nightly.20261228.6924. The Appearance importer and CLI accepted both palettes. In an isolated profile, the new-thread box matched the stock layout in both appearances at ten window widths from 1024 to 1720 px. Future app layout changes may affect the CSS.
