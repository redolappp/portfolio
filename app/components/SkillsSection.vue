<script setup lang="ts">
const groups = [
  { title: 'Languages', items: ['HTML', 'CSS', 'JavaScript', 'C'] },
  { title: 'Frameworks', items: ['Vue', 'Nuxt', 'Tailwind CSS'] },
  { title: 'Tools', items: ['Figma', 'GitHub', 'VS Code', 'Vercel'] },
]
</script>

<template>
  <section id="skills" class="px-4 py-20 sm:px-6">
    <div class="mx-auto max-w-6xl">
      <p class="section-label">Skills</p>
      <h2 class="section-title mt-2">What I work with</h2>

      <div class="mt-10 grid gap-6 md:grid-cols-3">
        <div v-for="group in groups" :key="group.title" class="glass-card p-6">
          <h3 class="font-display text-xl font-bold">{{ group.title }}</h3>
          <ul class="mt-4 flex flex-wrap gap-2">
            <li v-for="item in group.items" :key="item" class="tag">{{ item }}</li>
          </ul>
        </div>
      </div>
    </div>
  </section>
</template>