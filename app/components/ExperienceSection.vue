<script setup lang="ts">
const highlights = [
  'I entered and am currently studying at Caraga State University.',
  'Worked with a group to build RM Dormitel, a hotel booking website, and PreOrder Ani, a pre-ordering platform for farmers.',
]
</script>

<template>
  <section id="experience" class="px-4 py-20 sm:px-6">
    <div class="mx-auto max-w-6xl">
      <p class="section-label">Experience</p>
      <h2 class="section-title mt-2">What I’ve been doing</h2>

      <article class="glass-card mt-10 p-6 sm:p-8">
        <div class="flex flex-wrap items-baseline justify-between gap-2">
          <h3 class="font-display text-2xl font-bold">Information Technology Student</h3>
          <p class="text-sm font-bold uppercase tracking-wide text-accent-dark">Present</p>
        </div>
        <p class="mt-1 text-lg font-semibold text-ink-soft">Caraga State University</p>
        <ul class="mt-4 list-disc space-y-2 pl-5 text-ink-soft">
          <li v-for="item in highlights" :key="item">{{ item }}</li>
        </ul>
      </article>
    </div>
  </section>
</template>