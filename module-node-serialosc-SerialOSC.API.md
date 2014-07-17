<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: SerialOSC</h1>
<section>
<header>
<h2>
<span class="ancestors"><a href="module-node-serialosc.html">node-serialosc</a>~</span>
SerialOSC
</h2>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="SerialOSC"><span class="type-signature"></span>new SerialOSC<span class="signature">(opts)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>The SerialOSC object represents an instance of<br>serialosc running either on the local computer<br>or another computer on the network.<br><br>The following options can be passed:<br><br>opts.host -- the hostname to listen on (default: localhost)<br>opts.port -- the port to listen on (default: 4200);<br>opts.serialoscHost -- the hostname serialosc is listening on<br>                      (default localhost)<br>opts.serialoscPort -- the port serialosc is listening on<br>                      (default 12002)</p>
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
<td class="description last"><p>options object</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js">index.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js#L44">lineno 44</a>
</li>
</ul></dd>
</dl>
</dd>
</div>
<h3 class="subsection-title">Members</h3>
<dl>
<dt>
<h4 class="name" id="devices"><span class="type-signature"></span>devices<span class="type-signature"> :Array</span></h4>
</dt>
<dd>
<div class="description">
<p>An array of all devices that have been seen</p>
</div>
<h5>Type:</h5>
<ul>
<li>
<span class="param-type">Array</span>
</li>
</ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js">index.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js#L49">lineno 49</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="devices"><span class="type-signature"></span>devices<span class="type-signature"> :Array</span></h4>
</dt>
<dd>
<div class="description">
<p>An array of all devices that have been seen</p>
</div>
<h5>Type:</h5>
<ul>
<li>
<span class="param-type">Array</span>
</li>
</ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js">index.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js#L49">lineno 49</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="host"><span class="type-signature"></span>host<span class="type-signature"> :String</span></h4>
</dt>
<dd>
<div class="description">
<p>The hostname this process listens on<br>default: localhost</p>
</div>
<h5>Type:</h5>
<ul>
<li>
<span class="param-type">String</span>
</li>
</ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js">index.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js#L62">lineno 62</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="host"><span class="type-signature"></span>host<span class="type-signature"> :String</span></h4>
</dt>
<dd>
<div class="description">
<p>The hostname this process listens on<br>default: localhost</p>
</div>
<h5>Type:</h5>
<ul>
<li>
<span class="param-type">String</span>
</li>
</ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js">index.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js#L62">lineno 62</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="port"><span class="type-signature"></span>port<span class="type-signature"> :Number</span></h4>
</dt>
<dd>
<div class="description">
<p>The port number this process listens on<br>default: 4200</p>
</div>
<h5>Type:</h5>
<ul>
<li>
<span class="param-type">Number</span>
</li>
</ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js">index.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js#L69">lineno 69</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="port"><span class="type-signature"></span>port<span class="type-signature"> :Number</span></h4>
</dt>
<dd>
<div class="description">
<p>The port number this process listens on<br>default: 4200</p>
</div>
<h5>Type:</h5>
<ul>
<li>
<span class="param-type">Number</span>
</li>
</ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js">index.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js#L69">lineno 69</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="serialoscHost"><span class="type-signature"></span>serialoscHost<span class="type-signature"> :String</span></h4>
</dt>
<dd>
<div class="description">
<p>The hostname serialosc is listening on<br>default: localhost</p>
</div>
<h5>Type:</h5>
<ul>
<li>
<span class="param-type">String</span>
</li>
</ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js">index.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js#L76">lineno 76</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="serialoscHost"><span class="type-signature"></span>serialoscHost<span class="type-signature"> :String</span></h4>
</dt>
<dd>
<div class="description">
<p>The hostname serialosc is listening on<br>default: localhost</p>
</div>
<h5>Type:</h5>
<ul>
<li>
<span class="param-type">String</span>
</li>
</ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js">index.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js#L76">lineno 76</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="serialoscPort"><span class="type-signature"></span>serialoscPort<span class="type-signature"> :Number</span></h4>
</dt>
<dd>
<div class="description">
<p>The port serialosc is listening on<br>default: 12002</p>
</div>
<h5>Type:</h5>
<ul>
<li>
<span class="param-type">Number</span>
</li>
</ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js">index.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js#L83">lineno 83</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="serialoscPort"><span class="type-signature"></span>serialoscPort<span class="type-signature"> :Number</span></h4>
</dt>
<dd>
<div class="description">
<p>The port serialosc is listening on<br>default: 12002</p>
</div>
<h5>Type:</h5>
<ul>
<li>
<span class="param-type">Number</span>
</li>
</ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js">index.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js#L83">lineno 83</a>
</li>
</ul></dd>
</dl>
</dd>
</dl>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="start"><span class="type-signature"></span>start<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Begin listening for serialosc messages on host/port<br>Request a list of devices from serialosc<br>Emit 'device:add' and 'device:remove' events</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js">index.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js#L97">lineno 97</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="start"><span class="type-signature"></span>start<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Begin listening for serialosc messages on host/port<br>Request a list of devices from serialosc<br>Emit 'device:add' and 'device:remove' events</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js">index.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js#L97">lineno 97</a>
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
SerialOSC
</h2>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="SerialOSC"><span class="type-signature"></span>new SerialOSC<span class="signature">(opts)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>The SerialOSC object represents an instance of<br>serialosc running either on the local computer<br>or another computer on the network.<br><br>The following options can be passed:<br><br>opts.host -- the hostname to listen on (default: localhost)<br>opts.port -- the port to listen on (default: 4200);<br>opts.serialoscHost -- the hostname serialosc is listening on<br>                      (default localhost)<br>opts.serialoscPort -- the port serialosc is listening on<br>                      (default 12002)</p>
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
<td class="description last"><p>options object</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js">index.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js#L44">lineno 44</a>
</li>
</ul></dd>
</dl>
</dd>
</div>
<h3 class="subsection-title">Members</h3>
<dl>
<dt>
<h4 class="name" id="devices"><span class="type-signature"></span>devices<span class="type-signature"> :Array</span></h4>
</dt>
<dd>
<div class="description">
<p>An array of all devices that have been seen</p>
</div>
<h5>Type:</h5>
<ul>
<li>
<span class="param-type">Array</span>
</li>
</ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js">index.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js#L49">lineno 49</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="devices"><span class="type-signature"></span>devices<span class="type-signature"> :Array</span></h4>
</dt>
<dd>
<div class="description">
<p>An array of all devices that have been seen</p>
</div>
<h5>Type:</h5>
<ul>
<li>
<span class="param-type">Array</span>
</li>
</ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js">index.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js#L49">lineno 49</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="host"><span class="type-signature"></span>host<span class="type-signature"> :String</span></h4>
</dt>
<dd>
<div class="description">
<p>The hostname this process listens on<br>default: localhost</p>
</div>
<h5>Type:</h5>
<ul>
<li>
<span class="param-type">String</span>
</li>
</ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js">index.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js#L62">lineno 62</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="host"><span class="type-signature"></span>host<span class="type-signature"> :String</span></h4>
</dt>
<dd>
<div class="description">
<p>The hostname this process listens on<br>default: localhost</p>
</div>
<h5>Type:</h5>
<ul>
<li>
<span class="param-type">String</span>
</li>
</ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js">index.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js#L62">lineno 62</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="port"><span class="type-signature"></span>port<span class="type-signature"> :Number</span></h4>
</dt>
<dd>
<div class="description">
<p>The port number this process listens on<br>default: 4200</p>
</div>
<h5>Type:</h5>
<ul>
<li>
<span class="param-type">Number</span>
</li>
</ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js">index.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js#L69">lineno 69</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="port"><span class="type-signature"></span>port<span class="type-signature"> :Number</span></h4>
</dt>
<dd>
<div class="description">
<p>The port number this process listens on<br>default: 4200</p>
</div>
<h5>Type:</h5>
<ul>
<li>
<span class="param-type">Number</span>
</li>
</ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js">index.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js#L69">lineno 69</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="serialoscHost"><span class="type-signature"></span>serialoscHost<span class="type-signature"> :String</span></h4>
</dt>
<dd>
<div class="description">
<p>The hostname serialosc is listening on<br>default: localhost</p>
</div>
<h5>Type:</h5>
<ul>
<li>
<span class="param-type">String</span>
</li>
</ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js">index.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js#L76">lineno 76</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="serialoscHost"><span class="type-signature"></span>serialoscHost<span class="type-signature"> :String</span></h4>
</dt>
<dd>
<div class="description">
<p>The hostname serialosc is listening on<br>default: localhost</p>
</div>
<h5>Type:</h5>
<ul>
<li>
<span class="param-type">String</span>
</li>
</ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js">index.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js#L76">lineno 76</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="serialoscPort"><span class="type-signature"></span>serialoscPort<span class="type-signature"> :Number</span></h4>
</dt>
<dd>
<div class="description">
<p>The port serialosc is listening on<br>default: 12002</p>
</div>
<h5>Type:</h5>
<ul>
<li>
<span class="param-type">Number</span>
</li>
</ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js">index.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js#L83">lineno 83</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="serialoscPort"><span class="type-signature"></span>serialoscPort<span class="type-signature"> :Number</span></h4>
</dt>
<dd>
<div class="description">
<p>The port serialosc is listening on<br>default: 12002</p>
</div>
<h5>Type:</h5>
<ul>
<li>
<span class="param-type">Number</span>
</li>
</ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js">index.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js#L83">lineno 83</a>
</li>
</ul></dd>
</dl>
</dd>
</dl>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="start"><span class="type-signature"></span>start<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Begin listening for serialosc messages on host/port<br>Request a list of devices from serialosc<br>Emit 'device:add' and 'device:remove' events</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js">index.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js#L97">lineno 97</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="start"><span class="type-signature"></span>start<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Begin listening for serialosc messages on host/port<br>Request a list of devices from serialosc<br>Emit 'device:add' and 'device:remove' events</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js">index.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/index.js#L97">lineno 97</a>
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