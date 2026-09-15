<html><head></head><body><h1>🔁 Conversion Matrix</h1>
<p>Every conversion OpenROM supports, in one place.</p>
<hr>
<h2>Disc Image Conversions</h2>

Input | Output | Tool | Notes
-- | -- | -- | --
ISO | CHD | chdman | createcd for PS1/Dreamcast, createdvd for PS2/GC
ISO | CSO | maxcso | PSP / PS2
ISO | ZSO | maxcso | PSP / PS2
ISO | ECM | ecm |  
ISO | XISO | extract-xiso | Xbox only
ISO | RVZ | nodtool | GameCube / Wii
BIN | CHD | chdman | Auto-generates CUE if missing
BIN | ECM | ecm |  
CUE | CHD | chdman | createcd
GDI | CHD | chdman | Dreamcast
IMG | CHD | chdman |  
CHD | ISO | chdman | extractdvd
CHD | BIN/CUE | chdman | extractcd
CSO | ISO | maxcso | --decompress
ZSO | ISO | maxcso | --decompress
ECM | ISO / BIN | unecm | Auto-detects output format
XISO | Files | extract-xiso | Extracts to folder
RVZ | ISO | nodtool | GameCube / Wii
WIA | ISO | nodtool | GameCube / Wii
WBFS | ISO | nodtool | Wii
GCZ | ISO | nodtool | GameCube / Wii


<hr>
<h2>Modded / Patched ISOs</h2>
<p>If your ISO has been modded and the platform detection fails, use <code>--force-platform</code>:</p>
<pre><code class="language-bash">openrom-core --input "modded_game.iso" --format CHD --force-platform PS2
</code></pre>
<p>Valid values: <code>PS1</code>, <code>PS2</code>, <code>PSP</code>, <code>GameCube</code>, <code>Wii</code>, <code>Xbox</code>, <code>Dreamcast</code>, <code>Saturn</code>, <code>Sega CD</code>, <code>PC-Engine CD</code>, <code>Neo Geo CD</code></p>
<hr>
<p>→ [[Format Guide]]
→ [[Your First Conversion]]
→ [[Patching Guide]]</p></body></html>