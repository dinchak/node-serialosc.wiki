<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: Device</h1>
<section>
<header>
<h2>
<span class="ancestors"><a href="module-node-serialosc.html">node-serialosc</a>~</span>
Device
</h2>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="Device"><span class="type-signature"></span>new Device<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>A Device represents either an arc or a grid connected to serialosc<br><br>The following properties can be passed as options or will be provided<br>by serialosc as the result of a /sys/info call.<br><br>host       - the hostname to listen on (default: localhost)<br>port       - the port to listen on (default: random between 1024-65535)<br>id         - The id of the device (ie. m128-302, provided by serialosc)<br>type       - The type of device, grid or arc<br>model      - The model of device (ie. monome 128, provided by serialosc)<br>deviceHost - the hostname the device is listening on (ie. localhost, provided by serialosc)<br>devicePort - the port the device is listening on (ie. 38717, provided by serialosc)<br>sizeX      - the width of the device (ie. 16)<br>sizeY      - the height of the device (ie. 8)<br>prefix     - the prefix of the device (ie. /monome)<br>connected  - true after device is ready to use</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js">lib/device.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js#L30">lineno 30</a>
</li>
</ul></dd>
</dl>
</dd>
</div>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="config"><span class="type-signature"></span>config<span class="signature">(opts)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Configure device</p>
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
<td class="name"><code>opts</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="description last"><p>[description]</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js">lib/device.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js#L41">lineno 41</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="config"><span class="type-signature"></span>config<span class="signature">(opts)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Configure device</p>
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
<td class="name"><code>opts</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="description last"><p>[description]</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js">lib/device.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js#L41">lineno 41</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="start"><span class="type-signature"></span>start<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Begin listening on a host/port to respond to device messages<br>Setup listeners for /sys messages<br>Set the device's port and hostname<br>Send /sys/info to get device information</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js">lib/device.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js#L64">lineno 64</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="start"><span class="type-signature"></span>start<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Begin listening on a host/port to respond to device messages<br>Setup listeners for /sys messages<br>Set the device's port and hostname<br>Send /sys/info to get device information</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js">lib/device.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js#L64">lineno 64</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="stop"><span class="type-signature"></span>stop<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Called when the device is unplugged</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js">lib/device.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js#L162">lineno 162</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="stop"><span class="type-signature"></span>stop<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Called when the device is unplugged</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js">lib/device.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js#L162">lineno 162</a>
</li>
</ul></dd>
</dl>
</dd>
</dl>
</article>
</section>
<section>
<header>
<h2>
<span class="ancestors"><a href="module-node-serialosc.html">node-serialosc</a>~</span>
Device
</h2>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="Device"><span class="type-signature"></span>new Device<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>A Device represents either an arc or a grid connected to serialosc<br><br>The following properties can be passed as options or will be provided<br>by serialosc as the result of a /sys/info call.<br><br>host       - the hostname to listen on (default: localhost)<br>port       - the port to listen on (default: random between 1024-65535)<br>id         - The id of the device (ie. m128-302, provided by serialosc)<br>type       - The type of device, grid or arc<br>model      - The model of device (ie. monome 128, provided by serialosc)<br>deviceHost - the hostname the device is listening on (ie. localhost, provided by serialosc)<br>devicePort - the port the device is listening on (ie. 38717, provided by serialosc)<br>sizeX      - the width of the device (ie. 16)<br>sizeY      - the height of the device (ie. 8)<br>prefix     - the prefix of the device (ie. /monome)<br>connected  - true after device is ready to use</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js">lib/device.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js#L30">lineno 30</a>
</li>
</ul></dd>
</dl>
</dd>
</div>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="config"><span class="type-signature"></span>config<span class="signature">(opts)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Configure device</p>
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
<td class="name"><code>opts</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="description last"><p>[description]</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js">lib/device.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js#L41">lineno 41</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="config"><span class="type-signature"></span>config<span class="signature">(opts)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Configure device</p>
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
<td class="name"><code>opts</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="description last"><p>[description]</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js">lib/device.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js#L41">lineno 41</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="start"><span class="type-signature"></span>start<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Begin listening on a host/port to respond to device messages<br>Setup listeners for /sys messages<br>Set the device's port and hostname<br>Send /sys/info to get device information</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js">lib/device.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js#L64">lineno 64</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="start"><span class="type-signature"></span>start<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Begin listening on a host/port to respond to device messages<br>Setup listeners for /sys messages<br>Set the device's port and hostname<br>Send /sys/info to get device information</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js">lib/device.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js#L64">lineno 64</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="stop"><span class="type-signature"></span>stop<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Called when the device is unplugged</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js">lib/device.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js#L162">lineno 162</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="stop"><span class="type-signature"></span>stop<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Called when the device is unplugged</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js">lib/device.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js#L162">lineno 162</a>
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