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
            <td> {{ i2.GPU }}</td>
            <td> {{ i2.driver }} </td>
            <td> {{ i2.threads }} </td>
            <td> {{ i2.warps }}</td>
            <td> {{ i2.cores }}</td>
            <td> {{ i2.mtx_size }}</td>
            <td> {{ i2.perf }}</td>
            <td> {{ i2.TS }} </td>
            <td> {{ ind }} </td>
          {{% endfor %}}
        </tr>
      {{% endfor %}}
  </tbody>
</table>
</div>
