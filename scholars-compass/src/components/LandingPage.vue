<script setup>
const emit = defineEmits(['start-survey'])
</script>

<template>
  <div class="page-wrapper">
    <section id="home" class="hero">
      <div
        class="hero-bg-photo"
        style="--bg-image: url('https://images.unsplash.com/photo-1541339907198-e08756dedf3f?auto=format&fit=crop&w=1400&q=80');"
      ></div>
      <div class="hero-overlay"></div>

      <div class="hero-content">
        <div class="eyebrow">
          <span class="eyebrow-dot"></span>
          Find the future that fits you
        </div>

        <h1 class="title">
          Your next chapter
          <span>starts here.</span>
        </h1>

        <p class="tagline">Explore. Compare. Choose with confidence.</p>

        <p class="description">
          Discover college courses and campuses across Batangas and CALABARZON based on what
          interests you, what you do best, and where you want to go.
        </p>

        <div class="hero-actions">
          <button class="cta-button" type="button" @click="emit('start-survey')">
            Find my college
            <svg viewBox="0 0 20 20" aria-hidden="true">
              <path d="M4 10h11M11 5l5 5-5 5" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" />
            </svg>
          </button>
          <a class="secondary-link" href="#map-section">
            Explore the map
            <span aria-hidden="true">↓</span>
          </a>
        </div>

        <div class="hero-points" aria-label="Scholar's Compass features">
          <div class="hero-point">
            <strong>Personalized</strong>
            <span>Course guidance</span>
          </div>
          <div class="point-divider"></div>
          <div class="hero-point">
            <strong>Local</strong>
            <span>College options</span>
          </div>
          <div class="point-divider"></div>
          <div class="hero-point">
            <strong>Clear</strong>
            <span>Easy comparisons</span>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<style scoped>
/* Base Page Container */
.page-wrapper {
  height: 100%;
  display: flex;
  flex-direction: column;
  color: #ffffff;
  font-family: Inter, system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
}

.hero {
  position: relative;
  flex: 1;
  width: 100%;
  min-height: 620px;
  margin: 0 auto;
  padding: clamp(48px, 7vw, 84px);
  display: flex;
  align-items: flex-start;
  justify-content: center;
  overflow: hidden;
  border-radius: 28px;
  background: #24304f;
  box-shadow: 0 24px 60px rgba(27, 38, 68, 0.22);
}

.hero > *:not(.hero-bg-photo):not(.hero-overlay) {
  position: relative;
  z-index: 1;
}

.hero-bg-photo {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  background-image: var(--bg-image);
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  z-index: 0;
}

.hero-overlay {
  position: absolute;
  inset: 0;
  z-index: 0;
  background:
    linear-gradient(90deg, rgba(31, 41, 71, 0.98) 0%, rgba(31, 41, 71, 0.88) 48%, rgba(31, 41, 71, 0.28) 100%);
}

.hero-content {
  width: 100%;
  max-width: 680px;
  margin-right: auto;
}

.eyebrow {
  width: fit-content;
  display: flex;
  align-items: center;
  gap: 9px;
  margin-bottom: 22px;
  padding: 8px 12px;
  border: 1px solid rgba(255, 255, 255, 0.22);
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.09);
  backdrop-filter: blur(10px);
  color: #f8fafc;
  font-size: 0.78rem;
  font-weight: 800;
  letter-spacing: 0.11em;
  text-transform: uppercase;
}

.eyebrow-dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: #fbbf24;
  box-shadow: 0 0 0 4px rgba(251, 191, 36, 0.16);
}

.title {
  max-width: 680px;
  font-family: Georgia, 'Times New Roman', serif;
  font-size: clamp(3.2rem, 4.8vw, 4.65rem);
  font-weight: 700;
  margin: 0 0 12px;
  line-height: 0.98;
  letter-spacing: -0.045em;
}

.title span {
  display: block;
  color: #fbbf24;
}

.tagline {
  font-size: clamp(1.08rem, 1.7vw, 1.38rem);
  font-weight: 700;
  margin: 18px 0 14px;
  color: #ffffff;
}

.description {
  max-width: 540px;
  font-size: clamp(1rem, 1.25vw, 1.12rem);
  line-height: 1.72;
  margin: 0 0 30px;
  color: rgba(248, 250, 252, 0.82);
}

.hero-actions {
  display: flex;
  align-items: center;
  gap: 22px;
}

.cta-button {
  min-height: 54px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  background: #fbbf24;
  color: #1f2947;
  border: none;
  border-radius: 12px;
  padding: 15px 22px;
  font-size: 1rem;
  font-family: inherit;
  font-weight: 850;
  cursor: pointer;
  box-shadow: 0 12px 28px rgba(251, 191, 36, 0.24);
  transition: transform 0.18s ease, background-color 0.18s ease, box-shadow 0.18s ease;
}

.cta-button:hover {
  transform: translateY(-3px);
  background: #f59e0b;
  box-shadow: 0 16px 32px rgba(245, 158, 11, 0.28);
}

.cta-button svg {
  width: 20px;
  height: 20px;
  transition: transform 0.18s ease;
}

.cta-button:hover svg {
  transform: translateX(3px);
}

.secondary-link {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  color: #ffffff;
  text-decoration: none;
  font-size: 0.95rem;
  font-weight: 750;
}

.secondary-link span {
  display: grid;
  width: 30px;
  height: 30px;
  place-items: center;
  border: 1px solid rgba(255, 255, 255, 0.25);
  border-radius: 50%;
  transition: background-color 0.18s ease, transform 0.18s ease;
}

.secondary-link:hover span {
  background: rgba(255, 255, 255, 0.12);
  transform: translateY(2px);
}

.hero-points {
  display: flex;
  align-items: center;
  gap: 18px;
  margin-top: 42px;
  padding-top: 22px;
  border-top: 1px solid rgba(255, 255, 255, 0.16);
}

.hero-point {
  display: flex;
  flex-direction: column;
  line-height: 1.25;
}

.hero-point strong {
  font-size: 0.9rem;
  color: #ffffff;
}

.hero-point span {
  margin-top: 4px;
  font-size: 0.76rem;
  color: rgba(248, 250, 252, 0.68);
}

.point-divider {
  width: 1px;
  height: 34px;
  background: rgba(255, 255, 255, 0.16);
}

@media (max-width: 1100px) {
  .hero {
    min-height: 580px;
  }

  .hero-overlay {
    background:
      linear-gradient(90deg, rgba(31, 41, 71, 0.98) 0%, rgba(31, 41, 71, 0.82) 68%, rgba(31, 41, 71, 0.48) 100%);
  }
}

@media (max-width: 768px) {
  .hero {
    min-height: 540px;
    padding: 44px 24px;
    border-radius: 20px;
  }

  .hero-overlay {
    background: rgba(31, 41, 71, 0.88);
  }

  .hero-bg-photo {
    background-position: 58% center;
  }

  .hero-content {
    max-width: 100%;
  }

  .title {
    font-size: clamp(3rem, 14vw, 4.1rem);
  }

  .hero-actions {
    align-items: flex-start;
  }

  .hero-points {
    gap: 12px;
  }
}

@media (max-width: 520px) {
  .hero {
    min-height: 600px;
  }

  .eyebrow {
    font-size: 0.68rem;
  }

  .hero-actions {
    flex-direction: column;
    gap: 14px;
  }

  .cta-button {
    width: 100%;
  }

  .hero-points {
    justify-content: space-between;
  }

  .point-divider {
    display: none;
  }

  .hero-point span {
    max-width: 88px;
  }
}
</style>