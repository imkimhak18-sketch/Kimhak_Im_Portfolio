<script setup>
const props = defineProps({
  theme: {
    type: String,
    default: "dark",
  },
});

const emit = defineEmits(["toggle-theme"]);

const links = [
  { label: "About", href: "#about" },
  { label: "Skills", href: "#skills" },
  { label: "Projects", href: "#projects" },
  { label: "Education", href: "#education" },
  { label: "Contact", href: "#contact" },
];
</script>

<template>
  <header
    class="sticky top-0 z-50 border-b border-slate-200/70 bg-white/70 backdrop-blur dark:border-slate-800 dark:bg-slate-950/70"
  >
    <nav
      class="mx-auto flex max-w-6xl items-center justify-between px-6 py-4 lg:px-8"
    >
      <a href="#home" class="text-lg font-semibold tracking-wide">Kimhak Im</a>
      <div class="flex items-center gap-3 text-sm">
        <a
          v-for="link in links"
          :key="link.label"
          :href="link.href"
          class="hidden hover:text-violet-600 dark:hover:text-violet-400 sm:inline"
          >{{ link.label }}</a
        >
        <button
          type="button"
          class="rounded-full border border-slate-300 bg-white/80 px-3 py-2 text-sm font-medium text-slate-700 shadow-sm transition hover:border-violet-400 hover:text-violet-600 dark:border-slate-700 dark:bg-slate-900/80 dark:text-slate-200 dark:hover:border-violet-400 dark:hover:text-violet-400"
          @click="emit('toggle-theme')"
          :aria-label="props.theme === 'dark' ? 'Switch to light mode' : 'Switch to dark mode'"
        >
          {{ props.theme === "dark" ? "☀ Light" : "🌙 Dark" }}
        </button>
      </div>
    </nav>
  </header>
</template>
