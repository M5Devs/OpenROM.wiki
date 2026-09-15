<html><head></head><body><h1>🧹 Header Removal</h1>
<p>Some old ROMs have <strong>copier headers</strong> — extra bytes added by hardware copiers in the 90s. These headers can cause emulators to reject the ROM or behave incorrectly.</p>
<hr>
<h2>Supported Systems</h2>

System | Header Type | Size
-- | -- | --
NES | iNES header | 16 bytes
SNES | SMC/SWC/FIG copier header | 512 bytes
Game Boy (GB) | Copier header | 512 bytes
Game Boy Color (GBC) | Copier header | 512 bytes


<hr>
<h2>How to Remove Headers (GUI)</h2>
<ol>
<li>Go to the <strong>Utilities</strong> tab</li>
<li>Select <strong>Header Removal</strong></li>
<li>Drop your ROM file</li>
<li>OpenROM detects the header type automatically</li>
<li>Click <strong>Remove Header</strong></li>
</ol>
<p>OpenROM shows a <strong>confidence rating</strong> before removal:</p>
<ul>
<li>✅ <strong>Certain</strong> — header detected with high confidence</li>
<li>⚠️ <strong>Likely</strong> — header pattern matches but verify first</li>
</ul>
<hr>
<h2>How to Remove Headers (CLI)</h2>
<pre><code class="language-bash"># Auto-detects header type
openrom-core --remove-header "game.smc"

# Specify output file
openrom-core --remove-header "game.smc" --output "game_clean.sfc"
</code></pre>
<hr>
<h2>Backup</h2>
<p>OpenROM <strong>always creates a backup</strong> before removing a header:</p>
<pre><code>game.smc        ← original (unchanged)
game.smc.bak    ← backup
game_clean.sfc  ← output without header
</code></pre>
<p>The original file is never modified.</p>
<hr>
<h2>Do I Need to Remove Headers?</h2>
<p>Most modern emulators handle headered ROMs fine. You need header removal when:</p>
<ul>
<li>A ROM patch requires a headerless ROM (most patches do)</li>
<li>Your emulator rejects the ROM</li>
<li>You want to verify the ROM against No-Intro database (which uses headerless ROMs)</li>
</ul>
<p><strong>Rule of thumb:</strong> if you're about to apply a patch, remove the header first.</p>
<hr>
<p>→ [[Patching Guide]]
→ [[Troubleshooting]]</p></body></html>