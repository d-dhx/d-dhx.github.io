---
layout: page
title: Arts
permalink: /portfolio/
description: Drawing, graphic work, photography, and spatial studies.
nav: true
nav_order: 4
---

{% assign works = site.projects | sort: "arts_order" %}
{% assign count_2d = site.projects | where: "category", "2D" | size %}
{% assign count_3d = site.projects | where: "category", "3D" | size %}

<div class="arts-showcase" data-arts-filter="all" data-view="desk">
  <div class="arts-toolbar">
    <div class="arts-filter" role="group" aria-label="Filter works">
      <button type="button" class="arts-filter-btn is-active" data-filter="all" aria-pressed="true">All <sup>{{ works.size }}</sup></button>
      <button type="button" class="arts-filter-btn" data-filter="2D" aria-pressed="false">Image &amp; graphic <sup>{{ count_2d }}</sup></button>
      <button type="button" class="arts-filter-btn" data-filter="3D" aria-pressed="false">Objects &amp; space <sup>{{ count_3d }}</sup></button>
    </div>
    <div class="arts-views" role="group" aria-label="Change view">
      <button type="button" class="arts-shuffle" aria-label="Shuffle the prints">Shuffle ↻</button>
      <button type="button" class="arts-view-btn is-active" data-view="desk" aria-pressed="true">Desk</button>
      <button type="button" class="arts-view-btn" data-view="index" aria-pressed="false">Index</button>
      <button type="button" class="arts-view-btn" data-view="grid" aria-pressed="false">Grid</button>
    </div>
  </div>

  <p class="arts-hint">Drag the prints around · click one to open it</p>

  <div class="arts-grid">
    {% for project in works %}
      <a class="arts-work" href="{{ project.url | relative_url }}" data-category="{{ project.category }}" data-thumb="{{ project.thumb | default: project.img | relative_url }}" aria-label="View {{ project.title }}">
        <span class="arts-work-num">{% if forloop.index < 10 %}0{% endif %}{{ forloop.index }}</span>
        <span class="arts-work-image">
          <img src="{{ project.thumb | default: project.img | relative_url }}" alt="{{ project.title | escape }} preview" draggable="false"{% if project.thumb_position %} style="object-position: {{ project.thumb_position }};"{% endif %} loading="eager">
        </span>
        <span class="arts-work-meta">
          <span class="arts-work-title">{{ project.title }}</span>
          <span class="arts-work-tag">{% if project.category == "2D" %}Image &amp; graphic{% else %}Objects &amp; space{% endif %}</span>
        </span>
        <span class="arts-work-description">{{ project.description }}</span>
      </a>
    {% endfor %}
  </div>

  <img class="arts-cursor-preview" alt="" aria-hidden="true">
</div>

