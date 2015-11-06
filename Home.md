<p style="text-align: justify;">The following describes not only the different fault blocks of the FIU but also their setup parameters.</p>
<p style="text-align: justify;">At the moment the FIU contains these signal modifications:</p>

<ul>
	<li><a href="http://opensource.kuefen.de/systemvalidierung/fehleraufschaltung/beschreibung-der-fehlerbloecke/#freeze">Freeze</a></li>
	<li><a href="http://opensource.kuefen.de/systemvalidierung/fehleraufschaltung/beschreibung-der-fehlerbloecke/#fixed">FixedValue</a></li>
	<li><a href="http://opensource.kuefen.de/systemvalidierung/fehleraufschaltung/beschreibung-der-fehlerbloecke/#delay">Delay</a></li>
	<li><a href="http://opensource.kuefen.de/systemvalidierung/fehleraufschaltung/beschreibung-der-fehlerbloecke/#offset">Offset</a></li>
	<li><a href="http://opensource.kuefen.de/systemvalidierung/fehleraufschaltung/beschreibung-der-fehlerbloecke/#drift">Drift</a></li>
	<li><a href="http://opensource.kuefen.de/systemvalidierung/fehleraufschaltung/beschreibung-der-fehlerbloecke/#slewrate">SlewRate</a></li>
	<li><a href="http://opensource.kuefen.de/systemvalidierung/fehleraufschaltung/beschreibung-der-fehlerbloecke/#noise">Noise</a></li>
	<li><a href="http://opensource.kuefen.de/systemvalidierung/fehleraufschaltung/beschreibung-der-fehlerbloecke/#negate">Negate</a></li>
</ul>

<hr />

&nbsp;
<p style="text-align: justify;"><strong><a href="http://opensource.kuefen.de/wp-content/uploads/2015/10/freeze.png"><img class="wp-image-181 alignright" src="http://opensource.kuefen.de/wp-content/uploads/2015/10/freeze.png" alt="freeze" width="200" height="140" /></a></strong><strong>[wpanchor id="freeze"]Freeze</strong> The Freeze fault block does not let the signal through but instead constantly repeats the last value the signal had before the block got enabled.</p>
<p style="text-align: justify;">setup parameters:</p>

<ul style="text-align: justify;">
	<li>Enable: activates the block</li>
</ul>
<p style="text-align: justify;">mathematical description:</p>
<p style="text-align: justify;">[latex size=0 color=000000 background=ffffff]\displaystyle \tilde{sig}(t) = sig(T_{freeze})[/latex]  for [latex size=0 color=000000 background=ffffff]\displaystyle t&gt;T_{freeze}[/latex]</p>
<p style="text-align: justify;"><strong><a href="http://opensource.kuefen.de/wp-content/uploads/2015/10/fixedvalue1.png"><img class="wp-image-197 alignright" src="http://opensource.kuefen.de/wp-content/uploads/2015/10/fixedvalue1.png" alt="fixedvalue" width="200" height="140" /></a>[wpanchor id="fixed"]FixedValue</strong> This block is similar to the Freeze-block but instead of repeating the last signal value, the user can set the constant value freely.</p>
<p style="text-align: justify;">setup parameters:</p>

<ul style="text-align: justify;">
	<li>Enable: activates the block</li>
	<li>Value: constant value the signal shall represent</li>
</ul>
<p style="text-align: justify;">mathematical description:</p>
<p style="text-align: justify;">[latex size=0 color=000000 background=ffffff]\displaystyle \tilde{sig}(t) = X_{fix}[/latex]</p>
<p style="text-align: justify;"><strong><a href="http://opensource.kuefen.de/wp-content/uploads/2015/10/delay.png"><img class="wp-image-185 alignright" src="http://opensource.kuefen.de/wp-content/uploads/2015/10/delay.png" alt="delay" width="200" height="140" /></a>[wpanchor id="delay"]Delay</strong> In this block the signal gets delayed.</p>
<p style="text-align: justify;">setup parameters:</p>

<ul style="text-align: justify;">
	<li style="text-align: justify;">Enable: activates the block</li>
	<li style="text-align: justify;">Delay: time (in seconds) by which the signal gets delayed</li>
</ul>
<p style="text-align: justify;">mathematical description:</p>
<p style="text-align: justify;">[latex size=0 color=000000 background=ffffff]\displaystyle \tilde{sig}(t) = sig(t - T_{delay})[/latex]</p>
<p style="text-align: justify;"><strong><a href="http://opensource.kuefen.de/wp-content/uploads/2015/10/offset.png"><img class="wp-image-183 alignright" src="http://opensource.kuefen.de/wp-content/uploads/2015/10/offset.png" alt="offset" width="200" height="140" /></a>[wpanchor id="offset"]Offset</strong> The Offset block adds an offset to the signal.</p>
<p style="text-align: justify;">setup parameters:</p>

<ul style="text-align: justify;">
	<li>Enable: activates the block</li>
	<li>Value: offset value</li>
