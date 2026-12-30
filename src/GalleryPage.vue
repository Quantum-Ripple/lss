<script setup>
import SiteHeader from './components/SiteHeader.vue'
import SiteFooter from './components/SiteFooter.vue'
</script>

<template>
  <SiteHeader gallery />
  <main class="gallery-page">
    <section class="gallery-page-intro">
      <div class="section-wrap">
        <a class="gallery-back" href="/#home"><span aria-hidden="true">←</span> Back to our school</a>
        <div class="section-kicker">A little look around</div>
        <h1>Our <em>gallery.</em></h1>
        <p>School photos and videos will be shared here.</p>
        <nav class="gallery-page-links" aria-label="Gallery categories"><a href="#photos">Photos <span aria-hidden="true">↓</span></a><a href="#videos">Videos <span aria-hidden="true">↓</span></a></nav>
      </div>
    </section>
    <div class="gallery-page-content section-wrap">
      <section id="photos" class="gallery-photos" aria-labelledby="photos-title">
        <div class="gallery-page-section-heading"><h2 id="photos-title">Photos</h2></div>
        <p class="gallery-empty-state">No current photos yet.</p>
      </section>
      <section id="videos" class="gallery-videos" aria-labelledby="videos-title">
        <div class="gallery-page-section-heading"><h2 id="videos-title">Videos</h2></div>
        <p class="gallery-empty-state">No current videos yet.</p>
      </section>
    </div>
  </main>
  <SiteFooter />
</template>
