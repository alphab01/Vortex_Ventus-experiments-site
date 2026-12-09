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
      {{% for ind in site.data.works %}}
        <tr>
          {{% for i2 in site.data.ind.exp %}}
            <td> i2.
          {{% endfor %}}
        </tr>
      {{% endfor %}}
  </tbody>
</table>
</div>