</ul>
<p style="text-align: justify;">mathematical description:</p>
<p style="text-align: justify;">[latex size=0 color=000000 background=ffffff]\displaystyle \tilde{sig}(t) = sig(t)+X_{offset}[/latex]</p>
<p style="text-align: justify;"><strong><a href="http://opensource.kuefen.de/wp-content/uploads/2015/10/drift.png"><img class="wp-image-180 alignright" src="http://opensource.kuefen.de/wp-content/uploads/2015/10/drift.png" alt="drift" width="200" height="140" /></a>[wpanchor id="drift"]Drift</strong> This block provides a constantly rising offset ("drift") and adds it to the signal until it reached its maximum variance.</p>
<p style="text-align: justify;">setup parameters:</p>

<ul style="text-align: justify;">
	<li>Enable: activates the block</li>
	<li>Value: maximum offset value</li>
	<li>Time: defines the needed time until the maximum offset is reached</li>
</ul>
<p style="text-align: justify;">mathematical description:</p>
<p style="text-align: justify;">[latex size=0 color=000000 background=ffffff]\displaystyle \tilde{sig}(t) = sig(t)[/latex]  for [latex size=0 color=000000 background=ffffff]\displaystyle t&lt;T_{0}[/latex]</p>
<p style="text-align: justify;">[latex size=0 color=000000 background=ffffff]\displaystyle \tilde{sig}(t) = sig(t)+X_{drift}*\frac{t-T_{0}}{T_{drift}}[/latex]  for [latex size=0 color=000000 background=ffffff]\displaystyle T_{0}{\leq}t&lt;T_{0}+T_{drift}[/latex]</p>
<p style="text-align: justify;">[latex size=0 color=000000 background=ffffff]\displaystyle \tilde{sig}(t) = sig(t)+X_{drift}[/latex]  for [latex size=0 color=000000 background=ffffff]\displaystyle t{\geq}T_{0}+T_{drift}[/latex]</p>
<p style="text-align: justify;"><strong><a href="http://opensource.kuefen.de/wp-content/uploads/2015/10/slewrate.png"><img class="wp-image-184 alignright" src="http://opensource.kuefen.de/wp-content/uploads/2015/10/slewrate.png" alt="slewrate" width="200" height="140" /></a>[wpanchor id="slewrate"]SlewRate</strong> In this block the dynamic of the signal can be modified. This can be realised by setting a maximum/minimum slope for the signal. So everytime the signal is actually rising or falling more/less than the defined slope, the new signal will only folloew with the desired value.</p>
<p style="text-align: justify;">setup parameters:</p>

<ul style="text-align: justify;">
	<li>Enable: activates the block</li>
	<li>MaxSlewrate: defines maximum slope and at the same time minimum slope (with -MaxSlewrate)</li>
</ul>
<p style="text-align: justify;">mathematical description:</p>
<p style="text-align: justify;">[latex size=0 color=000000 background=ffffff]\displaystyle \tilde{sig}(t_{n}) = sig(t_{n})[/latex]    for [latex size=0 color=000000 background=ffffff]\displaystyle -X_{-} \leq \tilde{sig}(t_{n-1}) - sig(t_{n}) \leq X_{+}[/latex]</p>
<p style="text-align: justify;">[latex size=0 color=000000 background=ffffff]\displaystyle \tilde{sig}(t_{n}) = \tilde{sig}(t_{n-1}) + X_{+}[/latex]    for [latex size=0 color=000000 background=ffffff]\displaystyle sig(t_{n}) \geq \tilde{sig}(t_{n-1})[/latex]</p>
<p style="text-align: justify;">[latex size=0 color=000000 background=ffffff]\displaystyle \tilde{sig}(t_{n}) = \tilde{sig}(t_{n-1}) - X_{-}[/latex]    for [latex size=0 color=000000 background=ffffff]\displaystyle sig(t_{n}) &lt; \tilde{sig}(t_{n-1})[/latex]</p>
<p style="text-align: justify;"><strong><a href="http://opensource.kuefen.de/wp-content/uploads/2015/10/noise.png"><img class="wp-image-182 alignright" src="http://opensource.kuefen.de/wp-content/uploads/2015/10/noise.png" alt="noise" width="200" height="140" /></a>[wpanchor id="noise"]Noise</strong> This block uses a pre-defined lookup-table to add a reproducable noise pattern to the signal.</p>
<p style="text-align: justify;">setup parameters:</p>

<ul style="text-align: justify;">
	<li>Enable: activates the block</li>
	<li>Amplitude: multiplies this value to the pattern</li>
	<li>Pattern: defines the step size in which the lookup-table will be gone through; allows different patterns</li>
</ul>
<p style="text-align: justify;">mathematical description:</p>
<p style="text-align: justify;">[latex size=0 color=000000 background=ffffff]\displaystyle \tilde{sig} = sig(t)+f_{noise}(t)[/latex]</p>
<p style="text-align: justify;"><strong><a href="http://opensource.kuefen.de/wp-content/uploads/2015/10/negate.png"><img class="wp-image-195 alignright" src="http://opensource.kuefen.de/wp-content/uploads/2015/10/negate.png" alt="negate" width="198" height="139" /></a>[wpanchor id="negate"]Negate</strong> The Negate block will build the complement of a digital signal.</p>
<p style="text-align: justify;">setup parameters:</p>

<ul style="text-align: justify;">
	<li>Enable: activates the block</li>
</ul>
<p style="text-align: justify;">mathematical description:</p>
<p style="text-align: justify;">[latex size=0 color=000000 background=ffffff]\displaystyle \tilde{sig} = \overline{sig(t)}[/latex]</p>
&nbsp;

&nbsp;