<script setup>
import { ref } from 'vue'
import heroLearning from './assets/hero-learning.webp'
import schoolLife from './assets/school-life.webp'
import earlyYears from './assets/early-years.webp'
import SiteHeader from './components/SiteHeader.vue'
import SiteFooter from './components/SiteFooter.vue'
import SchoolStory from './components/SchoolStory.vue'

const form = ref({ parentName: '', phone: '', childName: '', level: '', note: '' })
const submitAttempted = ref(false)
const stageOptions = ['Playgroup', 'PP1', 'PP2', 'Grade 1', 'Grade 2', 'Grade 3', 'Grade 4', 'Grade 5', 'Grade 6']
const whatsappNumber = '254724977266'
function sendEnquiry() {
  submitAttempted.value = true
  if (!form.value.parentName.trim() || !form.value.phone.trim() || !form.value.childName.trim() || !form.value.level) return

  const message = [
    'Hello Lukenya Springs Schools, I would like to enquire about admission.',
    '',
    'Parent/guardian name: ' + form.value.parentName.trim(),
    'Parent/guardian phone: ' + form.value.phone.trim(),
    'Child name: ' + form.value.childName.trim(),
    'Interested in: ' + form.value.level,
    form.value.note.trim() ? 'Question or note: ' + form.value.note.trim() : '',
  ].filter(Boolean).join('\n')

  window.open('https://wa.me/' + whatsappNumber + '?text=' + encodeURIComponent(message), '_blank', 'noopener,noreferrer')
}
</script>

