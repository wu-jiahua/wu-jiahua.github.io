---
layout: page
permalink: /students/
title: Students
description: "Ph.D. supervision and doctoral research collaborators of Jiahua Wu at Imperial Business School."
hide_header_description: true
nav: true
nav_order: 3
---

<section class="students-section">
  <h2>Ph.D. Supervision</h2>
  <ul class="student-list">
    {% for student in site.data.students.supervision %}
      {% include student_item.liquid student=student %}
    {% endfor %}
  </ul>
</section>

<section class="students-section">
  <h2>Doctoral Collaborators</h2>
  <ul class="student-list">
    {% for student in site.data.students.collaborators %}
      {% include student_item.liquid student=student %}
    {% endfor %}
  </ul>
</section>
