<html><head></head><body><h1>🩹 Patching Guide</h1>
<p>OpenROM includes a full ROM patcher supporting 9 patch formats — no extra tools needed.</p>
<hr>
<h2>Supported Patch Formats</h2>

Format | Systems | Notes
-- | -- | --
IPS | NES, SNES, GBA, most retro | Classic format
IPS32 | Large ROMs | IPS with 32-bit offsets
UPS | Universal |  
BPS | Universal | Beat patch format
PPF | PS1 / PS2 | Disc patch format
APS (GBA) | Game Boy Advance |  
APS (N64) | Nintendo 64 |  
EBP | EarthBound / SNES |  
DPS | DOS / PC |  
xdelta3 | Large ROMs, disc images | VCDIFF format


<p>OpenROM <strong>auto-detects</strong> the patch format from the file extension — no manual selection needed.</p>
<hr>
<h2>How to Patch (GUI)</h2>
<ol>
<li>Go to the <strong>Patcher</strong> tab</li>
<li>Drop your <strong>ROM file</strong> into the ROM zone</li>
<li>Drop your <strong>patch file</strong> (.ips, .bps, .xdelta, etc.) into the patch zone</li>
<li>Click <strong>Apply Patch</strong></li>
<li>Output file is saved next to your ROM</li>
</ol>
<hr>
<h2>How to Patch (CLI)</h2>
<pre><code class="language-bash"># Auto-detects patch format
openrom-core --patch "game.sfc" --patch-file "translation.ips"

# xdelta patch (large files like PS2 ISOs)
openrom-core --patch "game.iso" --patch-file "mod.xdelta"

# Force-apply even if checksum doesn't match
openrom-core --patch "game.sfc" --patch-file "hack.bps" --ignore-checksum
</code></pre>
<hr>
<h2>CRC32 Verification</h2>
<p>OpenROM verifies the ROM checksum before and after patching:</p>
<ul>
<li><strong>Before</strong> — confirms you have the correct ROM version for the patch</li>
<li><strong>After</strong> — confirms the patch applied correctly</li>
</ul>
<p>If the checksum doesn't match, OpenROM warns you before applying. You can force-apply with <code>--ignore-checksum</code> if you know what you're doing (e.g. patching an already-patched ROM).</p>
<hr>
<h2>Common Issues</h2>
<p><strong>"Checksum mismatch" warning</strong></p>
<p>Your ROM version doesn't match what the patch expects. Common causes:</p>
<ul>
<li>Wrong region (e.g. using a EUR ROM with a USA patch)</li>
<li>ROM is already patched</li>
<li>ROM has a copier header — use [[Header Removal]] first, then patch</li>
</ul>
<p><strong>xdelta patch fails</strong></p>
<p>Make sure the source ROM exactly matches what the patch was made for. xdelta patches are very sensitive to source file changes.</p>
<hr>
<h2>Where to Find Patches</h2>
<ul>
<li><a href="https://www.romhacking.net/">ROMhacking.net</a> — translations, bug fixes, hacks</li>
<li>GBAtemp — especially for DS/3DS translations</li>
</ul>
<hr>
<p>→ [[Conversion Matrix]]
→ [[Header Removal]]
→ [[Troubleshooting]]