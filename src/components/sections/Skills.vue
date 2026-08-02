<script setup>
import { skillGroups } from "../../data/skills";
import SkillBadge from "../ui/SkillBadge.vue";
</script>

<template>
  <section class="mx-auto max-w-6xl px-6 py-16 lg:px-8">
    <div class="mb-8">
      <p
        class="text-sm font-semibold uppercase tracking-[0.35em] text-violet-600 dark:text-violet-400"
      >
        Skills
      </p>
      <h2 class="mt-3 text-3xl font-semibold sm:text-4xl">Skills & Tools</h2>
    </div>
    <div class="grid gap-6 md:grid-cols-2 xl:grid-cols-3">
      <div
        v-for="group in skillGroups"
        :key="group.category"
        class="rounded-[1.5rem] border border-slate-200 bg-white/80 p-6 shadow-md backdrop-blur dark:border-slate-800 dark:bg-slate-900/80"
      >
        <h3 class="text-xl font-semibold">{{ group.category }}</h3>
        <div class="mt-4 flex flex-wrap gap-2">
          <SkillBadge
            v-for="skill in group.skills"
            :key="skill"
            :label="skill"
          />
        </div>
      </div>
    </div>
  </section>
</template>
