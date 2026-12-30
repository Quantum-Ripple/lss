<script setup>
import { ref } from 'vue'

const props = defineProps({ gallery: { type: Boolean, default: false } })
const menuOpen = ref(false)
const links = [
  { label: 'Our school', href: '#our-school' },
  { label: 'Learning', href: '#learning' },
  { label: 'School life', href: '#school-life' },
  { label: 'Gallery', href: '/gallery.html' },
  { label: 'Admissions', href: '#admissions' },
  { label: 'FAQs', href: '#faqs' },
]

function homeHref(anchor) {
  return props.gallery ? '/' + anchor : anchor
}

function closeMenu() {
  menuOpen.value = false
}
</script>

<template>
  <header class="site-header" @keydown.esc="closeMenu">
    <a class="brand" :href="homeHref('#home')" aria-label="Lukenya Springs Schools home" @click="closeMenu">
      <span class="brand-mark" aria-hidden="true"><span>LS</span><i></i></span>
      <span class="brand-name">Lukenya Springs <b>Schools</b></span>
    </a>
    <button class="menu-toggle" type="button" :aria-expanded="menuOpen" aria-label="Toggle navigation" aria-controls="primary-navigation" @click="menuOpen = !menuOpen"><span></span><span></span><span></span></button>
    <nav id="primary-navigation" class="nav-links" :class="{ 'nav-open': menuOpen }" aria-label="Main navigation">
      <a v-for="link in links" :key="link.href" :href="link.href.startsWith('#') ? homeHref(link.href) : link.href" :aria-current="gallery && link.href === '/gallery.html' ? 'page' : undefined" @click="closeMenu">{{ link.label }}</a>
      <a class="nav-cta" :href="homeHref('#admissions')" @click="closeMenu">Enquire about admission <span aria-hidden="true">↗</span></a>
    </nav>
  </header>
</template>
