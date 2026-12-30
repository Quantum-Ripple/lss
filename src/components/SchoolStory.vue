<script setup>
import { schoolStory } from '../schoolStory'
</script>

<template>
  <section id="meet-our-school" class="school-story-section" aria-labelledby="school-story-heading">
    <div class="section-wrap">
      <div class="section-heading story-heading">
        <div><div class="section-kicker">The people and purpose behind our school</div><h2 id="school-story-heading">Get to know<br /><em>our school.</em></h2></div>
        <a class="text-link" href="#admissions">Ask us about our school <span aria-hidden="true">↗</span></a>
      </div>

      <div class="school-story-grid">
        <article class="principal-welcome" aria-labelledby="principal-welcome-heading">
          <div class="principal-card-top"><span class="principal-kicker">A message from the principal</span><span class="principal-sun" aria-hidden="true">✳</span></div>
          <h3 id="principal-welcome-heading">A warm<br /><em>welcome.</em></h3>
          <p class="principal-message">{{ schoolStory.principal.welcome }}</p>
          <div class="principal-signature">
            <img v-if="schoolStory.principal.photo" :src="schoolStory.principal.photo" :alt="schoolStory.principal.name + ', Principal'" width="58" height="58" loading="lazy" />
            <span v-else class="principal-monogram" aria-hidden="true">LS</span>
            <div><p class="principal-name">{{ schoolStory.principal.name }}</p><p class="principal-role">Principal · Lukenya Springs Schools</p></div>
          </div>
        </article>

        <div class="school-story-details">
          <article class="story-info-card story-values" aria-labelledby="school-values-heading">
            <span class="story-card-symbol" aria-hidden="true">✿</span>
            <h3 id="school-values-heading">Our school values</h3>
            <ul class="school-values-list"><li v-for="value in schoolStory.values" :key="value.title"><h4>{{ value.title }}</h4><p>{{ value.description }}</p></li></ul>
          </article>
          <article class="story-info-card story-approach" aria-labelledby="learning-approach-heading">
            <span class="story-card-symbol" aria-hidden="true">✎</span>
            <h3 id="learning-approach-heading">Our learning approach</h3>
            <p class="story-body">{{ schoolStory.learningApproach }}</p>
          </article>
        </div>
      </div>

      <div class="school-story-community">
        <section class="story-community-card" aria-labelledby="parent-testimonials-heading">
          <div class="story-community-heading"><span class="story-community-mark" aria-hidden="true">♡</span><h3 id="parent-testimonials-heading">Parent testimonials</h3></div>
          <p v-if="schoolStory.testimonialsAreIllustrative" class="story-sample-note"></p>
          <div v-if="schoolStory.testimonials.length" class="story-entry-list"><blockquote v-for="testimonial in schoolStory.testimonials" :key="testimonial.attribution + testimonial.quote"><p>“{{ testimonial.quote }}”</p><footer>{{ testimonial.attribution }}</footer></blockquote></div>
        </section>
        <section class="story-community-card" aria-labelledby="school-achievements-heading">
          <div class="story-community-heading"><span class="story-community-mark story-achievement-mark" aria-hidden="true">✦</span><h3 id="school-achievements-heading">School achievements</h3></div>
          <p v-if="schoolStory.achievementsAreIllustrative" class="story-sample-note"></p>
          <ul v-if="schoolStory.achievements.length" class="story-entry-list story-achievements-list"><li v-for="achievement in schoolStory.achievements" :key="achievement.title + achievement.year"><h4>{{ achievement.title }} <span v-if="achievement.year">· {{ achievement.year }}</span></h4><p>{{ achievement.description }}</p></li></ul>
        </section>
      </div>
    </div>
  </section>
</template>
