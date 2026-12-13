<template>
  <section id="home" class="px-4 pb-24 pt-28 sm:px-6 md:pb-28 md:pt-36">
    <!-- On tablet/desktop this box has the same proportions as the blob (702 x 322) -->
    <div class="relative mx-auto max-w-6xl md:aspect-[702/322]">
      <img
        src="/images/shape.png"
        alt=""
        aria-hidden="true"
        class="absolute inset-0 h-full w-full object-fill drop-shadow-[8px_10px_10px_rgba(11,47,74,0.25)]"
      >

      <!-- Text: centered in the open part of the blob, with space before the photo -->
      <div
        class="fade-up relative flex flex-col items-center px-6 pb-4 pt-14 text-center sm:px-12 md:absolute md:inset-y-0 md:left-[11%] md:w-[60%] md:justify-center md:p-0"
      >
        <p class="font-display text-lg font-bold italic sm:text-xl lg:text-2xl">
          A gleeful greeting!<br>I am
        </p>
        <h1 class="name-shadow mt-3 font-display text-4xl font-extrabold leading-[1.05] sm:text-5xl md:mt-2 md:text-4xl lg:text-5xl xl:text-6xl">
          <span class="block">Angel Pola G.</span>
          <span class="block">Orajay</span>
        </h1>
        <p class="mt-3 text-base text-ink-soft md:hidden lg:block lg:text-lg">
          3rd Year IT Student · Caraga State University
        </p>
        <a
          href="#about"
          class="mt-5 inline-block rounded-full bg-ink px-6 py-2.5 font-semibold text-white transition hover:bg-accent-dark lg:px-7 lg:py-3"
        >
          Let’s know more about me
        </a>
      </div>

      <!-- Photo: clipped by the blob, with the head popping out over the top edge -->
      <div class="hero-photo pointer-events-none relative -mb-20 mt-6 md:absolute md:inset-x-0 md:bottom-0 md:top-[-10%] md:m-0">
        <img
          src="/images/profile.png"
          alt="Portrait of Angel Pola G. Orajay"
          class="mx-auto block h-80 w-auto sm:h-96 md:absolute md:right-[2%] md:top-[7%] md:mx-0 md:h-full"
        >
      </div>
    </div>
  </section>
</template>