<script setup>
import { education } from '../../data/education'
import SectionTitle from '../ui/SectionTitle.vue'
</script>

<template>
  <section id="education" class="shell section education" tabindex="-1" aria-labelledby="education-title">
    <SectionTitle title="Education" heading-id="education-title" />
    <ol class="timeline">
      <li v-for="item in education" :key="item.school">
        <p class="timeline-date">{{ item.period }}</p>
        <h3>{{ item.school }}</h3>
        <p class="degree">{{ item.degree }}</p>
        <p>{{ item.details }}</p>
      </li>
    </ol>
  </section>
</template>
