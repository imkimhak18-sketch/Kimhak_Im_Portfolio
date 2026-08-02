<script setup>
import heroImg from "../../assets/Profile.jpg";
</script>

<template>
  <section
    class="mx-auto grid max-w-6xl items-center gap-10 px-6 py-20 lg:grid-cols-[1.1fr_0.9fr] lg:px-8 lg:py-28"
  >
    <div class="flex flex-col justify-center text-center lg:text-left">
      <p
        class="mb-4 text-sm font-semibold uppercase tracking-[0.35em] text-violet-600 dark:text-violet-400"
      >
        Hello, I’m
      </p>
      <h1 class="text-4xl font-bold leading-tight sm:text-5xl lg:text-6xl">
        <span class="text-violet-600 dark:text-violet-400">Kimhak Im</span>
      </h1>
      <p class="mt-3 text-xl font-semibold text-slate-700 dark:text-slate-200">
        Software Developer
      </p>
      <p
        class="mt-6 max-w-2xl text-lg leading-8 text-slate-600 dark:text-slate-300"
      >
        I am a student who enjoys building web projects and learning new tools
        through real work and personal practice.
      </p>
      <div class="mt-8 flex flex-wrap gap-4">
        <a
          href="#projects"
          class="rounded-full bg-violet-600 px-5 py-3 font-medium text-white transition hover:bg-violet-700"
          >View My Work</a
        >
        <a
          href="#contact"
          class="rounded-full border border-slate-300 px-5 py-3 font-medium transition hover:border-violet-500 hover:text-violet-600 dark:border-slate-700 dark:hover:border-violet-400"
          >Contact Me</a
        >
      </div>
    </div>

    <div class="relative flex items-center justify-center">
      <div
        class="absolute inset-0 rounded-[2rem] bg-gradient-to-br from-violet-500/30 via-cyan-400/20 to-transparent blur-3xl"
      ></div>
      <div
        class="relative mx-auto w-full max-w-lg overflow-hidden rounded-[2rem] bg-transparent shadow-none"
      >
        <div
          class="flex h-[30rem] items-center justify-center overflow-hidden rounded-[2rem] bg-slate-100/80 dark:bg-slate-900/70"
        >
          <img
            :src="heroImg"
            alt="Kimhak portrait"
            class="h-full w-full object-cover object-center"
          />
        </div>
      </div>
    </div>
  </section>
</template>
