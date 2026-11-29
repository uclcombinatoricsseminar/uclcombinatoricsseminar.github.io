---
title: UCL Combinatorics Seminar
---

The University College London (UCL) Combinatorics Seminar is held on Mondays at 12:00 during term time.

The venue for seminars this term is **Room 204, 40 Bernard Street**.

To subscribe to the mailing list, please email Dr Alexey Pokrovskiy on _A [dot] Pokrovskiy [at] ucl [dot] ac [dot] uk_.

---

# Next Speaker
<br>
<ul class="post-list">
  {% assign today_num = 'now' | date: '%Y%m%d' %}
  {% for post in site.posts reversed %}
    {% assign post_num = post.date | date: '%Y%m%d' %}
    {% if post_num >= today_num %}
      <li>
        <h2>{{ post.title }} - <a href="{{ post.speaker-url }}" target=_blank>{{ post.speaker }}</a> ({{ post.speaker-uni }})</h2>
        <h2>{{ post.subtitle }}</h2>
        <br>
        <p>{{ post.excerpt }}</p>
        <br><br>
      </li>
      {% break %}
    {% endif %}
  {% endfor %}
</ul>
