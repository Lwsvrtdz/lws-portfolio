<script setup lang="ts">
import {
  availabilityServices,
  contactLinks,
  experienceItems,
  footerLinks,
  navLinks,
  projectItems,
  skillCards,
} from '~/data/portfolio'

const siteUrl = useRuntimeConfig().public.siteUrl
const title = 'Louise Ishmael Virtudazo | Senior Fullstack Engineer'
const description = 'Senior Fullstack Engineer and AI Automation Engineer with 6+ years of experience in Laravel, Vue.js, n8n, and Zapier.'

useSeoMeta({
  title,
  description,
  ogTitle: title,
  ogDescription: description,
  ogType: 'website',
  ogSiteName: 'Louise Ishmael Virtudazo',
  ogUrl: siteUrl,
  ogImage: `${siteUrl}/og-image.png`,
  ogImageWidth: 1200,
  ogImageHeight: 630,
  ogImageAlt: 'Louise Ishmael Virtudazo, Senior Fullstack Engineer',
  twitterCard: 'summary_large_image',
})
</script>

<template>
  <div>
    <PortfolioNavbar :links="navLinks" />
    <main class="pt-16">
      <PortfolioHero />
      <PortfolioAvailability :services="availabilityServices" />
      <PortfolioProjects :projects="projectItems" />
      <PortfolioExperience :items="experienceItems" />
      <PortfolioSkills :cards="skillCards" />
      <PortfolioPhilosophy :points="philosophyPoints" />
      <PortfolioContact :links="contactLinks" />
    </main>
    <PortfolioFooter :links="footerLinks" />
  </div>
</template>
