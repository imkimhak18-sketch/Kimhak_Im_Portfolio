<script setup>
import { nextTick, onMounted, onUnmounted, ref } from 'vue'

defineProps({ theme: { type: String, required: true } })
defineEmits(['toggle-theme'])

const links = [
  { id: 'projects', label: 'Projects' },
  { id: 'about', label: 'About' },
  { id: 'skills', label: 'Skills' },
  { id: 'education', label: 'Education' },
  { id: 'contact', label: 'Contact' },
]
const active = ref('home')
const menuOpen = ref(false)
const menuButton = ref(null)
let sections = []
let frame = 0

function syncSection() {
  frame = 0
  const scrolledToEnd = window.scrollY > 0 &&
    window.scrollY + window.innerHeight >= document.documentElement.scrollHeight - 2
  active.value = scrolledToEnd
    ? 'contact'
    : sections.findLast(section => section.getBoundingClientRect().top <= 140)?.id ?? 'home'
}

function scheduleSync() {
  if (!frame) frame = requestAnimationFrame(syncSection)
}

async function toggleMenu() {
  menuOpen.value = !menuOpen.value
  if (menuOpen.value) {
    await nextTick()
    document.querySelector('#site-links a')?.focus()
  }
}

function closeMenu(restoreFocus = false) {
  if (!menuOpen.value) return
  menuOpen.value = false
  if (restoreFocus) menuButton.value?.focus()
}

onMounted(() => {
  sections = ['home', ...links.map(link => link.id)].map(id => document.getElementById(id))
  syncSection()
  window.addEventListener('scroll', scheduleSync, { passive: true })
  window.addEventListener('resize', scheduleSync)
})

onUnmounted(() => {
  cancelAnimationFrame(frame)
  window.removeEventListener('scroll', scheduleSync)
  window.removeEventListener('resize', scheduleSync)
})
</script>

<template>
  <header class="site-header" @keydown.esc="closeMenu(true)">
    <nav class="shell nav" aria-label="Main navigation">
      <a class="brand" href="#home" @click="closeMenu()">
        <span class="monogram" aria-hidden="true">KI</span>
        <span>Kimhak Im</span>
      </a>
      <div id="site-links" class="nav-links" :class="{ 'is-open': menuOpen }">
        <a v-for="link in links" :key="link.id" :href="`#${link.id}`" :aria-current="active === link.id ? 'location' : undefined" @click="closeMenu()">
          {{ link.label }}
        </a>
      </div>
      <div class="nav-controls">
        <button type="button" class="icon-button" :aria-label="theme === 'dark' ? 'Switch to light mode' : 'Switch to dark mode'" @click="$emit('toggle-theme')">
          <svg v-if="theme === 'dark'" aria-hidden="true" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.65" stroke-linecap="round">
            <circle cx="12" cy="12" r="4" /><path d="M12 2v2m0 16v2M2 12h2m16 0h2M5 5l1.5 1.5m11 11L19 19m0-14-1.5 1.5m-11 11L5 19" />
          </svg>
          <svg v-else aria-hidden="true" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.65" stroke-linejoin="round">
            <path d="M20.8 14.3A9 9 0 0 1 9.7 3.2a9 9 0 1 0 11.1 11.1Z" />
          </svg>
        </button>
        <button ref="menuButton" type="button" class="icon-button menu-button" :aria-expanded="menuOpen" :aria-label="menuOpen ? 'Close menu' : 'Open menu'" aria-controls="site-links" @click="toggleMenu">
          <svg aria-hidden="true" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.65" stroke-linecap="round">
            <path v-if="menuOpen" d="m6 6 12 12M18 6 6 18" />
            <path v-else d="M4 7h16M4 12h16M4 17h16" />
          </svg>
        </button>
      </div>
    </nav>
  </header>
</template>
