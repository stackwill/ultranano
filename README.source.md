<!-- rpp:style -->
<style>
:root {
  --a: #197246;
  --b: #087b83;
}

:root[data-theme="dark"] {
  --a: #86d9a3;
  --b: #73cdd3;
}

.slice { padding: 17px 0 10px; }
.slice:has(.readme-hero) { padding: 34px 0 16px; }
.slice h2.gh { margin-bottom: 13px; }
.slice h2.gh::before { width: 2ch; background: linear-gradient(90deg, var(--a), var(--b)); }
.slice h2.gh::after { background: var(--rule); }

.readme-hero {
  padding-bottom: 24px;
  border-bottom: 1px solid var(--rule);
}

.readme-hero h1 {
  margin: 0 0 12px;
  color: var(--ink);
  font: 800 114px/.92 var(--font-display);
  letter-spacing: -.035em;
}

.readme-hero h1 span { color: var(--a); }
.readme-hero .pitch {
  margin: 0;
  color: var(--muted);
  font: 500 23px/1.35 var(--font-text);
  letter-spacing: -.015em;
  text-wrap: balance;
}

.slice .feature-list {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 10px 28px;
  margin: 0;
  padding: 0;
  list-style: none;
}

.slice .feature-list li {
  display: grid;
  grid-template-columns: 3.1em 1fr;
  column-gap: .65em;
  align-items: baseline;
  margin: 0;
}

.feature-symbol, .key-name { color: var(--a); font-family: var(--font-mono); font-weight: 600; }
.shortcut-columns { display: grid; grid-template-columns: 1fr 1fr; gap: 15px 28px; }
.slice .shortcut-heading { margin: 0 0 4px; color: var(--ink); font-size: 1em; }
.slice .shortcut-list { margin: 0; }
.shortcut-list div {
  display: grid;
  grid-template-columns: 9.5em 1fr;
  gap: 10px;
  padding: 5px 0;
  border-bottom: 1px solid var(--rule);
}

.shortcut-list dd { margin: 0; }
.key-name { font-size: .95em; }

@media (max-width: 500px) {
  .slice { padding: 14px 0 8px; }
  .slice:has(.readme-hero) { padding: 20px 0 13px; }
  .readme-hero { padding-bottom: 18px; }
  .readme-hero h1 { margin-bottom: 9px; font-size: 73px; }
  .readme-hero .pitch { max-width: 31ch; font-size: 20px; }
  .slice .feature-list, .shortcut-columns { grid-template-columns: 1fr; }
  .slice .feature-list { gap: 8px; }
  .shortcut-columns { gap: 16px; }
  .shortcut-list div { grid-template-columns: 7.75em 1fr; }
}
</style>
<!-- /rpp:style -->

<!-- rpp:slice id="hero" -->
<div class="readme-hero">
<h1>ultra<span>nano</span></h1>
<p class="pitch">A minimal terminal editor inspired by nano.</p>
</div>

