<script setup>
import { ref, computed } from 'vue'

// Tracks which developer (0 to 6) is currently shown on the right side
const currentIndex = ref(0)
const slideDirection = ref('slide-left')

const developers = ref([
  {
    id: 1,
    name: 'Kurt Marcus E. Consebido',
    email: 'consebidomarcus@gmail.com',
    contact: '0961-106-5866',
    photo: '/developers/consebido.jpeg'
  },
  {
    id: 2,
    name: 'John Cyruss S. De Las Alas',
    email: 'johncyrussdelasalas@gmail.com',
    contact: '0945-306-6461',
    photo: '/developers/delasalas.jpeg'
  },
  {
    id: 3,
    name: 'Kirsty Kaye Avril M. Guiriba',
    email: 'kirstykayeavrilguiriba@gmail.com',
    contact: '0946-045-3902',
    photo: '/developers/guiriba.jpeg'
  },
  {
    id: 4,
    name: 'Edlyn Joyce M. Lat',
    email: 'edlynjoycelat@gmail.com',
    contact: '0960-455-7395',
    photo: '/developers/lat.jpeg'
  },
  {
    id: 5,
    name: 'Reem Tharelle Saleh M. Ortega',
    email: 'tharelleortegasmo@gmail.com',
    contact: '0994-195-5896',
    photo: '/developers/ortega.jpeg'
  },
  {
    id: 6,
    name: 'Nathan Kimrosh A. Tulay',
    email: 'tulaynathan85@gmail.com',
    contact: '0927-449-8096',
    photo: '/developers/tulay.jpeg'
  },
  {
    id: 7,
    name: 'Khate Frenchezcka P. Tuyay',
    email: 'tuyaykhate@gmail.com',
    contact: '0946-054-4695',
    photo: '/developers/tuyay.jpeg'
  }
])

const currentDev = computed(() => developers.value[currentIndex.value])

function prevDeveloper() {
  slideDirection.value = 'slide-right'
  currentIndex.value =
    (currentIndex.value - 1 + developers.value.length) % developers.value.length
}

function nextDeveloper() {
  slideDirection.value = 'slide-left'
  currentIndex.value = (currentIndex.value + 1) % developers.value.length
}
</script>

