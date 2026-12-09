---
layout: default
title: testing
---

<div>
<h1>SparceLinearAlgebra - Vortex</h1>
<p>description</p>
<hr>
<p>our experiments:</p>
<table>
  <thead>
    <tr>
      <th>GPU</th>
      <th>driver</th>
      <th>threads</th>
      <th>warps</th>
      <th>cores</th>
      <th>mtx_size</th>
      <th>perf</th>
      <th>TS</th>
      <th>Link</th>
    </tr>
  </thead>
  <tbody>
    <tr>
    </tr>
  </tbody>
</table>
<ul>
{% for ind in site.data.works %}
  <li>
    <p>{{ ind }}</p>
  </li>
{% endfor %}
</ul>
{{ site.data.works | slice: 0, 2 }}
{% for ind in site.data.vortex_1.sgemm %}
  {{ ind.loads }}
  {{ ind.stores }}
  {{ ind.cycles }}
{% endfor %}
</div>