<!-- rpp:live -->
[Install](#install) · [Usage](#usage) · [Demo](#demo) · [Keys](#keybindings) · [Uninstall](#uninstallation)
<!-- /rpp:live -->

<!-- rpp:slice id="install" anchor="install" -->
<h2 class="gh">Install</h2>
<p>The installer downloads the latest prebuilt binary and installs <span class="mono">un</span> in <span class="mono">~/.local/bin</span>. Ultranano runs on Linux (x86_64 and aarch64) with no runtime dependencies.</p>

<!-- rpp:live -->
```bash
curl -sSf https://raw.githubusercontent.com/stackwill/ultranano/refs/heads/main/install.sh | bash
```

[View the install script](install.sh)
<!-- /rpp:live -->

<!-- rpp:slice id="usage" anchor="usage" -->
<h2 class="gh">Usage</h2>
<p>Open an existing file or start a new one.</p>

<!-- rpp:live -->
```bash
un <filename>
```

Press <kbd>Ctrl</kbd>+<kbd>S</kbd> to save and <kbd>Ctrl</kbd>+<kbd>X</kbd> to exit.

- `-h`, `--help` show help
- `-V`, `--version` show version
- `--` treats the next argument as a filename even if it starts with `-`
<!-- /rpp:live -->

<!-- rpp:slice id="features" anchor="features" -->
<h2 class="gh">Features</h2>
<ul class="feature-list">
<li><span class="feature-symbol" aria-hidden="true">é</span><span>Unicode-aware cursor movement and editing</span></li>
<li><span class="feature-symbol" aria-hidden="true">&lt; &gt;</span><span>Horizontal scrolling with truncation markers</span></li>
<li><span class="feature-symbol" aria-hidden="true">^K ^U</span><span>Cut and paste whole lines</span></li>
<li><span class="feature-symbol" aria-hidden="true">^W</span><span>Find text with wrap-around search</span></li>
<li><span class="feature-symbol" aria-hidden="true">^H</span><span>Nano-style keybindings with inline help</span></li>
</ul>

<!-- rpp:slice id="demo" anchor="demo" -->
<h2 class="gh">Demo</h2>

<!-- rpp:live -->
<details>
<summary>Watch a file being edited in Ultranano</summary>

![Ultranano terminal demo made with VHS](https://vhs.charm.sh/vhs-4GvO2F0mv1ifSWrBoOidRz.gif)

</details>
<!-- /rpp:live -->

<!-- rpp:slice id="keybindings" anchor="keybindings" -->
<h2 class="gh">Keybindings</h2>
<div class="shortcut-columns">
<div>
<h3 class="shortcut-heading">Editor shortcuts</h3>
<dl class="shortcut-list">
<div><dt class="key-name">Ctrl+X</dt><dd>Exit editor</dd></div>
<div><dt class="key-name">Ctrl+S</dt><dd>Save or set filename</dd></div>
<div><dt class="key-name">Ctrl+W</dt><dd>Find text</dd></div>
<div><dt class="key-name">Ctrl+H</dt><dd>Cycle inline help</dd></div>
<div><dt class="key-name">Ctrl+K</dt><dd>Cut current line</dd></div>
<div><dt class="key-name">Ctrl+U</dt><dd>Paste cut line</dd></div>
</dl>
</div>
<div>
<h3 class="shortcut-heading">Movement and editing</h3>
<dl class="shortcut-list">
<div><dt class="key-name">Arrow keys</dt><dd>Move cursor</dd></div>
<div><dt class="key-name">PageUp / Down</dt><dd>Scroll page</dd></div>
<div><dt class="key-name">Home / End</dt><dd>Jump to start or end of line</dd></div>
<div><dt class="key-name">Enter</dt><dd>Insert newline</dd></div>
<div><dt class="key-name">Backspace</dt><dd>Delete before cursor</dd></div>
<div><dt class="key-name">Delete</dt><dd>Delete at cursor</dd></div>
<div><dt class="key-name">Tab</dt><dd>Insert tab character</dd></div>
</dl>
</div>
<div>
<h3 class="shortcut-heading">In prompts</h3>
<dl class="shortcut-list">
<div><dt class="key-name">Enter</dt><dd>Submit</dd></div>
<div><dt class="key-name">Esc</dt><dd>Cancel</dd></div>
</dl>
</div>
<div>
<h3 class="shortcut-heading">In help</h3>
<dl class="shortcut-list">
<div><dt class="key-name">Ctrl+H</dt><dd>Next help page</dd></div>
<div><dt class="key-name">Esc</dt><dd>Close help</dd></div>
</dl>
</div>
</div>

<!-- rpp:slice id="uninstall" anchor="uninstallation" -->
<h2 class="gh">Uninstallation</h2>

<!-- rpp:live -->
```bash
curl -sSf https://raw.githubusercontent.com/stackwill/ultranano/refs/heads/main/uninstall.sh | bash
```

[View the uninstall script](uninstall.sh)

Or remove the binary manually.

```bash
rm ~/.local/bin/un
```

[Original README banner](https://capsule-render.vercel.app/api?type=waving&color=gradient&height=200&section=header&text=ultranano&fontSize=80&fontAlignY=35&desc=minimal%20terminal%20text%20editor&descAlignY=55)
<!-- /rpp:live -->
