---
layout: default
title: publications
permalink: /publications/
---

# Publications

Below you can browse a selection of my single- and co-authored publications, ranging from peer-reviewed articles and book chapters to research reports and policy briefs.

<div class="search" id="search" hidden>
<input type="search" id="search-input" placeholder="Search by title, author, year…" aria-label="Search publications" autocomplete="off">
<p id="search-status" class="meta" role="status"></p>
</div>

## Peer-reviewed articles

{% bibliography --group_by none --query @article %}

## Book chapters

{% bibliography --group_by none --query @incollection %}

<details>
<summary><h2>Data memos</h2></summary>
{% bibliography --group_by none --query @*[category=memo]* %}
</details>

<details>
<summary><h2>Research reports &amp; policy briefs (English)</h2></summary>
{% bibliography --group_by none --query @*[category=english]* %}
</details>

<details>
<summary><h2>Research reports &amp; policy briefs (German)</h2></summary>
{% bibliography --group_by none --query @*[category=german]* %}
</details>

<script>
(function () {
  var box = document.getElementById('search');
  var input = document.getElementById('search-input');
  var status = document.getElementById('search-status');
  var plain = function (text) {
    return text.toLowerCase().normalize('NFD').replace(/[\u0300-\u036f]/g, '').replace(/\u0142/g, 'l').replace(/[\u2018\u2019]/g, "'");
  };
  var groups = Array.from(document.querySelectorAll('main ol')).map(function (list) {
    var details = list.closest('details');
    return {
      list: list,
      details: details,
      heading: details ? null : list.previousElementSibling,
      wasOpen: false,
      items: Array.from(list.children).map(function (el) { var copy = el.cloneNode(true); copy.querySelectorAll('.buttons').forEach(function (b) { b.remove(); }); return { el: el, text: plain(copy.textContent) }; })
    };
  });
  var searching = false;
  var update = function () {
    var words = plain(input.value).split(/\s+/).filter(Boolean);
    var active = words.length !== 0;
    var total = 0;
    groups.forEach(function (group) {
      var found = 0;
      group.items.forEach(function (item) {
        var match = words.every(function (word) { return item.text.includes(word); });
        item.el.hidden = !match;
        if (match) { found += 1; }
      });
      total += found;
      if (group.details) {
        if (active !== searching) {
          if (active) { group.wasOpen = group.details.open; } else { group.details.open = group.wasOpen; }
        }
        if (active) { group.details.open = found !== 0; }
        group.details.hidden = found === 0;
      } else {
        group.heading.hidden = found === 0;
        group.list.hidden = found === 0;
      }
    });
    searching = active;
    status.textContent = !active ? '' : total === 0 ? 'No publications found' : total === 1 ? '1 publication' : total + ' publications';
  };
  input.addEventListener('input', update);
  box.hidden = false;
  update();
})();
</script>
