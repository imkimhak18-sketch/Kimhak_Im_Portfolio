<script setup>
import { education } from "../../data/education";
</script>

<template>
  <section class="mx-auto max-w-6xl px-6 py-16 lg:px-8">
    <div class="mb-8">
      <p
        class="text-sm font-semibold uppercase tracking-[0.35em] text-violet-600 dark:text-violet-400"
      >
        Education
      </p>
      <h2 class="mt-3 text-3xl font-semibold sm:text-4xl">Education</h2>
    </div>
    <div class="space-y-6">
      <div
        v-for="item in education"
        :key="item.school"
        class="rounded-[1.5rem] border border-slate-200 bg-white/80 p-6 shadow-md backdrop-blur dark:border-slate-800 dark:bg-slate-900/80"
      >
        <p class="text-sm font-semibold text-violet-600 dark:text-violet-400">
          {{ item.period }}
        </p>
        <h3 class="mt-2 text-xl font-semibold">{{ item.school }}</h3>
        <p class="mt-2 text-slate-700 dark:text-slate-300">{{ item.degree }}</p>
        <p class="mt-3 text-slate-600 dark:text-slate-300">
          {{ item.details }}
        </p>
      </div>
    </div>
  </section>
</template>
