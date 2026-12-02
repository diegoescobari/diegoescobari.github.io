---
title: "Research"
layout: page
permalink: /research/
---

# Research

{::nomarkdown}
<div id="pub-filters" class="section-card pub-filters">
  <div class="filter-group" data-cat="topic"><strong>Topic:</strong> <span class="filter-pills"></span></div>
  <div class="filter-group" data-cat="method"><strong>Econometrics:</strong> <span class="filter-pills"></span></div>
  <div class="filter-group" data-cat="year"><strong>Year:</strong> <span class="filter-pills"></span></div>
  <div class="filter-group" data-cat="other"><strong>Other:</strong> <span class="filter-pills"></span></div>
  <button type="button" id="reset-filters" class="reset-btn">Reset All Filters</button>
</div>

<style>

/* Light solid neutral button palette */
  .pub-actions .btn-pill {
    border-width: 1px !important;
    border-style: solid !important;
    font-weight: 500;
  }

  /* 1. DOI — Cool Slate */
  .pub-actions .btn-doi {
    background-color: #e2e8f0 !important;
    border-color: #cbd5e1 !important;
    color: #334155 !important;
  }
  .pub-actions .btn-doi:hover { background-color: #cbd5e1 !important; }

  /* 2. BIB — Warm Stone */
  .pub-actions .btn-bib {
    background-color: #ebe7e0 !important;
    border-color: #d6d0c4 !important;
    color: #44403c !important;
  }
  .pub-actions .btn-bib:hover { background-color: #ddd6ca !important; }

  /* 3. ABSTRACT — Soft Sand */
  .pub-actions .btn-abstract {
    background-color: #f3ece1 !important;
    border-color: #e0d3be !important;
    color: #574b3a !important;
  }
  .pub-actions .btn-abstract:hover { background-color: #e6dac7 !important; }

  /* 4. WORKING PAPER — Pale Sage */
  .pub-actions .btn-wp {
    background-color: #dfece8 !important;
    border-color: #bdd8d0 !important;
    color: #1f4e45 !important;
  }
  .pub-actions .btn-wp:hover { background-color: #cbe0da !important; }

  /* 5. SLIDES — Mist Blue */
  .pub-actions .btn-slides {
    background-color: #e3ebf2 !important;
    border-color: #c5d6e6 !important;
    color: #2c4a66 !important;
  }
  .pub-actions .btn-slides:hover { background-color: #d0dfec !important; }

  /* 6. DATA — Soft Taupe / Clay */
  .pub-actions .btn-data {
    background-color: #ede4e7 !important;
    border-color: #d9c8ce !important;
    color: #543c45 !important;
  }
  .pub-actions .btn-data:hover { background-color: #dfd0d5 !important; }
  
  
.fade-in-section,
#pubList,
#pubList .pub-section,
.pub-entry {
  opacity: 1 !important;
  transform: none !important;
  visibility: visible !important;
  overflow: visible !important;
  max-height: none !important;
}
.pub-section {
  margin-bottom: 24px;
}
  
  .pub-filters {
    margin: 16px 0 24px;
  }

  
.filter-group {
    display: grid;
    grid-template-columns: 125px 1fr;
    align-items: start;
    column-gap: 10px;
    margin-bottom: 10px;
    font-size: 0.88rem;
  }
  .filter-group strong {
    padding-top: 3px;
    color: #334155;
  }
  .filter-pills {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
  }
  @media (max-width: 600px) {
    .filter-group {
      grid-template-columns: 1fr;
      row-gap: 4px;
    }
  }

  .pub-meta-row {
    display: flex !important;
    align-items: center !important;
    justify-content: space-between !important;
    flex-wrap: wrap;
    gap: 8px 16px;
    margin-top: 8px;
  }

  .pub-actions,
  .pub-tags {
    display: flex !important;
    flex-wrap: wrap;
    gap: 6px;
    align-items: center !important;
    margin: 0 !important;
    padding: 0 !important;
  }

  .pub-tags {
    justify-content: flex-end !important;
    margin-left: auto !important;
  }

  .pub-meta-row .btn-pill,
  .pub-meta-row .pub-tag-btn,
  .pub-meta-row a,
  .pub-meta-row button {
    display: inline-flex !important;
    align-items: center !important;
    justify-content: center !important;
    vertical-align: middle !important;
    height: 26px !important;
    min-height: 26px !important;
    padding: 0 10px !important;
    line-height: 1 !important;
    margin: 0 !important;
    box-sizing: border-box !important;
  }
  
  .filter-pill, .pub-tag-btn {
    border: 1px solid #2d6a4f;
    background: transparent;
    color: #2d6a4f;
    padding: 2px 9px;
    border-radius: 999px;
    font-size: 0.78rem;
    cursor: pointer;
    transition: all 0.15s ease;
  }
  .tag-method, .filter-group[data-cat="method"] .filter-pill { border-color: #1d4ed8; color: #1d4ed8; }
  .filter-group[data-cat="year"] .filter-pill { border-color: #475569; color: #475569; }
  .tag-other, .filter-group[data-cat="other"] .filter-pill { border-color: #b45309; color: #b45309; }

  .filter-pill:hover, .pub-tag-btn:hover,
  .filter-pill.active, .pub-tag-btn.active {
    background: #2d6a4f; color: #fff;
  }
  .tag-method.active, .tag-method:hover,
  .filter-group[data-cat="method"] .filter-pill.active,
  .filter-group[data-cat="method"] .filter-pill:hover { background: #1d4ed8; color: #fff; }

  .filter-group[data-cat="year"] .filter-pill.active,
  .filter-group[data-cat="year"] .filter-pill:hover { background: #475569; color: #fff; }

  .tag-other.active, .tag-other:hover,
  .filter-group[data-cat="other"] .filter-pill.active,
  .filter-group[data-cat="other"] .filter-pill:hover { background: #b45309; color: #fff; }

  .reset-btn {
    margin-top: 4px;
    border: none;
    background: #334155;
    color: #fff;
    padding: 4px 12px;
    border-radius: 6px;
    font-size: 0.8rem;
    cursor: pointer;
  }
  .reset-btn:hover { background: #0f172a; }

  .section-header-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 12px 20px;
    margin-bottom: 16px;
  }

  .section-header-row h2 {
    margin: 0 !important;
  }

  .section-header-row .pub-search {
    width: 320px !important;
    max-width: 100% !important;
    margin: 0 !important;
  }

  @media (max-width: 700px) {
    .section-header-row .pub-search {
      width: 100% !important;
    }
  }
  
</style>

<script>
document.addEventListener("DOMContentLoaded", function () {
  const categories = ["topic", "method", "year", "other"];
  const active = { topic: null, method: null, year: null, other: null };
  const entries = document.querySelectorAll(".pub-entry");

  function getYearInterval(yearStr) {
    const y = parseInt(yearStr, 10);
    if (isNaN(y)) return "";
    const start = Math.floor((y - 1) / 5) * 5 + 1;
    const end = start + 4;
    return `${start}-${end}`;
  }

const maps = { topic: new Map(), method: new Map(), year: new Map(), other: new Map() };

  entries.forEach(entry => {
    const actions = entry.querySelector(".pub-actions");
    const tags = entry.querySelector(".pub-tags");
    if (actions && tags && !actions.parentElement.classList.contains("pub-meta-row")) {
      const row = document.createElement("div");
      row.className = "pub-meta-row";
      actions.parentNode.insertBefore(row, actions);
      row.appendChild(actions);
      row.appendChild(tags);
    }

    const interval = getYearInterval(entry.dataset.year);
    entry.dataset.yearInterval = interval;
    if (interval) {
      maps.year.set(interval, interval);
    }

    ["topic", "method", "other"].forEach(cat => {
      const raw = entry.dataset[cat] || "";
      raw.split(",").map(v => v.trim()).filter(Boolean).forEach(val => {
        if (!maps[cat].has(val)) {
          const btn = entry.querySelector(`.pub-tag-btn[data-cat="${cat}"][data-val="${val}"]`);
          maps[cat].set(val, btn ? btn.textContent.trim() : val);
        }
      });
    });
  });

  categories.forEach(cat => {
    const group = document.querySelector(`.filter-group[data-cat="${cat}"]`);
    const container = group.querySelector(".filter-pills");
    const items = Array.from(maps[cat].entries());

    if (items.length === 0) {
      group.style.display = "none";
      return;
    }

    items.sort((a, b) => cat === "year" ? b[0].localeCompare(a[0]) : a[1].localeCompare(b[1]));

    items.forEach(([val, label]) => {
      const btn = document.createElement("button");
      btn.type = "button";
      btn.className = "filter-pill";
      btn.dataset.cat = cat;
      btn.dataset.val = val;
      btn.textContent = label;
      container.appendChild(btn);
    });
  });

  function applyFilters() {
    entries.forEach(entry => {
      const listItem = entry.closest("li") || entry;
      const matches = categories.every(cat => {
        if (!active[cat]) return true;
        if (cat === "year") {
          return entry.dataset.yearInterval === active.year;
        }
        const vals = (entry.dataset[cat] || "").split(",").map(v => v.trim());
        return vals.includes(active[cat]);
      });
      listItem.style.display = matches ? "" : "none";
    });

    document.querySelectorAll(".filter-pill, .pub-tag-btn").forEach(btn => {
      const cat = btn.dataset.cat;
      btn.classList.toggle("active", active[cat] === btn.dataset.val);
    });
  }

  document.addEventListener("click", function (e) {
    const btn = e.target.closest(".filter-pill, .pub-tag-btn");
    if (btn) {
      const { cat, val } = btn.dataset;
      active[cat] = active[cat] === val ? null : val;
      applyFilters();
    }
  });

  document.getElementById("reset-filters").addEventListener("click", function () {
    categories.forEach(cat => active[cat] = null);
    applyFilters();
  });
});
</script>
{:/}

<div id="pubList">

<div class="section-card pub-section">
  <div class="section-header-row">
    <h2>Refereed Journal Articles</h2>
    <input type="text" class="pub-search" id="pubSearch" placeholder="Filter by title, author, or year...">
  </div>

{% bibliography --query @article %}

</div>

<div class="section-card pub-section">
<h2>Book Chapters</h2>

{% bibliography --query @incollection %}

</div>

<div class="section-card pub-section">
<h2>Refereed Conference Proceedings</h2>

{% bibliography --query @inproceedings %}

</div>

<div class="section-card pub-section">
<h2>Non-Refereed Publications</h2>

{% bibliography --query @misc %}

</div>

<div class="section-card pub-section">
<h2>Working Papers</h2>

{% bibliography --query @unpublished %}

</div>

</div>
