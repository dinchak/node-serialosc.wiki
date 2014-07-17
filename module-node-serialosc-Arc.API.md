<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: Arc</h1>
<section>
<header>
<h2>
<span class="ancestors"><a href="module-node-serialosc.html">node-serialosc</a>~</span>
Arc
</h2>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="Arc"><span class="type-signature"></span>new Arc<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
Handler for arc devices
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js">lib/arc.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js#L12">lineno 12</a>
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
Add prefix-based listeners
Called when the prefix is changed
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js">lib/arc.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js#L29">lineno 29</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="addListeners"><span class="type-signature"></span>addListeners<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
Add prefix-based listeners
Called when the prefix is changed
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js">lib/arc.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js#L29">lineno 29</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="all"><span class="type-signature"></span>all<span class="signature">(n, l)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
Set all leds on encoder n to level l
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
<td class="description last">encoder</td>
</tr>
<tr>
<td class="name"><code>l</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last">level</td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js">lib/arc.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js#L82">lineno 82</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="all"><span class="type-signature"></span>all<span class="signature">(n, l)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
Set all leds on encoder n to level l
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
<td class="description last">encoder</td>
</tr>
<tr>
<td class="name"><code>l</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last">level</td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js">lib/arc.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js#L82">lineno 82</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="map"><span class="type-signature"></span>map<span class="signature">(n, levels)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
Set leds on encoder n to levels array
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
<td class="description last">encoder</td>
</tr>
<tr>
<td class="name"><code>levels</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last">array of 64 led levels</td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js">lib/arc.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js#L101">lineno 101</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="map"><span class="type-signature"></span>map<span class="signature">(n, levels)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
Set leds on encoder n to levels array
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
<td class="description last">encoder</td>
</tr>
<tr>
<td class="name"><code>levels</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last">array of 64 led levels</td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js">lib/arc.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js#L101">lineno 101</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="range"><span class="type-signature"></span>range<span class="signature">(n, x1, x2, l)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
Sets leds x1 through x2 to level l on encoder n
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
<td class="description last">encoder</td>
</tr>
<tr>
<td class="name"><code>x1</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last">start led</td>
</tr>
<tr>
<td class="name"><code>x2</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last">end led</td>
</tr>
<tr>
<td class="name"><code>l</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last">level</td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js">lib/arc.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js#L125">lineno 125</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="range"><span class="type-signature"></span>range<span class="signature">(n, x1, x2, l)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
Sets leds x1 through x2 to level l on encoder n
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
<td class="description last">encoder</td>
</tr>
<tr>
<td class="name"><code>x1</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last">start led</td>
</tr>
<tr>
<td class="name"><code>x2</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last">end led</td>
</tr>
<tr>
<td class="name"><code>l</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last">level</td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js">lib/arc.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js#L125">lineno 125</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="removeListeners"><span class="type-signature"></span>removeListeners<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
Remove existing prefix-based listeners
Called when the prefix is changed
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js">lib/arc.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js#L20">lineno 20</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="removeListeners"><span class="type-signature"></span>removeListeners<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
Remove existing prefix-based listeners
Called when the prefix is changed
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js">lib/arc.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js#L20">lineno 20</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="set"><span class="type-signature"></span>set<span class="signature">(data)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
Set one led, data format is:
{n: encoder number, x: led number, l: led level}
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
<td class="description last">{n:encoder, x:led, l:level}</td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js">lib/arc.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js#L52">lineno 52</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="set"><span class="type-signature"></span>set<span class="signature">(data)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
Set one led, data format is:
{n: encoder number, x: led number, l: led level}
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
<td class="description last">{n:encoder, x:led, l:level}</td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js">lib/arc.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js#L52">lineno 52</a>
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
Arc
</h2>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="Arc"><span class="type-signature"></span>new Arc<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
Handler for arc devices
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js">lib/arc.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js#L12">lineno 12</a>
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
Add prefix-based listeners
Called when the prefix is changed
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js">lib/arc.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js#L29">lineno 29</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="addListeners"><span class="type-signature"></span>addListeners<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
Add prefix-based listeners
Called when the prefix is changed
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js">lib/arc.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js#L29">lineno 29</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="all"><span class="type-signature"></span>all<span class="signature">(n, l)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
Set all leds on encoder n to level l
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
<td class="description last">encoder</td>
</tr>
<tr>
<td class="name"><code>l</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last">level</td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js">lib/arc.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js#L82">lineno 82</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="all"><span class="type-signature"></span>all<span class="signature">(n, l)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
Set all leds on encoder n to level l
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
<td class="description last">encoder</td>
</tr>
<tr>
<td class="name"><code>l</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last">level</td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js">lib/arc.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js#L82">lineno 82</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="map"><span class="type-signature"></span>map<span class="signature">(n, levels)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
Set leds on encoder n to levels array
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
<td class="description last">encoder</td>
</tr>
<tr>
<td class="name"><code>levels</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last">array of 64 led levels</td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js">lib/arc.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js#L101">lineno 101</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="map"><span class="type-signature"></span>map<span class="signature">(n, levels)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
Set leds on encoder n to levels array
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
<td class="description last">encoder</td>
</tr>
<tr>
<td class="name"><code>levels</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last">array of 64 led levels</td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js">lib/arc.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js#L101">lineno 101</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="range"><span class="type-signature"></span>range<span class="signature">(n, x1, x2, l)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
Sets leds x1 through x2 to level l on encoder n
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
<td class="description last">encoder</td>
</tr>
<tr>
<td class="name"><code>x1</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last">start led</td>
</tr>
<tr>
<td class="name"><code>x2</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last">end led</td>
</tr>
<tr>
<td class="name"><code>l</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last">level</td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js">lib/arc.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js#L125">lineno 125</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="range"><span class="type-signature"></span>range<span class="signature">(n, x1, x2, l)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
Sets leds x1 through x2 to level l on encoder n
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
<td class="description last">encoder</td>
</tr>
<tr>
<td class="name"><code>x1</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last">start led</td>
</tr>
<tr>
<td class="name"><code>x2</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last">end led</td>
</tr>
<tr>
<td class="name"><code>l</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last">level</td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js">lib/arc.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js#L125">lineno 125</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="removeListeners"><span class="type-signature"></span>removeListeners<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
Remove existing prefix-based listeners
Called when the prefix is changed
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js">lib/arc.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js#L20">lineno 20</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="removeListeners"><span class="type-signature"></span>removeListeners<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
Remove existing prefix-based listeners
Called when the prefix is changed
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js">lib/arc.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js#L20">lineno 20</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="set"><span class="type-signature"></span>set<span class="signature">(data)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
Set one led, data format is:
{n: encoder number, x: led number, l: led level}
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
<td class="description last">{n:encoder, x:led, l:level}</td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js">lib/arc.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js#L52">lineno 52</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="set"><span class="type-signature"></span>set<span class="signature">(data)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
Set one led, data format is:
{n: encoder number, x: led number, l: led level}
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
<td class="description last">{n:encoder, x:led, l:level}</td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js">lib/arc.js</a>
<span>, </span>
<a href="https://github.com/dinchak/node-serialosc/blob/master/lib/arc.js#L52">lineno 52</a>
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