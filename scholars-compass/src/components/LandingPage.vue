<script setup>
const emit = defineEmits(['start-survey'])
</script>

<template>
  <div class="page-wrapper">
    <!-- ==================== HERO SECTION (SINGLE COLUMN) ==================== -->
    <section id="home" class="hero">
      <div
        class="hero-bg-photo"
        style="--bg-image: url('https://images.unsplash.com/photo-1541339907198-e08756dedf3f?auto=format&fit=crop&w=1400&q=80');"
      ></div>

      <h1 class="title">Scholar’s Compass</h1>

      <p class="tagline">“Dream it. Explore it. Find your future.”</p>

      <p class="description">
        Every great future starts with an important step. Scholar’s Compass is a student-centered
        platform that aims to guide aspiring college students in exploring different college courses
        and campuses that aligns with their interest, abilities, and aspirations. Discover your
        options, find the path that suits your goals and select your better future. Start creating
        your college journey with what your heart truly desires.
      </p>

      <button class="cta-button" @click="emit('start-survey')">Get Started</button>
    </section>
  </div>
</template>

<style scoped>
/* Base Page Container */
.page-wrapper {
  height: 100%;
  display: flex;
  flex-direction: column;
  background-color: #8b9ab1;
  color: #ffffff;
  font-family: Georgia, 'Times New Roman', serif;
}

/* ==================== HERO STYLES ==================== */
.hero {
  position:relative;
  flex: 1;
  width: 100%;
  margin: 0 auto;
  padding: 72px 24px 80px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: left;
  overflow: hidden;
}

.hero > *:not(.hero-bg-photo) {
  position: relative;
  z-index: 1;
}

.hero-bg-photo {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 90%;
  height: 100%;

  background-image: var(--bg-image);
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  opacity: 0.45;
  pointer-events: none;
  z-index: 0;

  /* Soft radial edge fade that blends into any background color */
  -webkit-mask-image: radial-gradient(
    ellipse at center,
    #98a9b1 30%,
    transparent 70%
  );
  mask-image: radial-gradient(
    ellipse at center,
    #d1d5db 30%,
    transparent 70%
  );
}

.title {
  font-size: clamp(3.1rem, 7.2vw, 5.1rem);
  font-weight: 700;
  margin: 0 0 12px;
  line-height: 1.1;
}

.tagline {
  font-size: clamp(1.35rem, 2.6vw, 1.75rem);
  font-style: italic;
  font-weight: 700;
  margin: 0 0 28px;
}

.description {
  width: 100%;
  max-width: 45rem;
  font-size: 1.4rem;
  line-height: 1.65;
  margin: 0 0 36px;
  text-align: justify;
}

.cta-button {
  background-color: #ffb300;
  color: #ffffff;
  border: none;
  border-radius: 999px;
  padding: 18px 26px;
  font-size: 1.4rem;
  font-family: Georgia, 'Times New Roman', serif;
  cursor: pointer;
  transition: background-color 0.2s ease, transform 0.1s ease;
}

.cta-button:hover {
  background-color: #db930d;
}

.cta-button:active {
  transform: scale(0.98);
}

</style>