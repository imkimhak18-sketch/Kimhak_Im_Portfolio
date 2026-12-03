<script setup>
import { contacts } from '../../data/contact'
</script>

<template>
  <section id="contact" class="shell section" tabindex="-1" aria-labelledby="contact-title">
    <div class="contact-panel">
      <div>
        <p class="eyebrow">Contact</p>
        <h2 id="contact-title">Let’s get in touch.</h2>
        <p>I’m open to software development internships, project collaborations, and meeting people working in tech.</p>
        <a class="button primary" :href="contacts.email.href">{{ contacts.email.value }}</a>
      </div>
      <dl class="contact-links">
        <div v-for="item in [contacts.github, contacts.linkedin, contacts.phone, contacts.location]" :key="item.label">
          <dt>{{ item.label }}</dt>
          <dd><a :href="item.href">{{ item.value }}</a></dd>
        </div>
      </dl>
    </div>
  </section>
</template>
