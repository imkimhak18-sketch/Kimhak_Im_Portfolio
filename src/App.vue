<script setup>
import { onMounted, onUnmounted, ref } from 'vue'
import Navbar from './components/layout/Navbar.vue'
import Footer from './components/layout/Footer.vue'
import Hero from './components/sections/Hero.vue'
import About from './components/sections/About.vue'
import Skills from './components/sections/Skills.vue'
import Projects from './components/sections/Projects.vue'
import Education from './components/sections/Education.vue'
import Contact from './components/sections/Contact.vue'

const theme = ref(document.documentElement.dataset.theme || 'light')
const main = ref(null)
let revealObserver

function toggleTheme() {
  theme.value = theme.value === 'dark' ? 'light' : 'dark'
  document.documentElement.dataset.theme = theme.value
  document.documentElement.classList.toggle('dark', theme.value === 'dark')
  try {
    localStorage.setItem('portfolio-theme', theme.value)
  } catch {
    // The current page still supports theme changes when storage is blocked.
  }
}

onMounted(() => {
  if (!('IntersectionObserver' in window)) return

  revealObserver = new IntersectionObserver(entries => {
    entries.filter(entry => entry.isIntersecting).forEach(entry => {
      entry.target.classList.add('section-enter')
      revealObserver.unobserve(entry.target)
    })
  }, { threshold: 0, rootMargin: '0px 0px -32px' })
  main.value.querySelectorAll('.section').forEach(section => revealObserver.observe(section))
})

onUnmounted(() => revealObserver?.disconnect())
</script>

<template>
  <a class="skip-link" href="#main">Skip to content</a>
  <Navbar :theme="theme" @toggle-theme="toggleTheme" />
  <main id="main" ref="main" tabindex="-1">
    <Hero />
    <Projects />
    <About />
    <Skills />
    <Education />
    <Contact />
  </main>
  <Footer />
</template>