<template>
  <section id="about" class="about-section">
    <div class="about-frame">
      <!-- ==================== LEFT SIDE: STATIC OVERVIEW, MISSION & VISION ==================== -->
      <div class="left-panel">
        <div class="section-eyebrow">
          <span class="eyebrow-dot"></span>
          About the project
        </div>
        <h2 class="about-title">Scholar’s <span>Compass</span></h2>

        <p class="intro-text">
          This website tries to solve a problem that a lot of students in STEM fields have when
          picking a college for their studies. It offers a place where students can look at and
          compare the stats of different colleges. They can check out the classes and programs
          each school offers and other important things. With this program, students can choose
          colleges that fit better with what they want to study and what they hope to do in the
          future.
        </p>

        <div class="mv-grid">
          <div class="mv-column">
            <h3>Mission</h3>
            <p>
              Our mission is to empower students in Batangas and surrounding areas by providing
              a data-driven platform. This platform helps students discover and compare
              education institutions offering STEM programs. We aim to help students make
              decisions by choosing paths that fit their interests, goals and future careers.
            </p>
          </div>

          <div class="mv-column">
            <h3>Vision</h3>
            <p>
              To become a leading college discovery platform in Batangas, recognized for
              providing students with accessible and reliable information about higher education
              opportunities. We envision a future where every student can confidently discover
              and choose educational institutions that align with their aspirations, prepare
              them for future careers, and open doors to greater opportunities. We aspire to
              contribute to the growth of education and career development in the region.
            </p>
          </div>
        </div>
      </div>

      <!-- ==================== RIGHT SIDE: ONE-AT-A-TIME DEVELOPER VIEWER ==================== -->
      <div class="right-panel">
        <p class="devs-subtitle">Meet the Developers</p>
        <p class="dev-counter">{{ currentIndex + 1 }} / {{ developers.length }}</p>

        <div class="carousel-row">
          <button
            type="button"
            class="nav-arrow"
            aria-label="Previous developer"
            @click="prevDeveloper"
          >
            &#8592;
          </button>

          <div class="card-stage">
            <Transition :name="slideDirection" mode="out-in">
              <article :key="currentDev.id" class="dev-card">
                <!-- Circular Picture Holder -->
                <div class="avatar-circle">
                  <img v-if="currentDev.photo" :src="currentDev.photo" :alt="currentDev.name" />
                  <svg
                    v-else
                    viewBox="0 0 64 64"
                    class="avatar-placeholder-icon"
                    aria-hidden="true"
                  >
                    <circle
                      cx="32"
                      cy="24"
                      r="11"
                      fill="none"
                      stroke="currentColor"
                      stroke-width="3"
                    />
                    <path
                      d="M14 52c2.5-9 10-14 18-14s15.5 5 18 14"
                      fill="none"
                      stroke="currentColor"
                      stroke-width="3"
                      stroke-linecap="round"
                    />
                  </svg>
                </div>

                <!-- Name, Email & Contact Number Holders -->
                <h3 class="dev-name">{{ currentDev.name }}</h3>
                <p class="dev-detail">{{ currentDev.email }}</p>
                <p class="dev-detail">{{ currentDev.contact }}</p>
              </article>
            </Transition>
          </div>

          <button
            type="button"
            class="nav-arrow"
            aria-label="Next developer"
            @click="nextDeveloper"
          >
            &#8594;
          </button>
        </div>

        <!-- Quick Dot Indicators for Each Developer -->
        <div class="dev-dots">
          <button
            v-for="(dev, idx) in developers"
            :key="dev.id"
            type="button"
            class="dot"
            :class="{ active: idx === currentIndex }"
            :aria-label="`Show ${dev.name}`"
            @click="
              slideDirection = idx > currentIndex ? 'slide-left' : 'slide-right';
              currentIndex = idx
            "
          />
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.about-section {
  min-height: 92vh;
  padding: 112px 32px 80px;
  background:
    radial-gradient(circle at 12% 18%, #ffffff6b, transparent 24%),
    linear-gradient(135deg, #edf2f7 0%, #dfe7ef 100%);
  color: #0f172a;
  font-family: Inter, system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  display: flex;
  justify-content: center;
  align-items: center;
  overflow-x: hidden;
}

/* Wider, roomier outer frame */
.about-frame {
  width: 100%;
  max-width: 1520px;
  background:
    radial-gradient(circle at 92% 8%, #98a9b12e, transparent 22%),
    #464d6b;
  border: 1px solid #ffffff40;
  border-radius: 28px;
  padding: 52px 56px;
  box-shadow: 0 24px 60px #1b264438;
  display: grid;
  grid-template-columns: 1.6fr 1fr;
  gap: 48px;
  align-items: stretch;
}

/* ==================== LEFT PANEL (STATIC DESCRIPTION) ==================== */
.left-panel {
  text-align: left;
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding-right: 8px;
}

.section-eyebrow {
  width: fit-content;
  display: flex;
  align-items: center;
  gap: 9px;
  margin-bottom: 14px;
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
  box-shadow: 0 0 0 4px #fbbf2429;
}

.about-title {
  font-family: Georgia, 'Times New Roman', serif;
  font-size: clamp(2.4rem, 4.5vw, 3.4rem);
  font-weight: 800;
  margin: 0 0 20px;
  color: #d6d9de;
  letter-spacing: -0.01em;
}

.about-title span {
  color: #fbbf24;
}

.intro-text {
  margin: 0 0 36px;
  font-size: 1.08rem;
  line-height: 1.75;
  font-weight: 500;
  color: #f8fafc;
}

.mv-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 28px;
}

.mv-column {
  background:
    linear-gradient(145deg, #ffffff12, #0f172a38);
  border: 1px solid #d1d5db59;
  border-radius: 16px;
  padding: 26px 28px;
}

.mv-column h3 {
  font-size: 1.45rem;
  font-weight: 700;
  margin: 0 0 14px;
  padding-bottom: 10px;
  border-bottom: 1px solid #fbbf244d;
  color: #fbbf24;
}

.mv-column p {
  margin: 0;
  font-size: 1.02rem;
  line-height: 1.72;
  color: #f8fafc;
}

/* ==================== RIGHT PANEL (1 DEVELOPER AT A TIME) ==================== */
.right-panel {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  background:
    linear-gradient(145deg, #98a9b129, #0f172a38);
  border: 1px solid #d1d5db4d;
  border-radius: 20px;
  padding: 36px 24px;
}

.devs-subtitle {
  margin: 0 0 6px;
  font-size: 1.5rem;
  font-weight: 700;
  color: #d6d9de;
}

.dev-counter {
  margin: 0 0 24px;
  font-size: 0.95rem;
  font-weight: 600;
  color: #e2e8f0;
}

.carousel-row {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
}

.card-stage {
  flex: 1;
  min-width: 0;
  display: flex;
  justify-content: center;
}

.dev-card {
  width: 100%;
  max-width: 330px;
  padding: 32px 24px;
  border-radius: 16px;
  background: linear-gradient(145deg, #eef2f6 0%, #98a9b1 100%);
  border: 1px solid #ffffffb3;
  box-shadow: 0 14px 28px #0f172a38;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}

.avatar-circle {
  width: 132px;
  height: 132px;
  border-radius: 50%;
  border: 3px solid #fbbf24;
  background-color: #eef2f6;
  box-shadow: 0 0 0 6px #ffffff29, 0 10px 20px #0f172a38;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  margin-bottom: 18px;
  color: #464d6b;
}

.avatar-circle img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.avatar-placeholder-icon {
  width: 84px;
  height: 84px;
}

.dev-name {
  margin: 0 0 8px;
  font-size: 1.25rem;
  font-weight: 700;
  color: #0b1324;
}

.dev-detail {
  margin: 3px 0;
  font-size: 0.96rem;
  color: #1f2947;
  font-weight: 600;
  word-break: break-word;
}

/* ==================== ARROWS & DOTS ==================== */
.nav-arrow {
  flex-shrink: 0;
  width: 48px;
  height: 48px;
  border-radius: 50%;
  border: 1px solid #ffffff38;
  background-color: #1f2947;
  color: #ffffff;
  font-size: 1.4rem;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 8px 18px #0f172a38;
  transition: background-color 0.18s ease, transform 0.15s ease, border-color 0.18s ease;
}

.nav-arrow:hover {
  background-color: #fbbf24;
  border-color: #fbbf24;
  color: #1f2947;
  transform: scale(1.07);
}

.dev-dots {
  display: flex;
  gap: 10px;
  margin-top: 24px;
}

.dot {
  width: 11px;
  height: 11px;
  border-radius: 50%;
  border: none;
  background-color: #ffffff59;
  cursor: pointer;
  padding: 0;
  transition: transform 0.15s ease, background-color 0.15s ease;
}

.dot.active {
  background-color: #fbbf24;
  transform: scale(1.25);
}

/* ==================== VUE SLIDE TRANSITIONS ==================== */
.slide-left-enter-active,
.slide-left-leave-active,
.slide-right-enter-active,
.slide-right-leave-active {
  transition: opacity 0.22s ease, transform 0.22s ease;
}

.slide-left-enter-from {
  opacity: 0;
  transform: translateX(24px);
}

.slide-left-leave-to {
  opacity: 0;
  transform: translateX(-24px);
}

.slide-right-enter-from {
  opacity: 0;
  transform: translateX(-24px);
}

.slide-right-leave-to {
  opacity: 0;
  transform: translateX(24px);
}

/* ==================== RESPONSIVE ==================== */
@media (max-width: 1140px) {
  .about-frame {
    grid-template-columns: 1fr;
    padding: 36px 28px;
  }

  .left-panel {
    padding-right: 0;
    text-align: center;
  }

  .section-eyebrow {
    margin-left: auto;
    margin-right: auto;
  }
}

@media (max-width: 680px) {
  .mv-grid {
    grid-template-columns: 1fr;
  }

  .about-frame {
    padding: 24px 16px;
  }
}
</style>