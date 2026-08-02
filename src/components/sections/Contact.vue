<script setup>
const contacts = [
  {
    label: "Location",
    value: "Phnom Penh, Cambodia",
    href: "https://www.google.com/maps/search/phnom+penh",
  },
  {
    label: "Phone",
    value: "+855 766 055 918",
    href: "tel:+855766055918",
  },
  {
    label: "Email",
    value: "imkimhak18@gmail.com",
    href: "mailto:imkimhak18@gmail.com",
  },
  {
    label: "GitHub",
    value: "github.com/imkimhak18-sketch",
    href: "https://github.com/imkimhak18-sketch",
  },
  {
    label: "LinkedIn",
    value: "linkedin.com/in/kimhak-im-b56868370",
    href: "https://www.linkedin.com/in/kimhak-im-b56868370/",
  },
];
</script>

<template>
  <section id="contact" class="mx-auto max-w-6xl px-6 py-16 lg:px-8">
    <div
      class="rounded-[2rem] border border-slate-200 bg-gradient-to-br from-violet-600 via-indigo-500 to-cyan-500 p-8 text-white shadow-2xl lg:p-10"
    >
      <p
        class="text-sm font-semibold uppercase tracking-[0.35em] text-white/80"
      >
        Contact
      </p>
      <h2 class="mt-3 text-3xl font-semibold sm:text-4xl">Let’s connect</h2>
      <p class="mt-4 max-w-2xl text-lg text-white/90">
        If you want to talk about work, projects, or just say hello, feel free
        to reach out.
      </p>
      <div class="mt-8 grid gap-4 md:grid-cols-2">
        <a
          v-for="item in contacts"
          :key="item.label"
          :href="item.href"
          target="_blank"
          class="rounded-[1rem] border border-white/30 bg-white/10 px-4 py-3 transition hover:bg-white/20"
        >
          <p class="text-sm uppercase tracking-[0.25em] text-white/70">
            {{ item.label }}
          </p>
          <p class="mt-1 font-medium">{{ item.value }}</p>
        </a>
      </div>
    </div>
  </section>
</template>
