<script setup>
import heroImg from "../../assets/hero.png";
</script>

<template>
  <section id="about" class="mx-auto max-w-6xl px-6 py-16 lg:px-8">
    <div
      class="rounded-[2rem] border border-slate-200 bg-white/80 p-8 shadow-lg backdrop-blur dark:border-slate-800 dark:bg-slate-900/80 lg:p-10"
    >
      <div class="grid gap-8 lg:grid-cols-[1.2fr_0.8fr] lg:items-center">
        <div>
          <p
            class="text-sm font-semibold uppercase tracking-[0.35em] text-violet-600 dark:text-violet-400"
          >
            About Me
          </p>
          <h2 class="mt-3 text-3xl font-semibold sm:text-4xl">About Me</h2>
          <p
            class="mt-6 max-w-3xl text-lg leading-8 text-slate-600 dark:text-slate-300"
          >
            I am a Management Information Systems student who enjoys building
            practical web applications and solving problems along the way. I
            have worked on projects such as online tutoring platforms, movie
            booking systems, and simple games, and I am always trying to learn
            something new.
          </p>

          <div class="mt-8 grid gap-4 sm:grid-cols-2">
            <div
              class="rounded-2xl border border-slate-200 bg-slate-50 p-4 dark:border-slate-700 dark:bg-slate-800/60"
            >
              <p
                class="text-sm font-semibold text-violet-600 dark:text-violet-400"
              >
                Year 3, MIS
              </p>
              <p class="mt-1 text-slate-600 dark:text-slate-300">
                Paragon International University
              </p>
            </div>
            <div
              class="rounded-2xl border border-slate-200 bg-slate-50 p-4 dark:border-slate-700 dark:bg-slate-800/60"
            >
             
              <p class="mt-1 text-slate-600 dark:text-slate-300">
                Academic and personal work
              </p>
            </div>
            <div
              class="rounded-2xl border border-slate-200 bg-slate-50 p-4 dark:border-slate-700 dark:bg-slate-800/60"
            >
              <p
                class="text-sm font-semibold text-violet-600 dark:text-violet-400"
              >
                Languages
              </p>
              <p class="mt-1 text-slate-600 dark:text-slate-300">
                Khmer, English
              </p>
            </div>
            <div
              class="rounded-2xl border border-slate-200 bg-slate-50 p-4 dark:border-slate-700 dark:bg-slate-800/60"
            >
              <p
                class="text-sm font-semibold text-violet-600 dark:text-violet-400"
              >
                Based In
              </p>
              <p class="mt-1 text-slate-600 dark:text-slate-300">
                Phnom Penh, Cambodia
              </p>
            </div>
          </div>
        </div>
        <div class="flex justify-center lg:justify-end">
          <img
            :src="heroImg"
            alt="Kimhak portrait"
            class="h-72 w-72 rounded-[2rem] object-cover shadow-xl"
          />
        </div>
      </div>
    </div>
  </section>
</template>
