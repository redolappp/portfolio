<script setup lang="ts">
const certificates = [
  {
    title: 'HTML Certificate',
    issuer: 'SoloLearn',
    src: '/images/certificates/sololearn-html.jpg',
  },
  {
    title: 'CSS Certificate',
    issuer: 'SoloLearn',
    src: '/images/certificates/sololearn-css.jpg',
  },
  {
    title: 'JavaScript Certificate',
    issuer: 'SoloLearn',
    src: '/images/certificates/sololearn-javascript.jpg',
  },
  {
    title: 'Certificate of Participation: Tinguha Volume 2 2026',
    issuer: 'CSU University Student Government · October 2, 2026',
    src: '/images/certificates/tinguha-2026.jpg',
  },
]

const selected = ref<{ src: string, alt: string } | null>(null)
</script>

<template>
  <section id="certificates" class="px-4 py-20 sm:px-6">
    <div class="mx-auto max-w-6xl">
      <p class="section-label">Certificates</p>
      <h2 class="section-title mt-2">Courses and events</h2>
      <p class="mt-2 text-ink-soft">Click a certificate to see it bigger.</p>

      <ul class="mt-8 grid gap-6 sm:grid-cols-2 lg:grid-cols-4">
        <li v-for="certificate in certificates" :key="certificate.title">
          <button
            type="button"
            class="glass-card flex h-full w-full flex-col overflow-hidden text-left transition hover:-translate-y-1"
            :aria-label="`View ${certificate.title}`"
            @click="selected = { src: certificate.src, alt: `${certificate.title}, ${certificate.issuer}` }"
          >
            <img
              :src="certificate.src"
              :alt="`${certificate.title}, ${certificate.issuer}`"
              class="aspect-[1754/1238] w-full shrink-0 object-cover"
              loading="lazy"
            >
            <span class="block p-4">
              <span class="block font-semibold">{{ certificate.title }}</span>
              <span class="mt-1 block text-sm text-ink-soft">{{ certificate.issuer }}</span>
            </span>
          </button>
        </li>
      </ul>
    </div>

    <ImageLightbox v-if="selected" :src="selected.src" :alt="selected.alt" @close="selected = null" />
  </section>
</template>