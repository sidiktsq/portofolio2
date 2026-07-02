<script setup lang="ts">
useHead({
  title: 'SidikTsq | Fullstack Engineer',
  meta: [
    {
      name: 'description',
      content:
        "Hi! I'm SidikTsq, a Fullstack Engineer with a passion for frontend development. I use Nuxt and vue.",
    },
  ],
  script: [
    {
      src: 'https://cursor-party.colinlienard.partykit.dev/cursors.js',
      tagPosition: 'bodyClose',
    },
  ],
});
</script>

<template>
  <NuxtLayout name="page">
    <HomeHeroSection />
    <HomePortfolio />
    <HomeAbout />
    <HomeContact />
    <BaseFooter />
  </NuxtLayout>
</template>
