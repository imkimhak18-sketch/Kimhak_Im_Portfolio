<script setup>
import { computed, nextTick, ref } from 'vue'
import { projects } from '../../data/projects'
import ProjectCard from '../ui/ProjectCard.vue'
import SectionTitle from '../ui/SectionTitle.vue'

const categories = ['All', 'Web apps', 'Games']
const category = ref(categories[0])
const featured = projects.filter(project => project.featured)
const otherProjects = computed(() => projects.filter(project =>
  !project.featured && (category.value === categories[0] || project.category === category.value),
))
const dialog = ref(null)
const selected = ref(null)
const zoom = ref(1)

async function openPreview(project) {
  selected.value = project
  zoom.value = 1
  await nextTick()
  if (dialog.value && !dialog.value.open) dialog.value.showModal()
}
</script>

<template>
  <section id="projects" class="shell section" tabindex="-1" aria-labelledby="projects-title">
    <SectionTitle eyebrow="Selected work" title="Featured projects" heading-id="projects-title" />
    <div class="project-grid featured-grid">
      <ProjectCard v-for="project in featured" :key="project.id" :project="project" @preview="openPreview" />
    </div>

    <div class="project-toolbar">
      <h3>More projects</h3>
      <div class="filters" role="group" aria-label="Filter project archive">
        <button v-for="item in categories" :key="item" type="button" :aria-pressed="category === item" @click="category = item">
          {{ item }}
        </button>
      </div>
    </div>
    <p class="sr-only" role="status">{{ otherProjects.length }} projects in this view</p>
    <div class="project-grid archive-grid">
      <ProjectCard v-for="project in otherProjects" :key="project.id" :project="project" @preview="openPreview" />
    </div>

    <dialog ref="dialog" class="project-dialog" aria-labelledby="preview-title" @click.self="dialog.close()" @close="selected = null">
      <div v-if="selected" class="dialog-content">
        <div class="dialog-bar">
          <h3 id="preview-title">{{ selected.title }}</h3>
          <div class="dialog-actions">
            <button type="button" aria-label="Zoom out" :disabled="zoom <= 1" @click="zoom -= .25">−</button>
            <output>{{ Math.round(zoom * 100) }}%</output>
            <button type="button" aria-label="Zoom in" :disabled="zoom >= 3" @click="zoom += .25">+</button>
            <button type="button" autofocus @click="dialog.close()">Close</button>
          </div>
        </div>
        <div class="preview-scroll" tabindex="0" role="region" aria-label="Scrollable project screenshot">
          <img :src="selected.preview" :alt="selected.alt" :style="{ width: `${zoom * 100}%` }" />
        </div>
      </div>
    </dialog>
  </section>
</template>
