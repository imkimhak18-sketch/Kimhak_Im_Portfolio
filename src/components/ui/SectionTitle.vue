<script setup>
defineProps({ eyebrow: String, title: String, headingId: String })
</script>

<template>
  <div class="section-title">
    <p v-if="eyebrow" class="eyebrow">{{ eyebrow }}</p>
    <h2 :id="headingId">{{ title }}</h2>
  </div>
</template>
