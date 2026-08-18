<html><head></head><body><h1>🔁 Conversion Matrix</h1>
<p>Every conversion OpenROM supports, in one place.</p>
<hr>
<h2>Full Table</h2>

Input | Output | Tool | Notes
-- | -- | -- | --
ISO | CHD | chdman | createdvd
ISO | CSO | maxcso | —
ISO | ECM | ecm | —
ISO | XISO | extract-xiso | Xbox only
BIN | CHD | chdman | Auto-generates CUE if missing
BIN | ECM | ecm | —
CUE | CHD | chdman | createcd
GDI | CHD | chdman | Dreamcast
IMG | CHD | chdman | createdvd
CHD | ISO | chdman | extractdvd
CHD | BIN/CUE | chdman | extractcd
CSO | ISO | maxcso | --decompress
ZSO | ISO | maxcso | --decompress
ECM | ISO / BIN | unecm | Auto-detects output format
XISO | ISO | extract-xiso | -x flag


<p>All tools are bundled inside OpenROM — nothing to install separately.</p>

---

## BIN ↔ ISO — Read this first

If you want to go from BIN to ISO or back, don't do it directly.
Use CHD as the middle step:

BIN/CUE → CHD:  chdman createcd -i game.cue -o game.chd
CHD → ISO:      chdman extractdvd -i game.chd -o game.iso
CHD → BIN/CUE:  chdman extractcd -i game.chd -o game.cue

OpenROM handles all three in one click — no terminal needed.

<hr>
<p>→ [[Format Guide]]
→ [[Your First Conversion]]</p></body></html>