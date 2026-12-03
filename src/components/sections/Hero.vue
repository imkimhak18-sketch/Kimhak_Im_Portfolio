<script setup>
import portrait from '../../assets/optimized/portrait.webp'
import { contacts } from '../../data/contact'
</script>

<template>
  <section id="home" class="shell hero" tabindex="-1" aria-labelledby="home-title">
    <div class="hero-copy">
      <p class="eyebrow status">Open to internships</p>
      <h1 id="home-title">Kimhak Im<span>.</span></h1>
      <p class="hero-role">Year 4 Management Information Systems student at Paragon International University</p>
      <p class="hero-intro">I build web applications and enjoy learning how they work from the interface to the server. I’m interested in software development, full-stack development, and cloud computing.</p>
      <div class="actions">
        <a href="#projects" class="button primary">Explore projects</a>
        <a href="#contact" class="button secondary">Get in touch</a>
      </div>
      <div class="hero-socials">
        <a :href="contacts.github.href">GitHub</a>
        <a :href="contacts.linkedin.href">LinkedIn</a>
      </div>
    </div>
    <figure class="portrait">
      <img :src="portrait" width="720" height="960" alt="Portrait of Kimhak Im" fetchpriority="high" />
      <figcaption>Phnom Penh, Cambodia</figcaption>
    </figure>
  </section>
</template>
