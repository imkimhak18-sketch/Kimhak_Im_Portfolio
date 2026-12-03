<script setup>
import SectionTitle from '../ui/SectionTitle.vue'
</script>

<template>
  <section id="about" class="shell section about" tabindex="-1" aria-labelledby="about-title">
    <SectionTitle eyebrow="About me" title="What I’m working toward" heading-id="about-title" />
    <div class="about-grid">
      <div class="about-story">
        <p>I like making practical applications and figuring out what to do when something breaks. My academic and personal projects have taken me from tutoring and university management apps to Python games.</p>
        <p>Lately I’ve been learning how to deploy applications on Linux, connect them to a remote database, and manage the servers they run on. I’m looking for an internship where I can keep learning and contribute to a development team.</p>
      </div>
      <dl class="about-facts">
        <div><dt>Studying</dt><dd>Management Information Systems</dd></div>
        <div><dt>Current focus</dt><dd>Full-stack development and cloud deployment</dd></div>
        <div><dt>Languages</dt><dd>Khmer and English</dd></div>
      </dl>
    </div>
  </section>
</template>
