<script setup>
import { cloudSkills, skillGroups } from '../../data/skills'
import SectionTitle from '../ui/SectionTitle.vue'
import SkillBadge from '../ui/SkillBadge.vue'
</script>

<template>
  <section id="skills" class="shell section" tabindex="-1" aria-labelledby="skills-title">
    <SectionTitle title="Technical skills" heading-id="skills-title" />
    <div class="skills-grid">
      <div class="skill-group" v-for="group in skillGroups" :key="group.category">
        <h3>{{ group.category }}</h3>
        <div class="tags">
          <SkillBadge v-for="skill in group.skills" :key="skill" :label="skill" />
        </div>
      </div>
      <div class="skill-group">
        <h3>Working with others</h3>
        <p>Team collaboration, Agile teamwork, and communication in English.</p>
      </div>
    </div>
    <div class="cloud-panel">
      <div>
        <p class="eyebrow">Academic practice</p>
        <h3>Cloud computing and deployment</h3>
      </div>
      <dl>
        <div v-for="skill in cloudSkills" :key="skill.label">
          <dt>{{ skill.label }}</dt>
          <dd>{{ skill.detail }}</dd>
        </div>
      </dl>
    </div>
  </section>
</template>
