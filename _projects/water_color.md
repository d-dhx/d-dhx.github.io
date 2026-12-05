---
layout: page
title: Watercolor
description: Watercolor drawings showcase
img: assets/img/projects/water_color/2.png
thumb: assets/img/arts_thumbs/watercolor.webp
importance: 3
arts_order: 4
category: 2D
related_publications: false
---

Here’s a collection of watercolor drawings displayed in a flexible grid layout.

  <div class="row">
    <div class="col-md-4 mb-4">
      {% include figure.liquid loading="eager" path="assets/img/projects/water_color/8.png" title="Drawing 1" class="img-fluid rounded shadow-sm" %}
    </div>
    <div class="col-md-4 mb-4">
      {% include figure.liquid loading="eager" path="assets/img/projects/water_color/6.png" title="Drawing 2" class="img-fluid rounded shadow-sm" %}
    </div>
    <div class="col-md-4 mb-4">
      {% include figure.liquid loading="eager" path="assets/img/projects/water_color/7.png" title="Drawing 3" class="img-fluid rounded shadow-sm" %}
    </div>
</div>
  <div class="caption">
    From left to right: GHC helix, Baker Hall Hallway, Baker Hall stair 2.
  </div>

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/water_color/1.png" title="Watercolor 1" class="img-fluid rounded z-depth-1" %}
  </div>
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/water_color/2.png" title="Watercolor 2" class="img-fluid rounded z-depth-1" %}
  </div>
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/water_color/3.png" title="Watercolor 3" class="img-fluid rounded z-depth-1" %}
  </div>
</div>

<div class="caption">
  From left to right: CFA 1st floor, Baker Hall stair 1, Baker Hall stair 2.
</div>

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/water_color/11.png" title="Watercolor 4" class="img-fluid rounded z-depth-1" %}
  </div>
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/water_color/12.png" title="Watercolor 5" class="img-fluid rounded z-depth-1" %}
  </div>
</div>

<div class="row justify-content-sm-center">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/water_color/5.png" title="example image" class="img-fluid rounded z-depth-1" %}
  </div>
  <div class="col-sm-6 mt-3 d-flex flex-column justify-content-between">
    <div class="mb-3">
      {% include figure.liquid path="assets/img/projects/water_color/9.png" title="Watercolor 2" class="img-fluid rounded z-depth-1" %}
    </div>
    <div>
      {% include figure.liquid path="assets/img/projects/water_color/10.png" title="Watercolor 3" class="img-fluid rounded z-depth-1" %}
    </div>
  </div>
</div>

<div class="row justify-content-sm-center">
  <div class="col-sm-6 mt-3">
    {% include figure.liquid path="assets/img/projects/water_color/4.png" title="Watercolor 1" class="img-fluid rounded z-depth-1" %}
  </div>
  <div class="col-sm-6 mt-3">
    {% include figure.liquid path="assets/img/projects/water_color/13.png" title="Watercolor 2" class="img-fluid rounded z-depth-1" %}
  </div>
</div>

<div class="row justify-content-sm-center">
  <div class="col-sm-6 mt-3">
    {% include figure.liquid path="assets/img/projects/water_color/14.png" title="Watercolor 3" class="img-fluid rounded z-depth-1" %}
  </div>
  <div class="col-sm-6 mt-3">
    {% include figure.liquid path="assets/img/projects/water_color/15.png" title="Watercolor 4" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<!--
The code is simple.
Just wrap your images with `<div class="col-sm">` and place them inside `<div class="row">` (read more about the <a href="https://getbootstrap.com/docs/4.4/layout/grid/">Bootstrap Grid</a> system).
To make images responsive, add `img-fluid` class to each; for rounded corners and shadows use `rounded` and `z-depth-1` classes.
Here's the code for the last row of images above:

{% raw %}

```html
<div class="row justify-content-sm-center">
  <div class="col-sm-8 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/6.png" title="example image" class="img-fluid rounded z-depth-1" %}
  </div>
  <div class="col-sm-4 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/11.png" title="example image" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
```

{% endraw %} -->
