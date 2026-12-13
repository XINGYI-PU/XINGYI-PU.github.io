---
layout: about
title: about
permalink: /
subtitle: B.S. Candidate in Artificial Intelligence · Yonsei University

selected_papers: false
social: false
detail_pages_enabled: true

announcements:
  enabled: false
  scrollable: true
  limit: 5

latest_posts:
  enabled: false
  scrollable: true
  limit: 3
---

<div class="academic-home">
  <aside class="academic-profile" aria-label="Profile">
    <img class="profile-photo" src="{{ '/assets/img/xingyi-pu-portrait.png' | relative_url }}" alt="Portrait of Xingyi Pu" width="1024" height="1536" fetchpriority="high">
    <p class="profile-eyebrow">YONSEI UNIVERSITY</p>
    <h1 class="profile-name">Xingyi Pu</h1>
    <p class="profile-pronunciation">
      <span lang="zh-Hans">蒲兴弋</span>
      <span lang="zh-Latn-pinyin">Pú Xīngyì</span>
      <button
        type="button"
        aria-label="Play the Mandarin pronunciation of 蒲兴弋"
        title="Listen to the Mandarin pronunciation"
        onclick="const clip = document.getElementById('name-audio'); clip.currentTime = 0; clip.play()"
      >
        <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <path d="M11 4 5.5 9H2v6h3.5l5.5 5zM15 8a6 6 0 0 1 0 8M18 5a10 10 0 0 1 0 14"></path>
        </svg>
      </button>
    </p>
    <audio id="name-audio" preload="none" src="{{ '/assets/audio/xingyi-pu.wav' | relative_url }}"></audio>
    <p class="profile-role">B.S. Candidate<br>Artificial Intelligence</p>
    <p class="profile-affiliation">Yonsei University</p>

    <div class="profile-links">
      <a href="mailto:{{ site.data.socials.email }}">{{ site.data.socials.email }}</a>
      <a href="https://github.com/{{ site.data.socials.github_username }}">GitHub</a>
      <a href="https://www.linkedin.com/in/{{ site.data.socials.linkedin_username }}/" rel="me">LinkedIn</a>
      <a href="{{ site.data.socials.cv_pdf | relative_url }}">CV (PDF)</a>
    </div>

    <nav class="profile-index" aria-label="On this page">
      <p>On this page</p>
      <a href="#biography">Biography</a>
      <a href="#research-interests">Research interests</a>
      <a href="#selected-projects">Selected projects</a>
      <a href="#education">Education</a>
      <a href="#honors">Honors &amp; awards</a>
      <a href="#experience">Additional experience</a>
    </nav>

  </aside>

  <div class="academic-content">
    <section id="biography" aria-labelledby="biography-heading">
      <h2 id="biography-heading">Biography</h2>
      <p>
        I am an undergraduate studying <strong>Artificial Intelligence at Yonsei University</strong> in Seoul, South Korea.
        I am interested in how <strong>AI and the Internet of Things (AIoT)</strong> can help smart devices understand daily routines and support everyday health decisions.
      </p>
      <p>
        My independent project, {% if page.detail_pages_enabled %}<a href="{{ '/projects/00-smart-medication/' | relative_url }}">Medication Management for Patients and Caregivers</a>{% else %}Medication Management for Patients and Caregivers{% endif %},
        has two versions. The WeChat Mini Program turns a prescription photo into a draft plan for the patient to review.
        Mediary for Android, now in preview, schedules reminders directly on the phone.
      </p>
      <p>
        In my course project, {% if page.detail_pages_enabled %}<a href="{{ '/projects/01-rag-paper-qa/' | relative_url }}">Retrieval-Augmented Question Answering for Scientific Papers</a>{% else %}Retrieval-Augmented Question Answering for Scientific Papers{% endif %},
        I tested whether showing language models relevant passages improved their answers.
        {% if page.detail_pages_enabled %}Read more about my <a href="{{ '/research/' | relative_url }}">research interests and academic foundations</a>.{% endif %}
      </p>
      <p class="academic-invitation">
        I welcome research opportunities in AIoT, smart devices, and digital health.
      </p>
    </section>

    <section id="research-interests" aria-labelledby="research-heading">
      <h2 id="research-heading">Research interests</h2>
      <ul class="research-list">
        <li><strong>AIoT and smart devices.</strong> How can AI models combine sensor data and user feedback to understand daily routines?</li>
        <li><strong>Digital health.</strong> How can patients share medication records with caregivers while retaining control over what they share?</li>
        <li><strong>Personalized decision support.</strong> How can reminders adapt to changes in daily routines and remain easy to adjust?</li>
      </ul>
    </section>

    <section id="selected-projects" aria-labelledby="projects-heading">
      <h2 id="projects-heading">Selected projects</h2>
      <div class="project-list">
        {% assign selected_projects = site.projects | where: 'selected', true | sort: 'importance' %}
        {% for project in selected_projects %}
          {% assign version = site.projects | where: 'parent_project', project.url | first %}
          <article class="project-entry">
            <h3>{% if page.detail_pages_enabled %}<a href="{{ project.url | relative_url }}">{{ project.title }}</a>{% else %}{{ project.title }}{% endif %}</h3>
            <p>{{ project.description }}</p>
            <div class="project-links">
              {% if page.detail_pages_enabled %}<a href="{{ project.url | relative_url }}">Overview</a>{% endif %}
              {% if version %}
                <a href="{{ project.github }}">WeChat Mini Program <span aria-hidden="true">↗</span></a>
                <a href="{{ version.github }}">{{ version.title }} <span aria-hidden="true">↗</span></a>
              {% elsif project.github %}
                <a href="{{ project.github }}">Code <span aria-hidden="true">↗</span></a>
              {% endif %}
            </div>
          </article>
        {% endfor %}
      </div>
      {% if page.detail_pages_enabled %}<p class="section-more"><a href="{{ '/projects/' | relative_url }}">All projects <span aria-hidden="true">→</span></a></p>{% endif %}
    </section>

    <section id="education" aria-labelledby="education-heading">
      <h2 id="education-heading">Education</h2>
      <div class="academic-record">
        <div class="record-date">Sep. 2022–Present</div>
        <div class="record-body">
          <h3>Yonsei University</h3>
          <p>B.S. in Artificial Intelligence</p>
          <p>Expected graduation: August 2027</p>
        </div>
      </div>
    </section>

    <section id="honors" aria-labelledby="honors-heading">
      <h2 id="honors-heading">Honors &amp; awards</h2>
      <div class="academic-record">
        <div class="record-date">Autumn 2023</div>
        <div class="record-body"><p>Artificial Intelligence Faculty Support Scholarship</p></div>
      </div>
    </section>

    <section id="experience" aria-labelledby="experience-heading">
      <h2 id="experience-heading">Additional experience</h2>
      <div class="academic-record">
        <div class="record-date">Early 2025</div>
        <div class="record-body">
          <h3>Co-producer</h3>
          <p>Location Coordination · Short film <strong>《铜铃响了一整天》</strong></p>
          <p>Liangshan Yi Autonomous Prefecture</p>
          <p>
            I coordinated filming permissions and locations, local crew and resources, transportation and accommodation, stakeholder communication, and
            on-site logistics and safety.
          </p>
        </div>
      </div>
      <div class="academic-record">
        <div class="record-date">Summer 2023</div>
        <div class="record-body">
          <h3>Sichuan-Tibet Cycling Journey</h3>
          <p>Long-distance cycling · route318, China</p>
          <p>
            I completed over 2,000 km of long-distance, high-altitude cycling along route318 in 21 days.
          </p>
        </div>
      </div>
    </section>

  </div>
</div>
