<html><head></head><body><h1>📼 Format Guide</h1>
<p>Not all ROM formats are created equal. Here's everything you need to know about each one — and which to use for your situation.</p>
<hr>
<h2>CHD — The King 👑</h2>
<p><strong>What is it?</strong>
CHD (Compressed Hunks of Data) is MAME's compression format. It's lossless, meaning your game data is 100% intact — just smaller.</p>
<p><strong>Why use it?</strong></p>
<ul>
<li>Typically 30–50% smaller than the original ISO</li>
<li>Supported by most modern emulators (PCSX2, Dolphin, PPSSPP, RetroArch)</li>
<li>Single file — no more BIN + CUE juggling</li>
</ul>
<p><strong>Best for:</strong> PS1, PS2, GameCube, Dreamcast</p>
<p><strong>Can I convert back?</strong>
Yes. CHD → ISO/BIN is fully supported.</p>
<hr>
<h2>CSO / ZSO — The Mobile Pick 📱</h2>
<p><strong>What is it?</strong>
CSO (Compressed ISO) was made for PSP games. ZSO is a newer variant with better compression.</p>
<p><strong>Why use it?</strong></p>
<ul>
<li>Smaller than CHD for PSP games specifically</li>
<li>Works directly on PPSSPP without extraction</li>
</ul>
<p><strong>Best for:</strong> PSP games on mobile emulators</p>
<p><strong>Can I convert back?</strong>
Yes. CSO/ZSO → ISO works fine.</p>
<hr>
<h2>ECM — The Old School One 🕹️</h2>
<p><strong>What is it?</strong>
ECM (Error Code Modeler) strips redundant error correction data from PS1 discs to save space.</p>
<p><strong>Why use it?</strong></p>
<ul>
<li>Very small file size for PS1 games</li>
<li>Was popular before CHD became mainstream</li>
</ul>
<p><strong>Honestly?</strong>
CHD is better in 2026. ECM is mostly useful if you're sharing files where CHD isn't supported.</p>
<p><strong>Best for:</strong> PS1 games (legacy use)</p>
<p><strong>Can I convert back?</strong>
Yes. ECM → ISO/BIN auto-detected by OpenROM.</p>
<hr>
<h2>XISO — The Xbox One 🎮</h2>
<p><strong>What is it?</strong>
XISO is the native Xbox disc format, stripped of the dead zone padding that Microsoft added to original discs.</p>
<p><strong>Why use it?</strong></p>
<ul>
<li>Much smaller than raw Xbox ISOs (sometimes 30–40% smaller)</li>
<li>Required by most Xbox emulators (Xemu)</li>
</ul>
<p><strong>Best for:</strong> Original Xbox games</p>
<p><strong>Can I convert back?</strong>
Yes. XISO → ISO supported.</p>
<hr>
<h2>Which format should I use?</h2>
<pre><code>What console is it?
│
├── PS1 ──────────────────→ CHD (or ECM if size is critical)
├── PS2 ──────────────────→ CHD
├── PSP ──────────────────→ CSO (mobile) or CHD (desktop)
├── GameCube / Wii ───────→ CHD
├── Dreamcast ────────────→ CHD
└── Original Xbox ────────→ XISO
</code></pre>
<hr>
<h2>Size comparison (rough estimates)</h2>

Format | Relative Size | Notes
-- | -- | --
Original ISO | 100% | Baseline
CHD | ~50–70% | Lossless
CSO | ~50–65% | Lossy-ish for PSP
ECM | ~60–80% | PS1 only
XISO | ~60–70% | Xbox only


<hr>
<p>→ [[Your First Conversion]]
→ [[Conversion Matrix]]</p></body></html>