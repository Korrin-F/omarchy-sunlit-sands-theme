# Sunlit Sands

An [Omarchy](https://omarchy.org) theme. A warm sand page under a cool sky, for working in daylight. Inspired by the sunlit sands of the Arizona Desert. Theme contains optional extras including custom folder icons and app templates that require additional configuration (see below). This is the day companion of [Moonlit Sands](https://github.com/Korrin-F/omarchy-moonlit-sands-theme) dark theme.

![Sunlit Sands on the desktop: Zed, the terminal palette, Files and btop over a desert wallpaper](screenshots/desktop.webp)

## Install

```
omarchy theme install https://github.com/Korrin-F/omarchy-sunlit-sands-theme
```

Or in Omarchy: Super+Space, then Install > Style > Theme and paste the URL above.

It installs as `sunlit-sands`.

> [!NOTE]
> Not all theme elements are installed fully by this method, if you are interested in a fuller theme, including custom folder icons and more apps that have been customised for this theme, then see the full list of instructions below to install the rest.

## Wallpapers

Six scenes depicting the Arizona Desert at high noon. Painted in the same flat gouache style. Featuring bright bleached skies and sunlit sands. They are calm enough to keep the bar readable even in transparent mode. Each wallpaper was hand-tuned in Lightroom so the colours and lighting are cohesive across the set.

<p>
  <img src="screenshots/wallpaper-1-sonoran-desert-flat.webp" width="32%" alt="Sonoran desert flat">
  <img src="screenshots/wallpaper-2-saguaro-pair.webp" width="32%" alt="Saguaro pair">
  <img src="screenshots/wallpaper-3-mesa-and-cloud.webp" width="32%" alt="Mesa and cloud">
</p>
<p>
  <img src="screenshots/wallpaper-4-dry-riverbed.webp" width="32%" alt="Dry riverbed">
  <img src="screenshots/wallpaper-5-canyon-rim.webp" width="32%" alt="Canyon rim">
  <img src="screenshots/wallpaper-6-heat-shimmer-highway.webp" width="32%" alt="Heat shimmer highway">
</p>

## Theme Details

The page is warm sand and the panels are cool sky; that temperature contrast is what reads as sunlight. Selection is gold, the accent is sky cerulean, and the terminal palette leans on terracotta, ochre and sage reflecting the colors of the desert at high noon.

Care went into the details. The wallpapers were generated, then each one was hand-tuned in Lightroom so the colours and light agree across the set. The folder icons started as drafts and were refined by hand in Illustrator: a mesa with a saguaro on the plain folder, a glyph for each special one, exported at ten sizes. The boot logo was drawn pixel by pixel on the grid of the Omarchy wordmark. And every app was opened, inspected on screen and fine-tuned, one at a time.

<p>
  <img src="screenshots/terminal-palette.webp" width="48%" alt="The terminal palette">
  <img src="screenshots/files-mesa-folders.webp" width="48%" alt="Files with the mesa folder icons">
</p>

Left: the full palette in the terminal.
Right: Files with the theme's custom folder icons. All folders are of a terracotta mesa. The icon on plain folders is a saguaro cactus, native to the Sonoran Desert.

<p>
  <img src="screenshots/menu.webp" width="32%" alt="The Omarchy menu">
  <img src="screenshots/boot-screen.webp" width="64%" alt="The boot screen">
</p>

Left: the Omarchy menu, sand coloured card with a sky border in a gradient. 
Right: the boot and disk-unlock screen, the Omarchy wordmark in five warm bands in the style of a terracotta mesa with saguaro cacti growing out of the letters. 

## What is Themed?

Everything Omarchy themes as standard, plus hand-tuned files for the Omarchy shell (bar, menus, notifications), btop, Helix, Obsidian, VS Code, Chromium and Brave, Claude Code and Pi, so those apps get the same sand page and sky panels instead of a generic conversion.

As with any Omarchy theme, a few apps need one step to activate the theme for the first time:

- Obsidian: Settings > Appearance > Themes > Manage, choose "Omarchy".
- Claude Code: run `omarchy-theme-set-claude --activate` once.
- Pi: run `omarchy-theme-set-pi --activate` once.
- Chromium or Brave: restart the browser.

## Optional extras

Omarchy themes an app by filling a template with the palette on every theme change, and it lets you add your own templates for apps it has not covered yet. This theme's `extra-templates/` folder holds two such templates, for GTK apps (such as the file manager) and for Zed.
Omarchy does not read that folder on its own, so each one takes a single paste: copy the template into Omarchy's user-templates folder, then link the file it produces to where the app looks (instructions are below). The custom folder icons work the same way but need a small script instead of a template. The Hermes terminal agent needs neither, just one line in its own settings file.

### Files and other GTK apps

Gives Files (Nautilus) and other GTK4 apps the sand page, sky sidebar and gold selection instead of GTK's default look. Paste this once:

```
mkdir -p ~/.config/omarchy/themed ~/.config/gtk-4.0
cp ~/.config/omarchy/themes/sunlit-sands/extra-templates/gtk.css.tpl ~/.config/omarchy/themed/
ln -sfn ~/.local/state/omarchy/current/theme/gtk.css ~/.config/gtk-4.0/gtk.css
omarchy theme refresh
```

Reopen Files to see it. The template follows whichever theme is active, so it keeps working if you switch themes. If you already had a `~/.config/gtk-4.0/gtk.css` of your own, this replaces it.

To undo: `rm ~/.config/omarchy/themed/gtk.css.tpl ~/.config/gtk-4.0/gtk.css`

### Zed

Gives Zed the same sand page, sky chrome and gold selection as the other editors. Paste this once, then pick "Omarchy" in Zed's theme picker (Ctrl+K then Ctrl+T):

```
cp ~/.config/omarchy/themes/sunlit-sands/extra-templates/zed.json.tpl ~/.config/omarchy/themed/
mkdir -p ~/.config/zed/themes
ln -sfn ~/.local/state/omarchy/current/theme/zed.json ~/.config/zed/themes/omarchy.json
omarchy theme refresh
```

Zed reloads it live and follows every theme change from then on. If Omarchy installed Zed for you, it also installed omazed, which keeps offering its own "Omazed" theme in the picker; the two do not interfere.

To undo: `rm ~/.config/omarchy/themed/zed.json.tpl ~/.config/zed/themes/omarchy.json` and pick another theme in Zed.

### Neovim file icons

Omarchy themes Neovim by itself, but the file icons in its explorer and pickers are coloured by mini.icons, and the colorscheme Omarchy uses (aether.nvim) does not set those nine icon colours, so they fall back to code colours: two pairs come out the same, green and grey icons take plain text colour, and purple icons show yellow. This one file maps them to the theme's own palette and follows every theme switch live:

```
cat > ~/.config/nvim/lua/plugins/omarchy-icons.lua <<'EOF'
return {
  {
    "aether",
    optional = true,
    opts = {
      on_highlights = function(hl, c)
        hl.MiniIconsRed = { fg = c.red }
        hl.MiniIconsOrange = { fg = c.orange }
        hl.MiniIconsYellow = { fg = c.yellow }
        hl.MiniIconsGreen = { fg = c.green }
        hl.MiniIconsCyan = { fg = c.cyan }
        hl.MiniIconsBlue = { fg = c.blue }
        hl.MiniIconsAzure = { fg = c.bright_blue }
        hl.MiniIconsPurple = { fg = c.magenta }
        hl.MiniIconsGrey = { fg = c.muted }
      end,
    },
  },
}
EOF
```

The file adds one option to the colorscheme Omarchy already loads and reads the colours by palette name, so it carries no values of its own and works whichever theme is active. A running Neovim picks it up straight away; otherwise it loads on the next start. A theme cannot ship this file itself, because Omarchy refuses every `.lua` from an installed theme.

To undo: `rm ~/.config/nvim/lua/plugins/omarchy-icons.lua`.

### Hermes Agent

Omarchy themes Hermes by itself, but Hermes draws its status bar and menus through a library that sends 256 colours unless told otherwise, so those two surfaces come out in greys and a yellow instead of the palette. One line in Hermes's settings file fixes it. Paste this once:

```
mkdir -p ~/.hermes
echo 'PROMPT_TOOLKIT_COLOR_DEPTH=DEPTH_24_BIT' >> ~/.hermes/.env
```

`PROMPT_TOOLKIT_COLOR_DEPTH` is an environment variable read by prompt_toolkit, the library Hermes uses for its input line, status bar and menus. `DEPTH_24_BIT` tells it to output the terminal's full 24-bit colour range instead of its 256-colour default. It changes nothing else about Hermes.

Restart Hermes to see it. The line is about Hermes, not this theme, so it keeps working whichever theme is active. If Hermes is not yet following Omarchy's themes at all, run `omarchy-theme-set-hermes --activate` once after Hermes has been started for the first time.

To undo: delete that line from `~/.hermes/.env`.

### Mesa folder icons

Folder icons drawn for this theme: terracotta mesas with a saguaro on the plain folder. The theme installs with Yaru-sage folders, which Omarchy already ships. This hook links the mesa set into place and selects it after every theme change. Paste this once:

```
mkdir -p ~/.config/omarchy/hooks/theme-set.d
cp ~/.config/omarchy/themes/sunlit-sands/extra-icons/link-theme-icons ~/.config/omarchy/hooks/theme-set.d/
chmod 755 ~/.config/omarchy/hooks/theme-set.d/link-theme-icons
omarchy theme refresh
```

The hook ships inside the theme's `extra-icons/` folder. It is generic: after every theme change it installs whatever icon sets the applied theme carries there, telling them apart by content: a desktop set (`index.theme`) is linked where GTK looks and selected; a VS Code set is linked into VS Code's extensions folder and chosen in its settings (reload the window after a theme change); a Zed set is linked into Zed's extensions and chosen once in its settings (restart Zed once after the first install; later switches apply on their own). Themes without a set are left as Omarchy set them.

To undo: `rm ~/.config/omarchy/hooks/theme-set.d/link-theme-icons ~/.local/share/icons/Sunlit-Sands` then `omarchy theme refresh`

## Credits and licence

The configuration files and templates are by Korrin-F under the MIT licence (see `LICENSE`). The artwork is by Korrin-F under Creative Commons Attribution-NonCommercial 4.0 (see `LICENSE-ARTWORK`): the six wallpapers, the folder icon set, the boot-screen logo and the screenshots. Credit Korrin-F when you use it; commercial use needs permission. The boot-screen logo is built on the Omarchy wordmark, copyright David Heinemeier Hansson, MIT licence.
