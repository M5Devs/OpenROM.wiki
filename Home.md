<html><head></head><body><h1>⬡ Welcome to OpenROM</h1>
<blockquote>
<p><em>"Stop fighting your tools. Start playing your games."</em></p>
</blockquote>
<hr>
<h2>What is OpenROM?</h2>
<p>OpenROM is a desktop app that converts ROM files between formats — no terminal, no googling command syntax, no headaches.</p>
<p>You drag a file in. You pick where you want it to go. You click Convert.</p>
<p>That's it.</p>
<hr>
<h2>Why does this exist?</h2>
<p>If you've ever tried to convert a PS1 BIN to CHD, you've probably been here:</p>
<pre><code>chdman createcd -i "game.cue" -o "game.chd"
</code></pre>
<p>And then you forgot the flags. Or the CUE was missing. Or you had 40 games to convert and wanted to cry.</p>
<p>OpenROM fixes all of that — batch processing, auto CUE generation, live progress, one click.</p>
<hr>
<h2>What can it convert?</h2>

You have | You want | OpenROM handles it
-- | -- | --
PS1 BIN/CUE | CHD | ✅
PS2 ISO | CHD or CSO | ✅
GameCube ISO | CHD | ✅
Xbox ISO | XISO | ✅
ECM file | ISO or BIN | ✅
CHD | back to ISO/BIN | ✅
CSO/ZSO | back to ISO | ✅


<p>Full matrix → [[Conversion Matrix]]</p>
<hr>
<h2>⚡ Quick Start (30 seconds)</h2>
<ol>
<li><a href="https://github.com/M5Devs/OpenROM/releases/latest">Download OpenROM</a> for your OS</li>
<li>Open it</li>
<li>Drag your ROM file into the DROP ZONE</li>
<li>Pick your output format on the right</li>
<li>Hit <strong>Convert</strong></li>
</ol>
<p>Done. No setup. No config. No command line.</p>
<hr>
<h2>Where to go next</h2>
<ul>
<li>New here? → [[Your First Conversion]]</li>
<li>Want to know which format to use? → [[Format Guide]]</li>
<li>Something broke? → [[Troubleshooting]]</li>
<li>Want to build from source? → [[Installation]]</li>
</ul></body></html># ⬡ Welcome to OpenROM

> *"Stop fighting your tools. Start playing your games."*

---

## What is OpenROM?

OpenROM is a desktop app that converts ROM files between formats — no terminal, no googling command syntax, no headaches.

You drag a file in. You pick where you want it to go. You click Convert.

That's it.

---

## Why does this exist?

If you've ever tried to convert a PS1 BIN to CHD, you've probably been here:

```
chdman createcd -i "game.cue" -o "game.chd"
```

And then you forgot the flags. Or the CUE was missing. Or you had 40 games to convert and wanted to cry.

OpenROM fixes all of that — batch processing, auto CUE generation, live progress, one click.

---

## What can it convert?

| You have | You want | OpenROM handles it |
|----------|----------|--------------------|
| PS1 BIN/CUE | CHD | ✅ |
| PS2 ISO | CHD or CSO | ✅ |
| GameCube ISO | CHD | ✅ |
| Xbox ISO | XISO | ✅ |
| ECM file | ISO or BIN | ✅ |
| CHD | back to ISO/BIN | ✅ |
| CSO/ZSO | back to ISO | ✅ |

Full matrix → [[Conversion Matrix]]

---

## ⚡ Quick Start (30 seconds)

1. [[Download OpenROM](https://github.com/M5Devs/OpenROM/releases/latest)] for your OS
2. Open it
3. Drag your ROM file into the DROP ZONE
4. Pick your output format on the right
5. Hit **Convert**

Done. No setup. No config. No command line.

---

## Where to go next

- New here? → [[Your First Conversion]]
- Want to know which format to use? → [[Format Guide]]
- Something broke? → [[Troubleshooting]]
- Want to build from source? → [[Installation]]