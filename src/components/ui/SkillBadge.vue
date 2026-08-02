<script setup>
const props = defineProps({
  label: String,
});
</script>

<template>
  <span
    class="rounded-full border border-slate-200 px-3 py-2 text-sm text-slate-600 dark:border-slate-700 dark:text-slate-300"
  >
    {{ props.label }}
  </span>
</template>
