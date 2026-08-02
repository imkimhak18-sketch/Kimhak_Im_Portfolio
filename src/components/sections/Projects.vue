<script setup>
import { ref } from "vue";
import { projects } from "../../data/projects";

const selectedImage = ref(null);
const zoomLevel = ref(1);

function openImage(image) {
  selectedImage.value = image;
  zoomLevel.value = 1;
}

function closeImage() {
  selectedImage.value = null;
  zoomLevel.value = 1;
}

function zoomIn() {
  zoomLevel.value = Math.min(zoomLevel.value + 0.25, 3);
}

function zoomOut() {
  zoomLevel.value = Math.max(zoomLevel.value - 0.25, 1);
}
</script>

<template>
  <section id="projects" class="mx-auto max-w-6xl px-6 py-16 lg:px-8">
    <div class="mb-8">
      <p
        class="text-sm font-semibold uppercase tracking-[0.35em] text-violet-600 dark:text-violet-400"
      >
        Projects
      </p>
      <h2 class="mt-3 text-3xl font-semibold sm:text-4xl">
        Some things I’ve built
      </h2>
    </div>
    <div class="grid gap-6 lg:grid-cols-2">
      <article
        v-for="project in projects"
        :key="project.title"
        class="overflow-hidden rounded-[1.75rem] border border-slate-200 bg-white/80 shadow-md backdrop-blur transition hover:-translate-y-1 hover:shadow-xl dark:border-slate-800 dark:bg-slate-900/80"
      >
        <button
          type="button"
          class="block w-full text-left"
          @click="openImage(project.image)"
        >
          <img
            :src="project.image"
            :alt="project.title"
            class="h-48 w-full cursor-zoom-in object-cover transition duration-300 hover:scale-[1.02]"
          />
        </button>
        <div class="p-6">
          <h3 class="text-2xl font-semibold">{{ project.title }}</h3>
          <p
            class="mt-2 text-sm font-medium text-violet-600 dark:text-violet-400"
          >
            {{ project.subtitle }}
          </p>
          <p class="mt-3 text-slate-600 dark:text-slate-300">
            {{ project.description }}
          </p>
          <div class="mt-4 flex flex-wrap gap-2">
            <span
              v-for="tech in project.tech"
              :key="tech"
              class="rounded-full bg-violet-100 px-3 py-1 text-sm text-violet-700 dark:bg-violet-500/10 dark:text-violet-300"
              >{{ tech }}</span
            >
          </div>
        </div>
      </article>
    </div>

    <div
      v-if="selectedImage"
      class="fixed inset-0 z-[60] flex items-center justify-center bg-slate-950/85 px-4 py-6 backdrop-blur-sm"
      @click="closeImage"
    >
      <div
        class="relative flex h-full w-full max-w-6xl flex-col overflow-hidden rounded-[1.5rem] border border-white/10 bg-slate-900/95 shadow-2xl"
        @click.stop
      >
        <div
          class="flex items-center justify-between border-b border-white/10 px-4 py-3 text-sm text-slate-200"
        >
          <span>Project Preview</span>
          <div class="flex items-center gap-2">
            <button
              type="button"
              class="rounded-full border border-white/15 px-3 py-1 transition hover:bg-white/10"
              @click="zoomOut"
            >
              −
            </button>
            <span class="min-w-12 text-center"
              >{{ zoomLevel.toFixed(2) }}x</span
            >
            <button
              type="button"
              class="rounded-full border border-white/15 px-3 py-1 transition hover:bg-white/10"
              @click="zoomIn"
            >
              +
            </button>
            <button
              type="button"
              class="ml-2 rounded-full border border-white/15 px-3 py-1 transition hover:bg-white/10"
              @click="closeImage"
            >
              Close
            </button>
          </div>
        </div>

        <div class="flex-1 overflow-auto p-4">
          <img
            :src="selectedImage"
            alt="Project preview"
            class="mx-auto h-auto w-full max-w-full rounded-[1rem] object-contain transition-transform duration-200"
            :style="{ transform: `scale(${zoomLevel})` }"
          />
        </div>
      </div>
    </div>
  </section>
</template>
