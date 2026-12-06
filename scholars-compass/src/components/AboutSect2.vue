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
        <h2 class="about-title">Scholar’s Compass</h2>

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
  background-color: #8b9ab1;
  color: #0f172a;
  font-family: system-ui, -apple-system, sans-serif;
  display: flex;
  justify-content: center;
  align-items: center;
  overflow-x: hidden;
}

/* Wider, roomier outer frame */
.about-frame {
  width: 100%;
  max-width: 1520px;
  background-color: #464d6b;
  border: 1px solid #d1d5db;
  border-radius: 24px;
  padding: 52px 56px;
  box-shadow: 0 16px 36px rgba(15, 23, 42, 0.22);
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

.about-title {
  font-size: clamp(2.4rem, 4.5vw, 3.4rem);
  font-weight: 800;
  margin: 0 0 20px;
  color: #d6d9de;
  letter-spacing: -0.01em;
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
  background-color: rgba(15, 23, 42, 0.22);
  border: 1px solid rgba(209, 213, 219, 0.35);
  border-radius: 16px;
  padding: 26px 28px;
}

.mv-column h3 {
  font-size: 1.45rem;
  font-weight: 700;
  margin: 0 0 14px;
  padding-bottom: 10px;
  border-bottom: 1px solid rgba(214, 217, 222, 0.35);
  color: #d6d9de;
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
  background-color: rgba(152, 169, 177, 0.16);
  border: 1px solid rgba(209, 213, 219, 0.3);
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
  background-color: #98a9b1;
  border: 1px solid #d1d5db;
  box-shadow: 0 8px 20px rgba(15, 23, 42, 0.22);
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}

.avatar-circle {
  width: 132px;
  height: 132px;
  border-radius: 50%;
  border: 3px solid #464d6b;
  background-color: #eef2f6;
  box-shadow: 0 6px 14px rgba(15, 23, 42, 0.22);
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
  color: #f8fafc;
  word-break: break-word;
}

/* ==================== ARROWS & DOTS ==================== */
.nav-arrow {
  flex-shrink: 0;
  width: 48px;
  height: 48px;
  border-radius: 50%;
  border: 1px solid #d1d5db;
  background-color: #5a637f;
  color: #ffffff;
  font-size: 1.4rem;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background-color 0.2s ease, transform 0.15s ease;
}

.nav-arrow:hover {
  background-color: #2f354d;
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
  background-color: rgba(255, 255, 255, 0.35);
  cursor: pointer;
  padding: 0;
  transition: transform 0.15s ease, background-color 0.15s ease;
}

.dot.active {
  background-color: #d6d9de;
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