<script setup lang="ts">
const email = 'angelpola.orajay@carsu.edu.ph'
</script>

<template>
  <section id="contact" class="px-4 py-20 sm:px-6">
    <div class="mx-auto max-w-6xl">
      <div class="text-center">
        <p class="section-label">Contact</p>
        <h2 class="section-title mt-2">Let’s get in touch</h2>
      </div>

      <ul class="mt-12 grid gap-6 md:grid-cols-3">
        <li class="glass-card flex flex-col items-center p-8 text-center">
          <span class="flex size-14 items-center justify-center rounded-full bg-ink text-white">
            <svg class="size-7" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <path d="M2.25 6.75c0 8.284 6.716 15 15 15h2.25a2.25 2.25 0 002.25-2.25v-1.372c0-.516-.351-.966-.852-1.091l-4.423-1.106c-.44-.11-.902.055-1.173.417l-.97 1.293c-.282.376-.769.542-1.21.38a12.035 12.035 0 01-7.143-7.143c-.162-.441.004-.928.38-1.21l1.293-.97c.363-.271.527-.734.417-1.173L6.963 3.102a1.125 1.125 0 00-1.091-.852H4.5A2.25 2.25 0 002.25 4.5v2.25z" />
            </svg>
          </span>
          <p class="mt-4 text-sm text-ink-soft">Phone</p>
          <a href="tel:09489577842" class="mt-1 text-lg font-semibold underline-offset-4 hover:underline">09489577842</a>
        </li>

        <li class="glass-card flex flex-col items-center p-8 text-center">
          <span class="flex size-14 items-center justify-center rounded-full bg-ink text-white">
            <svg class="size-7" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <path d="M18 2h-3a5 5 0 0 0-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 0 1 1-1h3z" />
            </svg>
          </span>
          <p class="mt-4 text-sm text-ink-soft">Facebook</p>
          <a
            href="https://www.facebook.com/pola.la0/"
            target="_blank"
            rel="noopener noreferrer"
            class="mt-1 text-lg font-semibold underline-offset-4 hover:underline"
          >
            Angel Pola Orajay
          </a>
        </li>

        <li class="glass-card flex flex-col items-center p-8 text-center">
          <span class="flex size-14 items-center justify-center rounded-full bg-ink text-white">
            <svg class="size-7" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <path d="M21.75 6.75v10.5a2.25 2.25 0 01-2.25 2.25h-15a2.25 2.25 0 01-2.25-2.25V6.75m19.5 0A2.25 2.25 0 0019.5 4.5h-15a2.25 2.25 0 00-2.25 2.25m19.5 0v.243a2.25 2.25 0 01-1.07 1.916l-7.5 4.615a2.25 2.25 0 01-2.36 0L3.32 8.91a2.25 2.25 0 01-1.07-1.916V6.75" />
            </svg>
          </span>
          <p class="mt-4 text-sm text-ink-soft">Email</p>
          <a :href="`mailto:${email}`" class="mt-1 break-all text-lg font-semibold underline-offset-4 hover:underline">{{ email }}</a>
        </li>
      </ul>
    </div>
  </section>
</template>