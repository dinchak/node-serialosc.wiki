<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: Grid</h1>
<section>
<header>
<h2>
<span class="ancestors"><a href="module-node-serialosc.html">node-serialosc</a>~</span>
Grid
</h2>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="Grid"><span class="type-signature"></span>new Grid<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Handler for grid devices</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/grid.js">lib/grid.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/grid.js#L13">lineno 13</a>
</li>
</ul></dd>
</dl>
</dd>
</div>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="addListeners"><span class="type-signature"></span>addListeners<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Add prefix-based listeners
Called when the prefix is changed</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/grid.js">lib/grid.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/grid.js#L33">lineno 33</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="all"><span class="type-signature"></span>all<span class="signature">(s)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Set all of device's leds to off or on</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>s</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last"><p>0 for off, 1 for on</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/grid.js">lib/grid.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/grid.js#L92">lineno 92</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="col"><span class="type-signature"></span>col<span class="signature">(x, yOffset, s)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Set a column of leds
You can send an optional 4th argument for the 2nd quad bitmask</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>x</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last"><p>column number</p></td>
</tr>
<tr>
<td class="name"><code>yOffset</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last"><p>quad offset</p></td>
</tr>
<tr>
<td class="name"><code>s</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last"><p>bitmask of first 8 led states</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/grid.js">lib/grid.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/grid.js#L197">lineno 197</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="intensity"><span class="type-signature"></span>intensity<span class="signature">(i)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Sets the grid led intensity</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>i</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last"><p>intensity level (0-15)</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/grid.js">lib/grid.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/grid.js#L227">lineno 227</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="levelAll"><span class="type-signature"></span>levelAll<span class="signature">(l)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Set all of device's led intensity levels to l</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>l</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last"><p>intensity level</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/grid.js">lib/grid.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/grid.js#L276">lineno 276</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="levelCol"><span class="type-signature"></span>levelCol<span class="signature">(x, yOffset, levels)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Set a column of leds
You can send an optional 4th argument for the 2nd quad bitmask</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>x</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last"><p>column number</p></td>
</tr>
<tr>
<td class="name"><code>yOffset</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last"><p>quad offset</p></td>
</tr>
<tr>
<td class="name"><code>levels</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last"><p>array of led levels</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/grid.js">lib/grid.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/grid.js#L362">lineno 362</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="levelMap"><span class="type-signature"></span>levelMap<span class="signature">(xOffset, yOffset, arr)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Update the intensity of an 8x8 quad of leds, example:</p>
<p>map(0, 0, [
16, 16, 16, 16, 16, 16, 16, 16,
16, 16, 16, 16, 16, 16, 16, 16,
16, 16, 16, 16, 16, 16, 16, 16,
16, 16, 16, 16, 16, 16, 16, 16,
16, 16, 16, 16, 16, 16, 16, 16,
16, 16, 16, 16, 16, 16, 16, 16,
16, 16, 16, 16, 16, 16, 16, 16,
16, 16, 16, 16, 16, 16, 16, 16
]);</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>xOffset</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last"><p>x offset of target quad in multiples of 8</p></td>
</tr>
<tr>
<td class="name"><code>yOffset</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last"><p>y offset of target quad in multiples of 8</p></td>
</tr>
<tr>
<td class="name"><code>arr</code></td>
<td class="type">
<span class="param-type">Array</span>
</td>
<td class="description last"><p>array of 64 led level values (0-15)</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/grid.js">lib/grid.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/grid.js#L304">lineno 304</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="levelRow"><span class="type-signature"></span>levelRow<span class="signature">(xOffset, y, levels)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Set a row of led levels
You can send an optional 4th argument for the 2nd quad bitmask</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>xOffset</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last"><p>quad offset</p></td>
</tr>
<tr>
<td class="name"><code>y</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last"><p>row number</p></td>
</tr>
<tr>
<td class="name"><code>levels</code></td>
<td class="type">
<span class="param-type">Array</span>
</td>
<td class="description last"><p>array of led levels</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/grid.js">lib/grid.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/grid.js#L333">lineno 333</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="levelSet"><span class="type-signature"></span>levelSet<span class="signature">(data)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Sets a single led's intensity
Can be called two ways:</p>
<p>set(x, y, l);
set({x: x, y: y, i: l});</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>data</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="description last"><p>press data</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/grid.js">lib/grid.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/grid.js#L247">lineno 247</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="map"><span class="type-signature"></span>map<span class="signature">(xOffset, yOffset, arr)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Update an 8x8 quad of leds
Can be called two ways:</p>
<p>map(0, 0, [
[0, 1, 0, 1, 0, 1, 0, 1],
[0, 1, 0, 1, 0, 1, 0, 1],
[0, 1, 0, 1, 0, 1, 0, 1],
[0, 1, 0, 1, 0, 1, 0, 1],
[0, 1, 0, 1, 0, 1, 0, 1],
[0, 1, 0, 1, 0, 1, 0, 1],
[0, 1, 0, 1, 0, 1, 0, 1],
[0, 1, 0, 1, 0, 1, 0, 1]
]);</p>
<p>or</p>
<p>map(0, 0, [
255, 255, 255, 255, 255, 255, 255, 255
]);</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>xOffset</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last"><p>x offset of target quad in multiples of 8</p></td>
</tr>
<tr>
<td class="name"><code>yOffset</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last"><p>y offset of target quad in multiples of 8</p></td>
</tr>
<tr>
<td class="name"><code>arr</code></td>
<td class="type">
<span class="param-type">Array</span>
</td>
<td class="description last"><p>1 or 2 dimensional array of led values</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/grid.js">lib/grid.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/grid.js#L126">lineno 126</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="removeListeners"><span class="type-signature"></span>removeListeners<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Remove existing prefix-based listeners
Called when the prefix is changed</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/grid.js">lib/grid.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/grid.js#L24">lineno 24</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="row"><span class="type-signature"></span>row<span class="signature">(xOffset, y, s)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Set a row of leds
You can send an optional 4th argument for the 2nd quad bitmask</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>xOffset</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last"><p>quad offset</p></td>
</tr>
<tr>
<td class="name"><code>y</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last"><p>row number</p></td>
</tr>
<tr>
<td class="name"><code>s</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last"><p>bitmask of first 8 led states</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/grid.js">lib/grid.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/grid.js#L164">lineno 164</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="set"><span class="type-signature"></span>set<span class="signature">(data)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Sets a single led's state to off or on
Can be called two ways:</p>
<p>set(x, y, s);
set({x: x, y: y, s: s});</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>data</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="description last"><p>press data {x: xcoord, y: ycoord, s: state}</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/grid.js">lib/grid.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/grid.js#L63">lineno 63</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="setTilt"><span class="type-signature"></span>setTilt<span class="signature">(n, s)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Enables or disables tilt sensor n</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>n</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last"><p>sensor number</p></td>
</tr>
<tr>
<td class="name"><code>s</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last"><p>0 to disable, 1 to enable</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/grid.js">lib/grid.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/grid.js#L388">lineno 388</a>
</li>
</ul></dd>
</dl>
</dd>
</dl>
</article>
</section>
</div>
<br>
<h6><em>Generated with <a href="https://github.com/thlorenz/wicked">wicked</a>.</em></h6>