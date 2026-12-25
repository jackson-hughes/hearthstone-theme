# Hearthstone × Gruvbox

A dark theme for the ChatGPT and Codex desktop app. It pairs Hearthstone’s
warm charcoal background and orange accent with the Gruvbox preset. The
lighter foreground (`#E8E7E1`) makes long stretches of prose easier to read.

## Installation

1. Open **Settings → Appearance** in the desktop app and switch to dark mode
   if your system is using a light appearance.
2. Copy the full line from [hearthstone.txt](./hearthstone.txt), including
   the `codex-theme-v1:` prefix.
3. Click the import icon beside **Theme**, paste the line and confirm.
4. To match the tested setup, set **High contrast mode** to **Off** and
   leave **Translucent sidebar** off under **Advanced**.

The import uses system fonts. It sets the theme contrast to `65`, which is
separate from the **High contrast mode** setting.

## Syntax highlighting

The import selects Gruvbox. In testing, switching presets made little visible
difference to TypeScript, Terraform and YAML blocks in chat. Removed lines in
Markdown diffs appeared redder with Gruvbox. Chat code blocks may differ from
the [VS Code theme](../vscode/).
