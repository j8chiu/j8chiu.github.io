---
layout: homepage
---

<section class="content-section introduction" aria-labelledby="about-me">
  <h2 id="about-me">About</h2>
  <p class="intro-lead">I am a Ph.D. student in Data Science at <a href="https://www.stonybrook.edu/">Stony Brook University</a>, supervised by <a href="https://renaissance.stonybrookmedicine.edu/neurosurgery/mofakham-mikell-lab">Sima Mofakham</a> and <a href="https://sites.google.com/stonybrook.edu/petardjuric/">Petar M. Djurić</a>. My broad research interests include multimodal large language models (MLLMs), video understanding, agentic AI, motion analysis, and clinical applications of AI.</p>
  <p>My current work focuses on MLLM post-training, MLLM-based agents, LLM safety, and AI for ICU settings.</p>
  <p>Previously, I earned my M.S. in Data Science at the <a href="https://datascience.ucsd.edu/">Halıcıoğlu Data Science Institute, UC San Diego</a>, where I worked with <a href="https://www.tauhidurrahman.com/">Tauhidur Rahman</a> on event-based vision, synthetic event generation, and continuous motion estimation.</p>
  <p class="contact-note">For research inquiries, please <a href="mailto:{{ site.email }}">contact me by email</a>.</p>
</section>

{% assign scc = site.data.publications | where: "id", "student-curriculum" | first %}
{% assign pde_obs = site.data.publications | where: "id", "pde-obs" | first %}
<section id="iclr-2027" class="content-section announcement" aria-labelledby="news">
  <h2 id="news">News</h2>
  <ul class="news-list" role="list">
    <li>
      <time datetime="2026-12">Dec 2026</time>
      <div>
        <p><span aria-hidden="true">🎉</span> Our paper <a class="news-paper" href="{{ scc.openreview_url }}">Less Data, Better Timing&nbsp;(SCC)</a> was accepted to <strong>ICLR 2027!</strong></p>
        <p>In on-policy distillation, the value of supervision changes as a vision-language model learns. We introduce Student–Curriculum Coupling, in which the curriculum guides the student and the student’s progress determines which examples to use next. <a href="{{ scc.paper_url }}" aria-label="Read Less Data, Better Timing on arXiv">[arXiv]</a></p>
      </div>
    </li>
    <li>
      <time datetime="2026-12">Dec 2026</time>
      <div>
        <p><span aria-hidden="true">🎉</span> Congratulations to <a href="{{ site.data.author_links['Ruichen Xu'] }}">Ruichen&nbsp;Xu</a> and our collaborators on the acceptance of <a class="news-paper" href="{{ pde_obs.openreview_url }}">PDE-OBS</a> at <strong>ICLR 2027!</strong></p>
        <p>Our benchmark tests how well models reconstruct and forecast physical fields when the number or placement of sensors changes. We found that adding more sensors at test time does not always improve accuracy. <a href="{{ pde_obs.paper_url }}" aria-label="Read PDE-OBS on arXiv">[arXiv]</a></p>
      </div>
    </li>
  </ul>
</section>

{% include publication-list.html %}

<section class="content-section" aria-labelledby="experience">
  <h2 id="experience">Research experience</h2>
  <div class="timeline">
    {% for experience in site.data.profile.experience %}
    <article class="timeline-entry">
      <p class="entry-date">{{ experience.dates | escape }}</p>
      <div class="entry-detail">
        <h3>{{ experience.organization | escape }}</h3>
        <p class="entry-role">{{ experience.role | escape }} <span class="entry-institution">{{ experience.institution | escape }}</span></p>
        <p>{{ experience.focus | escape }}</p>
        <p class="entry-supervisor">{{ experience.supervisor_label | default: 'Supervisor' | escape }}: {{ experience.supervisor | escape }}</p>
      </div>
    </article>
    {% endfor %}
  </div>
</section>

{% include gallery.html %}

{% include visitor-map.html %}
