<html><head></head><body><h1>🎮 Your First Conversion</h1>
<p>So you just opened OpenROM for the first time. Here's exactly what to do.</p>
<hr>
<h2>Step 1 — Drop your file</h2>
<p>Drag any ROM file into the <strong>DROP ZONE</strong> on the left side.</p>
<p>Or click the DROP ZONE to browse for a file manually.</p>
<blockquote>
<p>OpenROM accepts: <code>.iso</code>, <code>.bin</code>, <code>.cue</code>, <code>.chd</code>, <code>.cso</code>, <code>.zso</code>, <code>.ecm</code>, <code>.gdi</code>, <code>.img</code>, <code>.xiso</code></p>
</blockquote>
<p>The file appears in the <strong>Queue</strong> below the DROP ZONE.</p>
<hr>
<h2>Step 2 — Pick your output format</h2>
<p>On the right side under <strong>"CONVERT TO:"</strong>, you'll see the formats available for your file.</p>
<p>Not sure which to pick? Quick guide:</p>

Your goal | Pick this
-- | --
Save space, keep quality | CHD
PSP/PS2 on phone emulator | CSO
Tiny PS1 file | ECM
Play on Xbox emulator | XISO


<p>Full breakdown → [[Format Guide]]</p>
<hr>
<h2>Step 3 — Hit Convert</h2>
<p>Click the big red <strong>Convert</strong> button.</p>
<p>You'll see the live terminal log at the bottom start scrolling — that's OpenROM running the conversion in real time.</p>
<hr>
<h2>Step 4 — Where's my file?</h2>
<p>By default, the output file lands <strong>in the same folder as your original file</strong>.</p>
<p>So if your ROM was at:</p>
<pre><code>C:\ROMs\PS1\CoolGame.bin
</code></pre>
<p>Your CHD will be at:</p>
<pre><code>C:\ROMs\PS1\CoolGame.chd
</code></pre>
<hr>
<h2>What just happened under the hood?</h2>
<p>OpenROM called one of the bundled tools (<code>chdman</code>, <code>maxcso</code>, <code>ecm</code>, or <code>extract-xiso</code>) with the right flags for your conversion — so you didn't have to.</p>
<p>That's literally it. No magic, just convenience. 😄</p>
<hr>
<h2>Something went wrong?</h2>
<p>→ [[Troubleshooting]]</p></body></html>