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
<p>A Device represents either an arc or a grid connected to serialosc</p>
<p>The following properties can be passed as options or will be provided
by serialosc as the result of a /sys/info call.</p>
<p>host       - the hostname to listen on (default: localhost)
port       - the port to listen on (default: random between 1024-65535)
id         - The id of the device (ie. m128-302, provided by serialosc)
type       - The type of device, grid or arc
model      - The model of device (ie. monome 128, provided by serialosc)
deviceHost - the hostname the device is listening on (ie. localhost, provided by serialosc)
devicePort - the port the device is listening on (ie. 38717, provided by serialosc)
sizeX      - the width of a grid device (ie. 16)
sizeY      - the height of a grid device (ie. 8)
encoders   - the number of encoders for an arc device (ie. 4)
prefix     - the prefix of the device (ie. /monome)
connected  - true after device is ready to use</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js">lib/device.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js#L33">lineno 33</a>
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
<td class="description last"><p>configuration options</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js">lib/device.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js#L45">lineno 45</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="setRotation"><span class="type-signature"></span>setRotation<span class="signature">(r)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Sets a device's rotation</p>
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
<td class="name"><code>r</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last"><p>new rotation value (0, 90, 180, 270)</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js">lib/device.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js#L184">lineno 184</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="start"><span class="type-signature"></span>start<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Begin listening on a host/port to respond to device messages
Setup listeners for /sys messages
Set the device's port and hostname
Send /sys/info to get device information</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js">lib/device.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js#L68">lineno 68</a>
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
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/device.js#L176">lineno 176</a>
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