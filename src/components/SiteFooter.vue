<script setup>
import { schoolContact, socialProfiles } from '../siteConfig'
</script>

<template>
  <footer class="site-footer">
    <div class="footer-main">
      <a class="brand footer-brand" href="/#home"><span class="brand-mark" aria-hidden="true"><span>LS</span><i></i></span><span class="brand-name">Lukenya Springs <b>Schools</b></span></a>
      <p>Big beginnings. Bright possibilities.</p>
      <a class="footer-whatsapp" :href="'https://wa.me/' + schoolContact.phone" target="_blank" rel="noopener noreferrer">WhatsApp the school <span aria-hidden="true">↗</span></a>
    </div>
    <div class="footer-details">
      <section class="footer-contact" aria-labelledby="footer-contact-title">
        <h2 id="footer-contact-title">Contact us</h2>
        <address>
          <p><span>Email</span><a :href="'mailto:' + schoolContact.email">{{ schoolContact.email }}</a></p>
          <p><span>Telephone</span><a :href="'tel:+' + schoolContact.phone">{{ schoolContact.phoneDisplay }}</a></p>
        </address>
      </section>
      <section class="footer-social" aria-labelledby="footer-social-title">
        <h2 id="footer-social-title">Stay connected</h2>
        <ul>
          <li v-for="profile in socialProfiles" :key="profile.name">
            <a v-if="profile.href" class="footer-social-profile" :href="profile.href" target="_blank" rel="noopener noreferrer"><span class="footer-social-icon" aria-hidden="true">{{ profile.mark }}</span>{{ profile.name }} <span aria-hidden="true">↗</span></a>
            <span v-else class="footer-social-profile"><span class="footer-social-icon" aria-hidden="true">{{ profile.mark }}</span>{{ profile.name }}</span>
          </li>
        </ul>
      </section>
      <section class="footer-map" aria-labelledby="footer-map-title">
        <h2 id="footer-map-title">Find us</h2>
        <iframe :src="schoolContact.mapsEmbedUrl" title="Lukenya Springs Schools location supplied by the school" width="500" height="190" loading="lazy" referrerpolicy="no-referrer-when-downgrade" allowfullscreen></iframe>
        <a class="footer-map-link" :href="schoolContact.mapsShareUrl" target="_blank" rel="noopener noreferrer">Open in Google Maps <span aria-hidden="true">↗</span></a>
      </section>
    </div>
    <div class="footer-bottom">
      <span>© {{ new Date().getFullYear() }} Lukenya Springs Schools</span>
      <a class="footer-credit" href="https://quantumripple.co.ke" target="_blank" rel="noopener noreferrer">Developed by <b>Quantum Ripple</b></a>
      <a href="#top">Back to top <span aria-hidden="true">↑</span></a>
    </div>
  </footer>
</template>
