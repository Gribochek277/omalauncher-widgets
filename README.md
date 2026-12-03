> Sanitized mirror of Forgejo `serhii/omalauncher-widgets`. Source code is not published here.
>
> Commit texts: `commits/`. Need the code? Email: sergeyalpatov1@gmail.com
> Source: Forgejo `serhii/omalauncher-widgets` | Synced: 2026-12-03T12:32:02Z

---

# owl widgets

Widgets for the omalauncher home screen on an Android phone. Each widget is one
`.owl` file in a small declarative language. The launcher reads the files in
`~/.config/omalauncher/widgets` and shows them on the home pages.

These widgets run on Arch Linux ARM under proot. They talk to the phone's
Android system through the `omalauncher` command.

## Install

1. Copy the widget files into the launcher's widgets folder:

   ```sh
   cp widgets/*.owl ~/.config/omalauncher/widgets/
   ```

2. Copy the helper scripts (the inbox widget and the engines widget need them):

   ```sh
   install -m 755 helpers/* ~/.local/bin/
   ```

3. Put each widget on a page. Edit `~/.config/omalauncher/home/layout.toml`, or
   use the widget picker in the launcher.

4. Check the file and look at the preview image:

   ```sh
   owl-check ~/.config/omalauncher/widgets/20-alerts.owl
   ```

## The widgets

- The widget `inbox` in `00-inbox.owl` needs `obsidian-note`, python and tmux.
- The widget `alerts` in `20-alerts.owl` needs a network connection.
- The widget `linux apps` in `70-linux-apps.owl` needs python.
- The widget `engines` in `76-engines.owl` needs `llm-engines`, curl and jq.
- The widget `pi` in `77-pi.owl` needs curl.

### inbox — `00-inbox.owl` (v2.1, MIT)

Type a note's name and press enter. The note opens in the launcher, already
filled from the vault's template. A tap on a note below opens it the same way.
Nothing opens in Obsidian.

The helper `obsidian-note` reads the template and writes the note through the
granted phone folder. Grant the vault folder first. The widget shows a red line
when the folder is not granted.

### alerts — `20-alerts.owl` (v1.1, MIT)

The air-raid alert map of Ukraine from alerts.in.ua. Each oblast has the color
of its alert level. The phone's own position is on the map.

A tap sets an oblast by hand when Android's position data is bad. A tap also
refreshes the map. The automatic update can be off.

### linux apps — `70-linux-apps.owl` (v1.0, MIT)

The Linux apps with a window open. Each row has a cross to close that window,
and the tile has a close all button.

### engines — `76-engines.owl`

One row for each Strata engine. The dot and the word show the state: resting,
reading a prompt, or writing tokens. The row shows the model name, the tokens
per second, the drawn count, and the cap.

The probe is `helpers/llm-engines`. It sends two requests.

`/health` names the engine and its model.

`/metrics` reports the live numbers. These are the same requests that the
waybar scripts send.

`/metrics` needs the API key of that engine. The helper reads the key from
`$STRATA_API_KEY`, from `~/.config/omalauncher/strata-key`, or from a secret in
`~/.config/pi/config.json`. No key is in this repository.

The switch at the bottom turns the monitoring on and off. Live keeps the probe
in a loop. Paused stops the probe and keeps the last numbers on the screen.

### pi — `77-pi.owl`

A tap opens a terminal with pi on one model. The chips at the top set the
thinking level and open the last session again.

## Configuration

The widgets address the engines by their Tailscale names, `pop-os-1` and
`dell-workstation`. MagicDNS resolves these names. The resolver configuration
(`resolv.conf`) points at the Tailscale DNS server and has the search domain.

Change the engine addresses in two places:

- `helpers/llm-engines`, the variable `ENGINES`. Or set `$LLM_ENGINES`:
  `label|host:port|secretName`, with one entry for each engine.
- `widgets/77-pi.owl`, the sources `nx` and `dl`.

The model names in the `pi` widget come from the file
`~/.pi/agent/models.json`.

## License

MIT. See `LICENSE`.
