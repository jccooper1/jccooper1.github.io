---
layout: page
permalink: /publications/
title: publications
description: publications by Jianchong Chen in reverse chronological order.
nav: false
---

<!-- _pages/publications.md -->

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<h2 id="preprints">preprints</h2>

<div class="publications">

{% bibliography --group_by none --query @*[preprint=true]* %}

</div>

<h2 id="publications">publications</h2>

<div class="publications">

{% bibliography --query @*[preprint!=true]* %}

</div>
