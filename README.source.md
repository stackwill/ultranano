<!-- rpp:style -->
<style>
:root { --a: #2ea043; --b: #d29922; --c: #4493f8; }

.slice h2.gh::before { background: linear-gradient(90deg, var(--a), var(--b)); }
.slice h2.gh::after { background: linear-gradient(90deg, var(--a), var(--b) 20%, var(--rule) 50%); }
.lead { color: var(--text); }
.lead mark { --c: var(--b); }
.lead code, .flags code { font: 500 14px/1 var(--font-mono); padding: 2px 6px; border-radius: 6px; background: var(--subtle); color: var(--ink); }

/* Keycap, used everywhere */
.k { display: inline-grid; place-items: center; min-width: 40px; height: 36px; padding: 0 9px; box-sizing: border-box;
     border: 1.5px solid var(--line-strong); border-bottom-width: 4px; border-radius: 8px;
     background: var(--ground); color: var(--ink); font: 700 15px/1 var(--font-mono); letter-spacing: -.02em; white-space: nowrap; }
.k.a { border-color: var(--a); color: var(--a); background: color-mix(in oklab, var(--a) 12%, var(--ground)); }
.k.b { border-color: var(--b); color: var(--b); background: color-mix(in oklab, var(--b) 12%, var(--ground)); }
.k.c { border-color: var(--c); color: var(--c); background: color-mix(in oklab, var(--c) 12%, var(--ground)); }

/* ---------- Hero ---------- */
.hero { position: relative; height: 300px; }
.hero__text { position: relative; z-index: 2; max-width: 420px; padding-top: 58px; }
.hero h1 { margin: 0 0 0 -.04em; color: var(--ink); font: 800 76px/.9 var(--font-mono); letter-spacing: -.07em; white-space: nowrap; }
.hero h1::after { content: ""; display: inline-block; width: .5em; height: .78em; margin-left: .08em; background: var(--a); vertical-align: -.06em; }
.hero p { margin: 22px 0 0; color: var(--ink); font: 500 23px/1.3 var(--font-text); letter-spacing: -.01em; }
.hero p mark { --c: var(--b); }
.hero__art { position: absolute; z-index: 1; right: 0; top: 14px; width: 352px; height: 272px; border-radius: 22px;
             background: color-mix(in oklab, var(--a) 20%, var(--ground)); }
.bar { position: absolute; left: 26px; right: 22px; top: 38px; display: grid; grid-template-columns: 1fr 1fr; gap: 22px 18px; }
.bar div { display: flex; align-items: center; gap: 12px; }
.bar .k { min-width: 58px; height: 50px; font-size: 21px; border-radius: 11px; border-bottom-width: 5px; }
.bar span { color: var(--ink); font: 600 15px/1.2 var(--font-text); white-space: nowrap; }
.k.ar { font: 700 19px/1 var(--font-text); }
.bar .tilt .k { rotate: -4deg; box-shadow: 0 14px 24px -12px rgba(0,0,0,.55); border-color: var(--a); background: var(--a); color: #fff; }

/* ---------- Flags ---------- */
.slice ul.flags { margin: 0; padding: 0; list-style: none; }
.slice ul.flags li { display: grid; grid-template-columns: 190px 1fr; align-items: center; margin: 0; padding: 9px 0; border-bottom: 1px solid var(--line); color: var(--text); font: 400 16px/1.4 var(--font-text); }
.slice ul.flags li:last-child { border-bottom: 0; }

/* ---------- Features: labelled by their key ---------- */
.slice .rows { display: grid; grid-template-columns: 1fr 1fr; gap: 22px 32px; margin: 0; padding: 0; list-style: none; }
.slice .rows li { display: grid; grid-template-columns: 78px 1fr; gap: 14px; margin: 0; align-items: center; }
.rows .keys { display: flex; gap: 4px; }
.rows .keys .k { min-width: 36px; padding: 0 6px; font-size: 14px; }
.rows b { display: block; color: var(--ink); font: 600 16px/1.35 var(--font-text); }

/* ---------- Keybindings ---------- */
.kb { display: grid; grid-template-columns: 1fr 1fr; gap: 0 36px; }
.kb div, .kb2 div { display: flex; align-items: center; gap: 14px; padding: 7px 0; border-bottom: 1px solid var(--line); color: var(--text); font: 400 16px/1.3 var(--font-text); }
.kb .k, .kb2 .k { min-width: 104px; }
.sub { margin: 0; padding: 30px 0 8px; color: var(--muted); font: 600 14px/1 var(--font-mono); }
.kb2 { display: grid; grid-template-columns: 1fr 1fr; gap: 0 36px; }
.kbpair { display: grid; grid-template-columns: 1fr 1fr; gap: 0 36px; }
.kbpair .kb2 { grid-template-columns: 1fr; }

/* ---------- Footer ---------- */
.end { display: flex; align-items: center; justify-content: space-between; min-height: 90px; border-top: 1px solid var(--rule); }
.end p { margin: 0; color: var(--ink); font: 800 32px/1 var(--font-mono); letter-spacing: -.07em; }
.end p::after { content: ""; display: inline-block; width: .5em; height: .78em; margin-left: .08em; background: var(--a); vertical-align: -.06em; }
.end .row { display: flex; gap: 8px; align-items: center; color: var(--muted); font: 500 14px/1 var(--font-text); }

/* ---------- Phones ---------- */
@media (max-width: 500px) {
  .hero { height: auto; padding-bottom: 300px; }
  .hero__text { padding-top: 18px; max-width: none; }
  .hero h1 { font-size: 15vw; }
  .hero p { font-size: 22px; }
  .hero__art { top: auto; bottom: 0; left: 0; right: 0; width: auto; height: 272px; }
  .bar { left: 22px; right: 22px; top: 30px; gap: 22px 12px; }
  .bar .k { min-width: 54px; }
  .bar span { font-size: 17px; }
  .lead code, .flags code { font-size: 16px; }
  .slice ul.flags li { grid-template-columns: 1fr; gap: 6px; font-size: 18px; }
  .slice .rows { grid-template-columns: 1fr; gap: 18px; }
  .rows b { font-size: 18.75px; }
  .rows .keys .k { font-size: 16px; }
  .kb, .kb2, .kbpair { grid-template-columns: 1fr; }
  .kb div, .kb2 div { font-size: 18px; }
  .k { font-size: 16px; }
  .sub { font-size: 16px; }
  .end p { font-size: 28px; }
  .end .row span { display: none; }
}
</style>
<!-- /rpp:style -->

<!-- rpp:slice id="hero" -->
<div class="hero">
<div class="hero__text">
<h1>ultranano</h1>
<p>An incredibly minimal terminal text editor, inspired by nano.<br>You have never tried one <mark>this light</mark> before.</p>
</div>
<div class="hero__art" aria-hidden="true">
<div class="bar">
<div class="tilt"><i class="k">^X</i><span>Exit</span></div>
<div><i class="k b">^S</i><span>Save as</span></div>
<div><i class="k c">^W</i><span>Find</span></div>
<div><i class="k a">^K</i><span>Cut line</span></div>
<div><i class="k a">^U</i><span>Paste line</span></div>
<div><i class="k b">^H</i><span>Help</span></div>
</div>
</div>
</div>

<!-- rpp:live -->
**[Install](#install)** · [Usage](#usage) · [Features](#features) · [Keybindings](#keybindings) · [Uninstall](#uninstall)

![Made with VHS](https://vhs.charm.sh/vhs-4GvO2F0mv1ifSWrBoOidRz.gif)
<!-- /rpp:live -->

<!-- rpp:slice id="install" anchor="install" -->
<h2 class="gh">Install</h2>
<p class="lead">Downloads the latest pre-built binary and installs <code>un</code> to <code>~/.local/bin</code>. Linux only (x86_64 and aarch64). <mark>No dependencies required.</mark></p>

<!-- rpp:live -->
```bash
curl -sSf https://raw.githubusercontent.com/stackwill/ultranano/refs/heads/main/install.sh | bash
```
<!-- /rpp:live -->

<!-- rpp:slice id="usage" anchor="usage" -->
<h2 class="gh">Usage</h2>
<p class="lead">Open a file with <code>un</code>:</p>

<!-- rpp:live -->
```bash
un <filename>
```
<!-- /rpp:live -->

<!-- rpp:slice id="flags" -->
<ul class="flags">
<li><span><code>-h</code> <code>--help</code></span><span>Show help</span></li>
<li><span><code>-V</code> <code>--version</code></span><span>Show version</span></li>
<li><span><code>--</code></span><span>Treat the next argument as a filename even if it starts with <code>-</code></span></li>
</ul>

<!-- rpp:slice id="features" anchor="features" -->
<h2 class="gh">Features</h2>
<ul class="rows">
<li><span class="keys"><i class="k c ar">←</i><i class="k c ar">→</i></span><b>Unicode-aware cursor movement and editing</b></li>
<li><span class="keys"><i class="k b">End</i></span><b>Horizontal scrolling with visible truncation markers</b></li>
<li><span class="keys"><i class="k a">^K</i><i class="k a">^U</i></span><b>Cut and paste whole lines</b></li>
<li><span class="keys"><i class="k c">^W</i></span><b>Search with wrap-around</b></li>
<li><span class="keys"><i class="k">^X</i></span><b>Nano-style keybindings</b></li>
</ul>

<!-- rpp:slice id="keys" anchor="keybindings" -->
<h2 class="gh">Keybindings</h2>
<div class="kb">
<div><i class="k">Ctrl+X</i>Exit editor</div>
<div><i class="k">Arrow keys</i>Move cursor</div>
<div><i class="k b">Ctrl+S</i>Save as (set filename)</div>
<div><i class="k">PageUp/Down</i>Scroll page</div>
<div><i class="k c">Ctrl+W</i>Find text</div>
<div><i class="k">Home/End</i>Jump to start/end of line</div>
<div><i class="k b">Ctrl+H</i>Cycle inline help</div>
<div><i class="k">Enter</i>Insert newline</div>
<div><i class="k a">Ctrl+K</i>Cut current line</div>
<div><i class="k">Backspace</i>Delete character before cursor</div>
<div><i class="k a">Ctrl+U</i>Paste cut line</div>
<div><i class="k">Delete</i>Delete character at cursor</div>
<div><i class="k">Tab</i>Insert tab character</div>
</div>
<div class="kbpair">
<div><p class="sub">In prompts</p><div class="kb2"><div><i class="k">Enter</i>Submit</div><div><i class="k">Esc</i>Cancel</div></div></div>
<div><p class="sub">In help</p><div class="kb2"><div><i class="k b">Ctrl+H</i>Next help page</div><div><i class="k">Esc</i>Close help</div></div></div>
</div>

<!-- rpp:slice id="uninstall" anchor="uninstall" -->
<h2 class="gh">Uninstallation</h2>

<!-- rpp:live -->
```bash
curl -sSf https://raw.githubusercontent.com/stackwill/ultranano/refs/heads/main/uninstall.sh | bash
```

Or manually: `rm ~/.local/bin/un`
<!-- /rpp:live -->

<!-- rpp:slice id="end" -->
<div class="end"><p>ultranano</p><div class="row"><span>quit any time with</span><i class="k">^X</i></div></div>