<script>
  (function () {
    var root = document.querySelector(".arts-showcase");
    if (!root) return;
    var grid = root.querySelector(".arts-grid");
    var works = Array.prototype.slice.call(root.querySelectorAll(".arts-work"));
    var filterBtns = root.querySelectorAll(".arts-filter-btn");
    var viewBtns = root.querySelectorAll(".arts-view-btn");
    var preview = root.querySelector(".arts-cursor-preview");
    var deskQuery = window.matchMedia("(min-width: 769px)");
    var topZ = 10;

    // Hand-placed spots on the desk: [left %, top %, rotation deg], by how many prints are showing.
    var SPOTS = {
      6: [[3, 4, -6], [37, 0, 3], [71, 6, -2], [13, 48, 4], [45, 44, -4], [73, 52, 6]],
      4: [[6, 3, -5], [38, 8, 4], [70, 2, -3], [30, 48, 3]],
      2: [[18, 6, -4], [54, 12, 5]],
    };

    function visible() {
      return works.filter(function (w) { return !w.hidden; });
    }

    // Prints are 26% of the desk's width, so size its height from the width to fit the lowest row.
    function sizeDesk() {
      var rows = Math.ceil(visible().length / 3);
      var w = grid.clientWidth;
      grid.style.height = Math.round(rows > 1 ? 0.56 * w + 120 : 0.3 * w + 80) + "px";
      return rows;
    }

    function place(randomize) {
      if (root.getAttribute("data-view") !== "desk" || !deskQuery.matches) return;
      var shown = visible();
      var spots = SPOTS[shown.length] || SPOTS[6];
      var rows = sizeDesk();
      shown.forEach(function (w, i) {
        var s = spots[i % spots.length];
        var x = s[0], y = s[1], r = s[2];
        if (randomize) {
          x = Math.max(0, Math.min(74, x + (Math.random() - 0.5) * 16));
          y = Math.max(0, Math.min(rows > 1 ? 54 : 20, y + (Math.random() - 0.5) * 14));
          r = Math.round((Math.random() - 0.5) * 16);
        }
        w.style.left = x + "%";
        w.style.top = y + "%";
        w.style.setProperty("--r", r + "deg");
        w.style.zIndex = i + 1;
      });
    }

    function clearPlacement() {
      grid.style.height = "";
      works.forEach(function (w) {
        w.style.left = w.style.top = w.style.zIndex = "";
        w.style.removeProperty("--r");
      });
    }

    function setView(view) {
      root.setAttribute("data-view", view);
      viewBtns.forEach(function (b) {
        var on = b.getAttribute("data-view") === view;
        b.classList.toggle("is-active", on);
        b.setAttribute("aria-pressed", on ? "true" : "false");
      });
      preview.classList.remove("is-on");
      clearPlacement();
      place(false);
      try { localStorage.setItem("arts-view", view); } catch (e) {}
    }

    filterBtns.forEach(function (btn) {
      btn.addEventListener("click", function () {
        var filter = btn.getAttribute("data-filter");
        root.setAttribute("data-arts-filter", filter);
        filterBtns.forEach(function (b) {
          var on = b === btn;
          b.classList.toggle("is-active", on);
          b.setAttribute("aria-pressed", on ? "true" : "false");
        });
        works.forEach(function (w) {
          w.hidden = filter !== "all" && w.getAttribute("data-category") !== filter;
        });
        place(false);
      });
    });

    viewBtns.forEach(function (btn) {
      btn.addEventListener("click", function () { setView(btn.getAttribute("data-view")); });
    });

    root.querySelector(".arts-shuffle").addEventListener("click", function () { place(true); });
    deskQuery.addEventListener("change", function () { clearPlacement(); place(false); });
    window.addEventListener("resize", function () {
      if (root.getAttribute("data-view") === "desk" && deskQuery.matches) sizeDesk();
    });

    // Desk: drag a print; a press that barely moves still opens the work.
    works.forEach(function (w) {
      var start = null;
      var moved = false;
      w.addEventListener("pointerdown", function (e) {
        if (root.getAttribute("data-view") !== "desk" || !deskQuery.matches || e.button !== 0) return;
        var box = grid.getBoundingClientRect();
        start = { x: e.clientX, y: e.clientY, left: w.offsetLeft, top: w.offsetTop, bw: box.width, bh: box.height };
        moved = false;
        w.style.zIndex = ++topZ;
        w.setPointerCapture(e.pointerId);
      });
      w.addEventListener("pointermove", function (e) {
        if (!start) return;
        var dx = e.clientX - start.x;
        var dy = e.clientY - start.y;
        if (!moved && Math.abs(dx) + Math.abs(dy) < 5) return;
        moved = true;
        w.classList.add("is-dragging");
        var left = Math.max(-20, Math.min(start.bw - w.offsetWidth + 20, start.left + dx));
        var top = Math.max(-20, Math.min(start.bh - w.offsetHeight + 40, start.top + dy));
        w.style.left = (left / start.bw) * 100 + "%";
        w.style.top = (top / start.bh) * 100 + "%";
      });
      function end() {
        start = null;
        w.classList.remove("is-dragging");
      }
      w.addEventListener("pointerup", end);
      w.addEventListener("pointercancel", end);
      w.addEventListener("click", function (e) {
        if (moved) { e.preventDefault(); moved = false; }
      });

      // Index: a print follows the cursor while hovering a row.
      w.addEventListener("mouseenter", function () {
        if (root.getAttribute("data-view") !== "index") return;
        preview.src = w.getAttribute("data-thumb");
        preview.style.setProperty("--r", (Math.random() * 10 - 5).toFixed(1) + "deg");
        preview.classList.add("is-on");
      });
      w.addEventListener("mouseleave", function () { preview.classList.remove("is-on"); });
    });

    grid.addEventListener("mousemove", function (e) {
      if (root.getAttribute("data-view") !== "index") return;
      preview.style.left = e.clientX + "px";
      preview.style.top = e.clientY + "px";
    });

    var saved = null;
    try { saved = localStorage.getItem("arts-view"); } catch (e) {}
    setView(saved === "index" || saved === "grid" ? saved : "desk");
  })();
</script>
