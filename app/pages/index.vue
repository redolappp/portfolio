<script setup lang="ts">
useHead({
  title: 'Angel Pola G. Orajay | Portfolio',
  htmlAttrs: { lang: 'en' },
  meta: [
    {
      name: 'description',
      content: 'Portfolio of Angel Pola G. Orajay, a 3rd year IT student at Caraga State University.',
    },
  ],
})
</script>

<template>
  <div>
    <HeroSection />
    <AboutSection />
    <ExperienceSection />
    <SkillsSection />
    <ProjectsSection />
    <CertificatesSection />
    <ContactSection />
  </div>
</template>