<template>
  <SiteHeader />

  <main>
    <section id="home" class="hero section-wrap">
      <div class="hero-copy">
        <div class="eyebrow"><span class="sun-dot"></span> A bright place to begin</div>
        <h1>Big beginnings.<br /><em>Bright</em> possibilities.</h1>
        <p class="hero-lede">A happy place to learn, grow, make friends, and discover what you can do.</p>
        <div class="hero-actions">
          <a class="button button-dark" href="#admissions">Find their next step <span aria-hidden="true">↓</span></a>
          <a class="text-link" href="#learning">Explore learning <span aria-hidden="true">↗</span></a>
        </div>
        <div class="hero-proof"><span class="proof-icon">✳</span><p><b>Playgroup to Grade 6</b><br />A learning journey with room to grow.</p></div>
      </div>
      <div class="hero-visual">
        <div class="hero-orbit orbit-one"></div><div class="hero-orbit orbit-two"></div>
        <img class="hero-image" :src="heroLearning" alt="Children learning together in a bright classroom" fetchpriority="high" />
        <div class="float-card float-card-top"><span>Curiosity</span><b>starts here ✨</b></div>
        <div class="float-card float-card-bottom"><span class="smile">☺</span><b>Make room for wonder</b></div>
        <span class="hero-spark hero-spark-one" aria-hidden="true">✦</span><span class="hero-spark hero-spark-two" aria-hidden="true">✳</span>
      </div>
      <a class="scroll-cue" href="#our-school"><span></span> Take a little look around</a>
    </section>

    <section id="our-school" class="welcome-section">
      <div class="section-wrap welcome-grid">
        <div class="welcome-copy">
          <div class="section-kicker">Welcome to Lukenya Springs</div>
          <h2>A little wonder<br />can go a <em>long way.</em></h2>
          <p class="large-copy">The early years and primary school are full of firsts: new friends, new ideas, and the confidence to try.</p>
          <p class="body-copy">Lukenya Springs Schools welcomes children from Playgroup through Grade 6. Explore the learning stages, get a feel for school life, and ask the team what your child’s next step could look like.</p>
          <a class="button button-outline" href="#learning">See the learning journey <span aria-hidden="true">→</span></a>
        </div>
        <div class="welcome-art">
          <div class="image-frame early-frame"><img :src="earlyYears" alt="Young children exploring a creative classroom activity" loading="lazy" /></div>
          <div class="round-sticker"><span>learn</span><b>with joy</b><i>✦</i></div>
          <div class="scribble-circle" aria-hidden="true"></div>
        </div>
      </div>
    </section>

    <SchoolStory />

    <section id="learning" class="learning-section">
      <div class="section-wrap">
        <div class="section-heading learning-heading">
          <div><div class="section-kicker">A path for every growing mind</div><h2>Little steps.<br /><em>Lovely leaps.</em></h2></div>
          <p>From those first school days to the upper primary years, each stage brings new things to discover.</p>
        </div>
        <div class="stage-grid">
          <article class="stage-card tone-peach"><span class="stage-number">01</span><span class="stage-doodle">✿</span><div class="stage-bottom"><h3>Playgroup</h3><p>A joyful first step</p></div></article>
          <article class="stage-card tone-yellow"><span class="stage-number">02</span><span class="stage-doodle">☼</span><div class="stage-bottom"><h3>PP1</h3><p>Curiosity takes root</p></div></article>
          <article class="stage-card tone-mint"><span class="stage-number">03</span><span class="stage-doodle">✳</span><div class="stage-bottom"><h3>PP2</h3><p>Confidence grows</p></div></article>
          <article class="stage-card tone-lilac"><span class="stage-number">04</span><span class="stage-doodle">✦</span><div class="stage-bottom"><h3>Grade 1–3</h3><p>Building bright foundations</p></div></article>
          <article class="stage-card tone-blue"><span class="stage-number">05</span><span class="stage-doodle">〰</span><div class="stage-bottom"><h3>Grade 4–6</h3><p>Exploring new possibilities</p></div></article>
        </div>
        <div class="learning-foot"><span class="tiny-sun">✳</span><p>Looking for a particular grade? <a href="#admissions">Ask us about the right next step <span aria-hidden="true">↗</span></a></p></div>
      </div>
    </section>

    <section id="school-life" class="school-life section-wrap">
      <div class="life-intro">
        <div class="section-kicker">A school day full of possibility</div>
        <h2>Room to play.<br />Space to <em>become.</em></h2>
        <p>Every child’s school experience is made up of more than lessons. We want you to see the people, places, and everyday moments that make Lukenya Springs feel like Lukenya Springs.</p>
        <a class="text-link" href="#admissions">Ask us about school life <span aria-hidden="true">↗</span></a>
      </div>
      <div class="life-gallery">
        <figure class="gallery-main"><img :src="schoolLife" alt="Children playing together outdoors at school" loading="lazy" /><figcaption>Little moments. Big memories.</figcaption></figure>
        <div class="gallery-side"><div class="gallery-note note-yellow"><span>✎</span><h3>Try something new</h3><p>Learning, making, asking, and imagining.</p></div><div class="gallery-note note-purple"><span>♡</span><h3>Grow together</h3><p>Friends, shared moments, and new confidence.</p></div></div>
      </div>
    </section>

    <section class="parent-section">
      <div class="section-wrap parent-inner"><div class="parent-sticker" aria-hidden="true">✿</div><div class="parent-copy"><div class="section-kicker">For the grown-ups, too</div><h2>Choosing a school is<br />a big <em>little moment.</em></h2></div><p>Ask the questions on your mind, learn about the school, and take the time you need to decide what feels right for your child.</p><a class="button button-light" href="#faqs">What parents ask <span aria-hidden="true">↓</span></a></div>
    </section>

    <section id="admissions" class="admissions-section section-wrap">
      <div class="admissions-copy"><div class="section-kicker">Let’s start with a hello</div><h2>Tell us about<br />your <em>little one.</em></h2><p>Share a few details and your WhatsApp app will open with an admission enquiry ready to send to the school.</p><div class="admissions-steps"><div><b>01</b><span>Tell us who you are</span></div><div><b>02</b><span>Choose a learning stage</span></div><div><b>03</b><span>Send your enquiry on WhatsApp</span></div></div><p class="form-disclaimer">This sends an enquiry to the school. It is not a completed application or confirmed place.</p></div>
      <form class="admissions-form" @submit.prevent="sendEnquiry" novalidate>
        <div class="form-head"><span class="form-sun">✳</span><h3>Admission enquiry</h3><p>We’ll help you take the next step.</p></div>
        <label for="parent-name">Your name <span>*</span></label><input id="parent-name" v-model="form.parentName" autocomplete="name" placeholder="Parent or guardian name" :aria-invalid="submitAttempted && !form.parentName.trim()" required />
        <div class="form-row"><div><label for="parent-phone">Your phone number <span>*</span></label><input id="parent-phone" v-model="form.phone" type="tel" autocomplete="tel" placeholder="e.g. 07xx xxx xxx" :aria-invalid="submitAttempted && !form.phone.trim()" required /></div><div><label for="child-name">Child’s name <span>*</span></label><input id="child-name" v-model="form.childName" placeholder="Child’s name" :aria-invalid="submitAttempted && !form.childName.trim()" required /></div></div>
        <label for="learning-stage">Interested learning stage <span>*</span></label><select id="learning-stage" v-model="form.level" :aria-invalid="submitAttempted && !form.level" required><option disabled value="">Choose a stage</option><option v-for="stage in stageOptions" :key="stage">{{ stage }}</option></select>
        <label for="parent-note">Anything you’d like to ask? <small>Optional</small></label><textarea id="parent-note" v-model="form.note" rows="3" placeholder="Tell us what you would like to know..."></textarea>
        <p v-if="submitAttempted && (!form.parentName.trim() || !form.phone.trim() || !form.childName.trim() || !form.level)" class="form-error" role="alert">Please complete the required fields to prepare your WhatsApp enquiry.</p>
        <button class="button button-whatsapp" type="submit"><span class="whatsapp-mark" aria-hidden="true">◉</span> Continue in WhatsApp <span aria-hidden="true">↗</span></button>
        <p class="privacy-note">Your details are placed into a WhatsApp message for you to review and send.</p>
      </form>
    </section>

    <section id="faqs" class="faq-section">
      <div class="section-wrap faq-grid"><div class="faq-heading"><div class="section-kicker">A few helpful answers</div><h2>Questions parents<br /><em>often ask.</em></h2><p>Don’t see your question? Send it to the school and they can give you the latest details.</p><a class="text-link" href="#admissions">Ask another question <span aria-hidden="true">↗</span></a></div><div class="faq-list">
        <details><summary>Which learning stages are available? <span>+</span></summary><p>Lukenya Springs Schools offers Playgroup, PP1, PP2, and Grade 1 through Grade 6.</p></details>
        <details><summary>How do I ask about admission? <span>+</span></summary><p>Fill in the enquiry form above. It opens WhatsApp with your details and question ready for you to review and send.</p></details>
        <details><summary>Can I visit the school? <span>+</span></summary><p>Use the enquiry form to ask the school about arranging a visit and the best time to come.</p></details>
        <details><summary>Where can I find current fees and requirements? <span>+</span></summary><p>Fees and admission requirements can change. Ask the school directly so you receive the current information for your child’s stage.</p></details>
        <details><summary>Does the school offer transport, meals, or other activities? <span>+</span></summary><p>Ask the school about the services currently available and what applies to your child’s stage.</p></details>
      </div></div>
    </section>

    <section class="final-hello"><div class="final-sun" aria-hidden="true">✳</div><div class="section-kicker">A bright next step</div><h2>Let their story<br />start <em>somewhere.</em></h2><a class="button button-dark" href="#admissions">Start an admission enquiry <span aria-hidden="true">↑</span></a></section>
  </main>

  <SiteFooter />
</template>
