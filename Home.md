<p style="text-align: justify;">The following describes not only the different fault blocks of the FIU but also their setup parameters.</p>
<p style="text-align: justify;">At the moment the FIU contains these signal modifications:</p>

<ul>
	<li>Freeze</li>
	<li>FixedValue</li>
	<li>Delay</li>
	<li>Offset</li>
	<li>Drift</li>
	<li>SlewRate</li>
	<li>Noise</li>
	<li>Negate</li>
</ul>

<hr />

&nbsp;

<p style="text-align: justify;"><strong>Freeze</strong> The Freeze fault block does not let the signal through but instead constantly repeats the last value the signal had before the block got enabled.</p>
<p style="text-align: justify;">setup parameters:</p>

<ul style="text-align: justify;">
	<li>Enable: activates the block</li>
</ul>
<p style="text-align: justify;">mathematical description:</p>
<img src="https://raw.githubusercontent.com/fkaopenconcepts/FaultInsertionUnit/master/images/freeze1.png"/>   for   <img src="https://raw.githubusercontent.com/fkaopenconcepts/FaultInsertionUnit/master/images/freeze2.png"/>

<a href="https://raw.githubusercontent.com/fkaopenconcepts/FaultInsertionUnit/master/images/freeze.png"><img class="wp-image-181 alignright" src="https://raw.githubusercontent.com/fkaopenconcepts/FaultInsertionUnit/master/images/freeze.png" alt="freeze" width="200" height="140" /></a>


<p style="text-align: justify;"><strong>FixedValue</strong> This block is similar to the Freeze-block but instead of repeating the last signal value, the user can set the constant value freely.</p>
<p style="text-align: justify;">setup parameters:</p>

<ul style="text-align: justify;">
	<li>Enable: activates the block</li>
	<li>Value: constant value the signal shall represent</li>
</ul>
<p style="text-align: justify;">mathematical description:</p>
<img src="https://raw.githubusercontent.com/fkaopenconcepts/FaultInsertionUnit/master/images/fixed1.png"/>

<a href="https://raw.githubusercontent.com/fkaopenconcepts/FaultInsertionUnit/master/images/fixedvalue.png"><img class="wp-image-181 alignright" src="https://raw.githubusercontent.com/fkaopenconcepts/FaultInsertionUnit/master/images/fixedvalue.png" alt="fixed" width="200" height="140" /></a>


<p style="text-align: justify;"><strong><a href="../images/delay.png"><img class="wp-image-185 alignright" src="../images/delay.png" alt="delay" width="200" height="140" /></a>Delay</strong> In this block the signal gets delayed.</p>
<p style="text-align: justify;">setup parameters:</p>

<ul style="text-align: justify;">
	<li style="text-align: justify;">Enable: activates the block</li>
	<li style="text-align: justify;">Delay: time (in seconds) by which the signal gets delayed</li>
</ul>
<p style="text-align: justify;">mathematical description:</p>
<img src="https://raw.githubusercontent.com/fkaopenconcepts/FaultInsertionUnit/master/images/delay1.png"/>

<a href="https://raw.githubusercontent.com/fkaopenconcepts/FaultInsertionUnit/master/images/delay.png"><img class="wp-image-181 alignright" src="https://raw.githubusercontent.com/fkaopenconcepts/FaultInsertionUnit/master/images/delay.png" alt="delay" width="200" height="140" /></a>


<p style="text-align: justify;"><strong>Offset</strong> The Offset block adds an offset to the signal.</p>
<p style="text-align: justify;">setup parameters:</p>

<ul style="text-align: justify;">
	<li>Enable: activates the block</li>
	<li>Value: offset value</li>
</ul>
<p style="text-align: justify;">mathematical description:</p>
<img src="https://raw.githubusercontent.com/fkaopenconcepts/FaultInsertionUnit/master/images/offset1.png"/>

<a href="https://raw.githubusercontent.com/fkaopenconcepts/FaultInsertionUnit/master/images/offset.png"><img class="wp-image-181 alignright" src="https://raw.githubusercontent.com/fkaopenconcepts/FaultInsertionUnit/master/images/offset.png" alt="offset" width="200" height="140" /></a>


<p style="text-align: justify;"><strong>Drift</strong> This block provides a constantly rising offset ("drift") and adds it to the signal until it reached its maximum variance.</p>
<p style="text-align: justify;">setup parameters:</p>

<ul style="text-align: justify;">
	<li>Enable: activates the block</li>
	<li>Value: maximum offset value</li>
	<li>Time: defines the needed time until the maximum offset is reached</li>
