<script setup lang="ts">
const education = [
  { level: 'College', school: 'Caraga State University', note: 'Information Technology · 3rd Year' },
  { level: 'Senior High School', school: 'Agusan National High School' },
  { level: 'High School', school: 'Agusan National High School' },
  { level: 'Elementary', school: 'Obrero Elementary School' },
]

const interests = [
  'Art and Illustration',
  'Handmade Crafts',
  'Listening to Music',
  'Watching Movies and Series',
  'Photography',
]

const hobbies = ['Crocheting', 'Drawing']
</script>

<template>
  <section id="about" class="px-4 py-20 sm:px-6">
    <div class="mx-auto max-w-5xl">
      <div class="text-center">
        <p class="section-label">About me</p>
        <h2 class="section-title mt-2">A little about me</h2>
      </div>

      <div class="mt-12 grid items-start gap-12 md:grid-cols-2">
        <div class="text-center">
          <p class="mx-auto max-w-lg text-lg leading-relaxed text-ink-soft">
            Hi! I’m a 3rd year IT student at Caraga State University. 
            I’m currently trying to explore the world of technology, starting with my journey as a student 
            and developing projects. When I’m not coding, you’ll find me crocheting or drawing.

          </p>

          <h3 class="mt-8 font-display text-xl font-bold">Interests</h3>
          <ul class="mt-3 flex flex-wrap justify-center gap-2">
            <li v-for="interest in interests" :key="interest" class="tag">{{ interest }}</li>
          </ul>

          <h3 class="mt-8 font-display text-xl font-bold">Hobbies</h3>
          <ul class="mt-3 flex flex-wrap justify-center gap-2">
            <li v-for="hobby in hobbies" :key="hobby" class="tag bg-ink! text-white!">{{ hobby }}</li>
          </ul>
        </div>

        <div class="justify-self-center">
          <h3 class="font-display text-xl font-bold">Educational background</h3>
          <ol class="relative mt-5 space-y-6 border-l-2 border-ink/30 pl-6">
            <li v-for="item in education" :key="item.level" class="relative">
              <span class="absolute -left-[1.9rem] top-1.5 size-3 rounded-full bg-accent ring-4 ring-canvas" />
              <p class="text-sm font-bold uppercase tracking-wide text-accent-dark">{{ item.level }}</p>
              <p class="text-lg font-semibold">{{ item.school }}</p>
              <p v-if="item.note" class="text-ink-soft">{{ item.note }}</p>
            </li>
          </ol>
        </div>
      </div>
    </div>
  </section>
</template>