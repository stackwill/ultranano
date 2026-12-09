<!-- rpp:slice id="hero" -->
<style>
.un-hero {
  --signal: light-dark(#ac2824, #ff847a);
  padding: 14px 0 4px;
  color: var(--ink);
}
.un-kicker {
  display: flex;
  align-items: center;
  gap: 13px;
  margin: 0 0 21px;
  color: var(--signal);
  font: 700 16px/1.25 "Monaspace Neon", monospace;
}
.un-kicker::after {
  content: "";
  flex: 1;
  border-top: 1px solid var(--line);
}
.un-wordmark {
  display: flex;
  align-items: baseline;
  gap: .13em;
  margin: 0;
  font: 900 clamp(53px, 15.5vw, 130px)/.94 "Hubot Sans", sans-serif;
  font-stretch: 115%;
  letter-spacing: -.055em;
}
.un-cursor {
  width: .095em;
  height: .61em;
  background: var(--signal);
  flex: none;
}
.un-pitch {
  margin: 17px 0 0;
  color: var(--text);
  font: 500 clamp(19px, 3.1vw, 26px)/1.3 "Mona Sans", sans-serif;
  letter-spacing: -.025em;
}
@media (max-width: 500px) {
  .un-hero { padding-top: 6px; }
  .un-kicker { margin-bottom: 15px; }
  .un-pitch { margin-top: 13px; }
}
</style>

<div class="un-hero">
  <p class="un-kicker" aria-hidden="true">$ un</p>
  <h1 class="un-wordmark">ultranano<span class="un-cursor" aria-hidden="true"></span></h1>
  <p class="un-pitch">A minimal terminal text editor inspired&nbsp;by&nbsp;nano.</p>
</div>

<!-- rpp:live -->
## Install

```bash
curl -sSf https://raw.githubusercontent.com/stackwill/ultranano/refs/heads/main/install.sh | bash
```

The installer downloads the latest prebuilt binary and installs `un` to `~/.local/bin`. Prebuilt binaries run on Linux (x86_64 and aarch64) without additional runtime dependencies.


## Demo

![ultranano terminal demo, recorded with VHS](https://vhs.charm.sh/vhs-4GvO2F0mv1ifSWrBoOidRz.gif)
<!-- /rpp:live -->

<!-- rpp:slice id="features" -->
<style>
.un-features {
  --signal: light-dark(#ac2824, #ff847a);
}
.slice .un-features h2 {
  border: 0;
  padding: 0;
  margin: 0 0 16px;
  color: var(--signal);
  font: 700 14px/1.3 "Monaspace Neon", monospace;
  letter-spacing: .055em;
  text-transform: uppercase;
}
.un-feature-list {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  margin: 0;
  border-top: 1px solid var(--line);
}
.un-feature-list > div {
  padding: 16px 20px 0 0;
}
.un-feature-list dt {
  color: var(--ink);
  font: 750 29px/1.1 "Hubot Sans", sans-serif;
  letter-spacing: -.025em;
}
.un-feature-list dd {
  margin: 8px 0 0;
  color: var(--text);
  font: 450 16px/1.45 "Mona Sans", sans-serif;
}
@media (max-width: 500px) {
  .un-feature-list { grid-template-columns: 1fr; }
  .un-feature-list > div { padding: 13px 0; }
  .un-feature-list > div + div { border-top: 1px solid var(--line); }
  .un-feature-list > div:last-child { padding-bottom: 0; }
  .un-feature-list dt { font-size: 24px; }
  .un-feature-list dd { margin-top: 4px; }
}
</style>

<div class="un-features">
  <h2>Features</h2>
  <dl class="un-feature-list">
    <div>
      <dt>Edit</dt>
      <dd>Unicode-aware editing, line cut and paste, and nano-style keybindings.</dd>
    </div>
    <div>
      <dt>Navigate</dt>
      <dd>Unicode-aware cursor movement and horizontal scrolling with truncation markers.</dd>
    </div>
    <div>
      <dt>Find</dt>
      <dd>Search wraps around the file.</dd>
    </div>
  </dl>
</div>

<!-- rpp:live -->
## Usage

```bash
un <filename>
```

### Options

- `-h`, `--help` show help
- `-V`, `--version` show version
- `--` ends option parsing so you can open a filename that starts with `-`

## Keybindings

| Key | Action |
|-----|--------|
| Ctrl+X | Exit editor |
| Ctrl+S | Save or set a filename |
| Ctrl+W | Find text |
| Ctrl+H | Cycle inline help |
| Ctrl+K | Cut current line |
| Ctrl+U | Paste cut line |
| Arrow keys | Move cursor |
| PageUp/Down | Scroll page |
| Home/End | Jump to start/end of line |
| Enter | Insert newline |
| Backspace | Delete character before cursor |
| Delete | Delete character at cursor |
| Tab | Insert tab character |

### In prompts

| Key | Action |
|-----|--------|
| Enter | Submit |
| Esc | Cancel |

### In help

| Key | Action |
|-----|--------|
| Ctrl+H | Next help page |
| Esc | Close help |

## Uninstallation

```bash
curl -sSf https://raw.githubusercontent.com/stackwill/ultranano/refs/heads/main/uninstall.sh | bash
```

To remove the binary manually, run `rm ~/.local/bin/un`.

## Credits

The terminal demo was recorded with [VHS](https://github.com/charmbracelet/vhs). The [original README](README.backup.md) preserves the previous artwork and documentation.
<!-- /rpp:live -->