</ul>
<p style="text-align: justify;">mathematical description:</p>
<p><img src="https://raw.githubusercontent.com/fkaopenconcepts/FaultInsertionUnit/master/images/drift11.png"/>  for <img src="https://raw.githubusercontent.com/fkaopenconcepts/FaultInsertionUnit/master/images/drift12.png"/></p>
<p><img src="https://raw.githubusercontent.com/fkaopenconcepts/FaultInsertionUnit/master/images/drift21.png"/> for <img src="https://raw.githubusercontent.com/fkaopenconcepts/FaultInsertionUnit/master/images/drift22.png"/></p>
<p><img src="https://raw.githubusercontent.com/fkaopenconcepts/FaultInsertionUnit/master/images/drift31.png"/>  for <img src="https://raw.githubusercontent.com/fkaopenconcepts/FaultInsertionUnit/master/images/drift32.png"/></p>

<a href="https://raw.githubusercontent.com/fkaopenconcepts/FaultInsertionUnit/master/images/drift.png"><img class="wp-image-181 alignright" src="https://raw.githubusercontent.com/fkaopenconcepts/FaultInsertionUnit/master/images/drift.png" alt="drift" width="200" height="140" /></a>


<p style="text-align: justify;"><strong>SlewRate</strong> In this block the dynamic of the signal can be modified. This can be realised by setting a maximum/minimum slope for the signal. So everytime the signal is actually rising or falling more/less than the defined slope, the new signal will only folloew with the desired value.</p>
<p style="text-align: justify;">setup parameters:</p>

<ul style="text-align: justify;">
	<li>Enable: activates the block</li>
	<li>MaxSlewrate: defines maximum slope and at the same time minimum slope (with -MaxSlewrate)</li>
</ul>
<p style="text-align: justify;">mathematical description:</p>
<p><img src="https://raw.githubusercontent.com/fkaopenconcepts/FaultInsertionUnit/master/images/slew11.png"/>  for <img src="https://raw.githubusercontent.com/fkaopenconcepts/FaultInsertionUnit/master/images/slew12.png"/></p>
<p><img src="https://raw.githubusercontent.com/fkaopenconcepts/FaultInsertionUnit/master/images/slew21.png"/> for <img src="https://raw.githubusercontent.com/fkaopenconcepts/FaultInsertionUnit/master/images/slew22.png"/></p>
<p><img src="https://raw.githubusercontent.com/fkaopenconcepts/FaultInsertionUnit/master/images/slew31.png"/>  for <img src="https://raw.githubusercontent.com/fkaopenconcepts/FaultInsertionUnit/master/images/slew32.png"/></p>

<a href="https://raw.githubusercontent.com/fkaopenconcepts/FaultInsertionUnit/master/images/slewrate.png"><img class="wp-image-181 alignright" src="https://raw.githubusercontent.com/fkaopenconcepts/FaultInsertionUnit/master/images/slewrate.png" alt="slewrate" width="200" height="140" /></a>


<p style="text-align: justify;"><strong>Noise</strong> This block uses a pre-defined lookup-table to add a reproducable noise pattern to the signal.</p>
<p style="text-align: justify;">setup parameters:</p>

<ul style="text-align: justify;">
	<li>Enable: activates the block</li>
	<li>Amplitude: multiplies this value to the pattern</li>
	<li>Pattern: defines the step size in which the lookup-table will be gone through; allows different patterns</li>
</ul>
<p style="text-align: justify;">mathematical description:</p>
<img src="https://raw.githubusercontent.com/fkaopenconcepts/FaultInsertionUnit/master/images/noise1.png"/>

<a href="https://raw.githubusercontent.com/fkaopenconcepts/FaultInsertionUnit/master/images/noise.png"><img class="wp-image-181 alignright" src="https://raw.githubusercontent.com/fkaopenconcepts/FaultInsertionUnit/master/images/noise.png" alt="noise" width="200" height="140" /></a>


<p style="text-align: justify;"><strong>Negate</strong> The Negate block will build the complement of a digital signal.</p>
<p style="text-align: justify;">setup parameters:</p>

<ul style="text-align: justify;">
	<li>Enable: activates the block</li>
</ul>
<p style="text-align: justify;">mathematical description:</p>
<img src="https://raw.githubusercontent.com/fkaopenconcepts/FaultInsertionUnit/master/images/negate1.png"/>

<a href="https://raw.githubusercontent.com/fkaopenconcepts/FaultInsertionUnit/master/images/negate.png"><img class="wp-image-181 alignright" src="https://raw.githubusercontent.com/fkaopenconcepts/FaultInsertionUnit/master/images/negate.png" alt="negate" width="200" height="140" /></a>

&nbsp;

&nbsp;