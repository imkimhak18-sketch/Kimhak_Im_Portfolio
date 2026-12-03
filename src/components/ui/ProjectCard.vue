<script setup>
import SkillBadge from './SkillBadge.vue'

defineProps({ project: { type: Object, required: true } })
defineEmits(['preview'])
</script>

<template>
  <article class="project-card">
    <button type="button" class="project-image" :aria-label="`Preview ${project.title} screenshot`" @click="$emit('preview', project)">
      <img :src="project.thumbnail" alt="" loading="lazy" decoding="async" />
      <span class="preview-icon" aria-hidden="true">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"><path d="M9 4H4v5m11-5h5v5M4 15v5h5m11-5v5h-5" /></svg>
      </span>
    </button>
    <div class="project-copy">
      <p class="project-type">{{ project.subtitle }}</p>
      <h3>{{ project.title }}</h3>
      <p>{{ project.description }}</p>
      <p v-if="project.contribution">{{ project.contribution }}</p>
      <div class="tags"><SkillBadge v-for="item in project.tech" :key="item" :label="item" /></div>
      <div v-if="project.github || project.demo" class="actions">
        <a v-if="project.github" :href="project.github">GitHub repository</a>
        <a v-if="project.demo" :href="project.demo">Live demo</a>
      </div>
    </div>
  </article>
</template>
