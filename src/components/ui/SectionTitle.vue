<script setup>
const props = defineProps({
  eyebrow: String,
  title: String,
});
</script>

<template>
  <div class="mb-8">
    <p
      class="text-sm font-semibold uppercase tracking-[0.35em] text-violet-600 dark:text-violet-400"
    >
      {{ props.eyebrow }}
    </p>
    <h2 class="mt-3 text-3xl font-semibold sm:text-4xl">
      {{ props.title }}
    </h2>
  </div>
</template>
