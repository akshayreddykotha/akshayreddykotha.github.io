---
layout: splash
title: "Works Test"
permalink: /works1/
excerpt: 'Test page for category filter on feature rows.'
feature_row:
  - category: "Data Engineering"
    title: "Batch-based Data Ingestion and Processing Pipeline"
    excerpt: "End-to-end AWS pipeline for ingesting and analyzing video analytics data."
    url: "https://github.com/akshayreddykotha/wistia-video-analytics"
    btn_class: "btn--primary"
    btn_label: "View project"
  - category: "Data Science"
    title: "SQL Data Exploration on Jupyter"
    excerpt: "A simple initiative to setup an environment locally and query. You also have some basic clauses covered in the blog."
    url: "/sql-querying-jupyter/"
    btn_class: "btn--primary"
    btn_label: "Learn more"

---

<div class="works-filter">
  <label for="works-category-select">Category</label>
  <select id="works-category-select" class="works-filter__select">
    <option value="Data Engineering" selected>Data Engineering</option>
    <option value="Analytics Engineering">Analytics Engineering</option>
    <option value="Data Science">Data Science</option>
    <option value="">Show all</option>
  </select>
</div>

{% include feature_row %}

<style>
.works-filter {
  float: right;
  max-width: 280px;
  margin: 0 0 1.5em 1.5em;
  text-align: right;
}
.works-filter label {
  display: block;
  font-weight: 700;
  margin-bottom: 0.35em;
}
.works-filter__select {
  width: 100%;
  max-width: 280px;
}
@media (max-width: 768px) {
  .works-filter {
    float: none;
    text-align: left;
    margin-left: 0;
  }
}
</style>

<script>
document.addEventListener('DOMContentLoaded', function() {
  var select = document.getElementById('works-category-select');
  function filterWorks() {
    var value = select.value;
    document.querySelectorAll('.feature__wrapper .feature__item').forEach(function(item) {
      var itemCategory = item.getAttribute('data-category') || '';
      item.style.display = (!value || itemCategory === value) ? '' : 'none';
    });
  }
  select.addEventListener('change', filterWorks);
  filterWorks();
});
</script>
