<script setup lang="ts">
const links = [
  { label: 'Home', id: 'home' },
  { label: 'About', id: 'about' },
  { label: 'Experience', id: 'experience' },
  { label: 'Skills', id: 'skills' },
  { label: 'Projects', id: 'projects' },
  { label: 'Certificates', id: 'certificates' },
  { label: 'Contact', id: 'contact' },
]

const active = useActiveSection(links.map(link => link.id))
const isOpen = ref(false)
</script>

<template>
  <header class="fixed inset-x-0 top-0 z-30 border-b border-white/60 bg-canvas/80 px-4 backdrop-blur sm:px-6">
    <div class="mx-auto flex max-w-6xl items-center justify-between py-3">
      <a href="#home" class="font-display text-xl font-bold italic tracking-wide sm:text-2xl">My Portfolio</a>

      <!-- Desktop links -->
      <nav aria-label="Main" class="hidden lg:block">
        <ul class="flex gap-1">
          <li v-for="link in links" :key="link.id">
            <a
              :href="`#${link.id}`"
              class="block rounded-full px-3 py-2 text-sm font-bold uppercase tracking-wide transition"
              :class="active === link.id ? 'bg-ink text-white' : 'hover:bg-white/50'"
              :aria-current="active === link.id ? 'true' : undefined"
            >
              {{ link.label }}
            </a>
          </li>
        </ul>
      </nav>

      <!-- Mobile menu button -->
      <button
        type="button"
        class="rounded-lg p-2 hover:bg-white/50 lg:hidden"
        aria-controls="mobile-nav"
        aria-label="Toggle menu"
        :aria-expanded="isOpen"
        @click="isOpen = !isOpen"
      >
        <svg v-if="!isOpen" class="size-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true">
          <path d="M4 6h16M4 12h16M4 18h16" />
        </svg>
        <svg v-else class="size-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true">
          <path d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </div>

    <!-- Mobile links -->
    <nav v-show="isOpen" id="mobile-nav" aria-label="Mobile" class="border-t border-white/60 pb-4 lg:hidden">
      <ul class="mt-2 flex flex-col gap-1">
        <li v-for="link in links" :key="link.id">
          <a
            :href="`#${link.id}`"
            class="block rounded-lg px-4 py-3 font-bold uppercase tracking-wide"
            :class="active === link.id ? 'bg-ink text-white' : 'hover:bg-white/50'"
            @click="isOpen = false"
          >
            {{ link.label }}
          </a>
        </li>
      </ul>
    </nav>
  </header>
</template>