---
layout: page
title: About
permalink: /about/
---

<div class="about-header">
  <div class="headshot">
    <img src="/assets/images/headshot.jpg" alt="Theo Teske">
  </div>
  <div class="bio">
    <h1>{{ site.data.bio.name }}</h1>
    <p class="lead">{{ site.data.bio.title }}</p>
    <div class="about-info">
      <div class="about-info-item">
        <i class="fas fa-university"></i>
        <span>{{ site.data.bio.university }}</span>
      </div>
      <div class="about-info-item">
        <i class="fas fa-envelope"></i>
        <a href="mailto:{{ site.data.bio.email }}">{{ site.data.bio.email }}</a>
      </div>
      <div class="about-info-item">
        <i class="fab fa-github"></i>
        <a href="https://github.com/{{ site.data.bio.github }}">@{{ site.data.bio.github }}</a>
      </div>
      <div class="about-info-item">
        <i class="fab fa-linkedin"></i>
        <a href="https://linkedin.com/in/{{ site.data.bio.linkedin }}">LinkedIn</a>
      </div>
    </div>
  </div>
</div>

## About Me

I'm a Computer Science M.S. candidate at the University of Minnesota. Prior to this, I earned dual B.S. degrees in Applied Mathematics and Economics from UCLA. My professional background spans machine learning engineering and generative AI. As a Generative AI Engineer at Reality AI, I architected scalable, low-latency LLM generation pipelines, implemented semantic search using vector embeddings, and deployed robust MLOps infrastructure. Previously, I developed real-time recommendation systems leveraging spatial and semantic search during my time with the UCLA Office of Advanced Research Computing. I enjoy blending my mathematical foundation with practical software engineering to build efficient, robust AI solutions.

## Education

### M.S. Computer Science
**University of Minnesota** | *2028 (expected)*

### B.S., Applied Mathematics and B.S., Economics (Double Major) 
**UCLA** | *2024*

## Technical Skills

<div class="skills-grid">
  <div class="skill-category">
    <h3><i class="fas fa-code"></i> Programming Languages</h3>
    <div class="skill-tags">
      <span class="skill-tag">C/C++</span>
      <span class="skill-tag">Python</span>
      <span class="skill-tag">JavaScript/TypeScript</span>
      <span class="skill-tag">SQL</span>
    </div>
  </div>

  <div class="skill-category">
    <h3><i class="fas fa-tools"></i> Frameworks & Tools</h3>
    <div class="skill-tags">
      <span class="skill-tag">LangGraph</span>
      <span class="skill-tag">LlamaIndex</span>
      <span class="skill-tag">FastAPI</span>
      <span class="skill-tag">Flask</span>
      <span class="skill-tag">NumPy</span>
      <span class="skill-tag">Pandas</span>
      <span class="skill-tag">PyTorch</span>
    </div>
  </div>
  
  <div class="skill-category">
    <h3><i class="fas fa-database"></i> Technologies</h3>
    <div class="skill-tags">
      <span class="skill-tag">Docker</span>
      <span class="skill-tag">Google Cloud Platform (GCP)</span>
      <span class="skill-tag">AWS</span>
      <span class="skill-tag">Git</span>
      <span class="skill-tag">Redis</span>
      <span class="skill-tag">PostgreSQL</span>
    </div>
  </div>
</div>

## Research Interests

My research centers on advancing foundational artificial intelligence and machine learning to accelerate scientific discovery and engineering design. Drawing on my background in scalable ML architectures and applied predictive modeling, I aim to develop robust frameworks for sequential decision-making under uncertainty. Specifically, I am interested in leveraging Bayesian optimization, safe reinforcement learning, and probabilistic modeling to tackle sample-efficient exploration across complex, high-dimensional design spaces.

## Projects

For a complete list of my projects, please visit my [projects page](/projects). You can also find my code on [GitHub](https://github.com/theoteske).

## Contact

I'm always interested in discussing research collaborations, internship opportunities, or interesting technical challenges. Feel free to reach out via [email](mailto:{{ site.data.bio.email }}) or connect on [LinkedIn](https://linkedin.com/in/{{ site.data.bio.linkedin }}).

## About This Site

This site is built with Jekyll and hosted on GitHub Pages. You can find my source code on [GitHub](https://github.com/theoteske/theoteske.github.io).