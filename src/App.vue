<script setup>
import { onMounted, ref } from "vue";
import Navbar from "./components/layout/Navbar.vue";
import Footer from "./components/layout/Footer.vue";
import Hero from "./components/sections/Hero.vue";
import About from "./components/sections/About.vue";
import Skills from "./components/sections/Skills.vue";
import Projects from "./components/sections/Projects.vue";
import Education from "./components/sections/Education.vue";
import Contact from "./components/sections/Contact.vue";

const theme = ref("dark");

const vReveal = {
  mounted(el) {
    el.classList.add("reveal-section");

    const delay = Number(el.dataset.revealDelay || 0);
    el.style.transitionDelay = `${delay}ms`;

    const observer = new IntersectionObserver(
      (entries) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            window.setTimeout(() => {
              el.classList.add("is-visible");
            }, delay);
            observer.unobserve(el);
          }
        });
      },
      { threshold: 0.16 },
    );

    observer.observe(el);
  },
};

onMounted(() => {
  const savedTheme = localStorage.getItem("portfolio-theme");
  if (savedTheme) {
    theme.value = savedTheme;
  } else if (window.matchMedia("(prefers-color-scheme: dark)").matches) {
    theme.value = "dark";
  }
  applyTheme();
});

function applyTheme() {
  document.documentElement.classList.toggle("dark", theme.value === "dark");
  document.documentElement.setAttribute("data-theme", theme.value);
  localStorage.setItem("portfolio-theme", theme.value);
}

function toggleTheme() {
  theme.value = theme.value === "dark" ? "light" : "dark";
  applyTheme();
}
</script>

<template>
  <div
    class="min-h-screen bg-slate-50 text-slate-800 transition-colors duration-300 dark:bg-slate-950 dark:text-slate-100"
  >
    <Navbar :theme="theme" @toggle-theme="toggleTheme" />

    <main id="home">
      <Hero v-reveal data-reveal-delay="0" />
      <About v-reveal data-reveal-delay="120" />
      <div id="skills">
        <Skills v-reveal data-reveal-delay="180" />
      </div>
      <Projects v-reveal data-reveal-delay="220" />
      <div id="education">
        <Education v-reveal data-reveal-delay="260" />
      </div>
      <Contact v-reveal data-reveal-delay="320" />
    </main>

    <Footer />
  </div>
</template>
