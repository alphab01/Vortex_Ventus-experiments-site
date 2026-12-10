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
      {% for ind in site.data.works %}
        <tr>
          <td> {{ site.data[ind].exp.GPU }}</td>
          <td> {{ site.data[ind].exp.driver }} </td>
          <td> {{ site.data[ind].exp.threads }} </td>
          <td> {{ site.data[ind].exp.warps }}</td>
          <td> {{ site.data[ind].exp.cores }}</td>
          <td> {{ site.data[ind].exp.mtx_size }}</td>
          <td> {{ site.data[ind].exp.perf }}</td>
          <td> {{ site.data[ind].exp.TS }} </td>
          <td> <a href="./" + {{ ind }} + ".html">link</a></td>
        </tr>
      {% endfor %}
  </tbody>
</table>
</div>
