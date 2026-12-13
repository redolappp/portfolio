<script setup lang="ts">
const projects = [
  {
    title: 'RM Dormitel',
    description:
      'A hotel booking website where customers can book a room online.',
    role: 'Helped develop the prototype, uploaded the project to GitHub and got it running.',
    tools: ['Figma', 'GitHub'],
    image: '/images/projects/rm-dormitel.png',
    imageAlt: 'Home page of the RM Dormitel booking website',
    link: 'https://www.figma.com/site/XpaZLAnGqCjkukYoVldPR5/FINAL-PROJECT?node-id=0-1&p=f&t=yOQV3wkMb7NKUOY0-0',
    linkLabel: 'View Figma prototype',
    external: true,
  },
  {
    title: 'PreOrder Ani',
    description:
      'A pre-ordering website where farmers upload their upcoming harvests and consumers can reserve them before harvest day.',
    role: 'Helped develop the front end.',
    tools: ['VS Code', 'GitHub', 'Vercel'],
    image: '/images/projects/preorder-ani.jpg',
    imageAlt: 'Home page of the PreOrder Ani website',
    link: 'https://preorderani-frontend.vercel.app/',
    linkLabel: 'Visit live site',
    external: true,
  },
  {
    title: 'Crochet Creations',
    description:
      'A collection of my handmade crochet pieces, made for fun and for the people I care about.',
    role: 'Designed and made everything myself.',
    tools: ['Crochet'],
    image: '/images/crochet/crochet-1.jpg',
    imageAlt: 'One of my crochet creations',
    link: '#crochet-gallery',
    linkLabel: 'See the gallery',
    external: false,
  },
]

const gallery = [1, 2, 3, 4, 5].map(number => ({
  src: `/images/crochet/crochet-${number}.jpg`,
  alt: `Crochet creation ${number}`,
}))

const selected = ref<{ src: string, alt: string } | null>(null)
</script>

<template>
  <section id="projects" class="px-4 py-20 sm:px-6">
    <div class="mx-auto max-w-6xl">
      <p class="section-label">Projects</p>
      <h2 class="section-title mt-2">Things I’ve made</h2>

      <!-- Projects -->
      <div class="mt-10 grid gap-8 md:grid-cols-2 lg:grid-cols-3">
        <article v-for="project in projects" :key="project.title" class="glass-card flex flex-col overflow-hidden">
          <img
            :src="project.image"
            :alt="project.imageAlt"
            class="aspect-[16/10] w-full bg-white/40 object-cover object-top"
            loading="lazy"
          >
          <div class="flex flex-1 flex-col p-6">
            <h3 class="font-display text-2xl font-bold">{{ project.title }}</h3>
            <p class="mt-3 text-ink-soft">{{ project.description }}</p>
            <p class="mt-3 text-sm"><span class="font-bold">My role:</span> {{ project.role }}</p>
            <ul class="mt-4 flex flex-wrap gap-2">
              <li v-for="tool in project.tools" :key="tool" class="tag">{{ tool }}</li>
            </ul>
            <div class="mt-auto pt-6">
              <a
                :href="project.link"
                :target="project.external ? '_blank' : undefined"
                :rel="project.external ? 'noopener noreferrer' : undefined"
                class="inline-block rounded-full bg-accent px-5 py-2.5 text-sm font-semibold text-white transition hover:bg-accent-dark"
              >
                {{ project.linkLabel }}
              </a>
            </div>
          </div>
        </article>
      </div>

      <!-- Crochet gallery -->
      <div id="crochet-gallery" class="mt-16 scroll-mt-20">
        <h3 class="font-display text-2xl font-bold">Crochet gallery</h3>
        <p class="mt-2 text-ink-soft">Click a picture to see it bigger.</p>
        <ul class="mt-5 grid grid-cols-2 gap-4 sm:grid-cols-3 lg:grid-cols-5">
          <li v-for="item in gallery" :key="item.src">
            <button
              type="button"
              class="block w-full overflow-hidden rounded-2xl bg-white/40 transition hover:-translate-y-1"
              :aria-label="`View ${item.alt}`"
              @click="selected = item"
            >
              <img :src="item.src" :alt="item.alt" class="aspect-square w-full object-cover" loading="lazy">
            </button>
          </li>
        </ul>
      </div>
    </div>

    <ImageLightbox v-if="selected" :src="selected.src" :alt="selected.alt" @close="selected = null" />
  </section>
</template>