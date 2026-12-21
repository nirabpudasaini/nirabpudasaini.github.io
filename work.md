---
layout: page
title: Work
permalink: /work/
---

Stories from the work itself: the problem, what I owned, what happened, and what it taught me. These are the projects behind the roles on my [About page]({{ site.baseurl }}/about/).

<div class="work-cards">
  {% assign stories = site.work | sort: "order" %}
  {% for story in stories %}
  <article class="post">
    <div class="story-meta">{{ story.employer }}</div>
    <h3><a href="{{ site.baseurl }}{{ story.url }}">{{ story.title }}</a></h3>
    <p>{{ story.summary }}</p>
    <a href="{{ site.baseurl }}{{ story.url }}" class="read-more">Read the story</a>
  </article>
  {% endfor %}
</div>

## Further reading

- [OpenStreetMap Revolutionizing Farming in Nepal]({{ site.baseurl }}/OpenStreetMap-Revolutionizing-Farming-in-Nepal/): farmers, students and a cooperative mapping crop pockets across three villages, 2016.
- [Open Source and Open Data's Role in Nepal Earthquake Relief]({{ site.baseurl }}/Open-Source-and-Open-Datas-Role-in-Nepal-Earthquake-Relief/): the 2016 field report behind the QuakeMap story.
- [Beginning of OSM Community in Bhutan]({{ site.baseurl }}/Beginning-of-OSM-Community-in-Bhutan/): the original 2016 post from the Bhutan work.
