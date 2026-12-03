<script setup>
import { ref } from 'vue'

// Tracks which slide is visible: 'overview' or 'developers'
const activeSlide = ref('overview')
const slideDirection = ref('slide-left')

function goToDevelopers() {
  slideDirection.value = 'slide-left'
  activeSlide.value = 'developers'
}

function goToOverview() {
  slideDirection.value = 'slide-right'
  activeSlide.value = 'overview'
}

// 7 Developer placeholders — swap photo URLs (e.g. '/images/dev1.jpg') and details anytime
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
</script>

<template>
  <section id="about" class="about-section">
    <div class="about-container">
      <!-- Left Arrow (shown on Developers slide to go back) -->
      <button
        v-if="activeSlide === 'developers'"
        type="button"
        class="nav-arrow arrow-left"
        aria-label="Back to Overview, Mission, and Vision"
        @click="goToOverview"
      >
        &#8592;
      </button>

      <!-- Slide Content Wrapper -->
      <div class="slide-viewport">
        <Transition :name="slideDirection" mode="out-in">
          <!-- ==================== SLIDE 1: DESCRIPTION, MISSION & VISION ==================== -->
          <div v-if="activeSlide === 'overview'" key="overview" class="slide-content">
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

          <!-- ==================== SLIDE 2: 7 DEVELOPERS ==================== -->
          <div v-else key="developers" class="slide-content">
            <h2 class="about-title">Scholar’s Compass</h2>
            <p class="devs-subtitle">Meet the Developers</p>

            <div class="devs-grid">
              <article v-for="dev in developers" :key="dev.id" class="dev-card">
                <!-- Circular Picture Holder -->
                <div class="avatar-circle">
                  <img v-if="dev.photo" :src="dev.photo" :alt="dev.name" />
                  <svg
                    v-else
                    viewBox="0 0 64 64"
                    class="avatar-placeholder-icon"
                    aria-hidden="true"
                  >
                    <circle cx="32" cy="24" r="11" fill="none" stroke="currentColor" stroke-width="3" />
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
                <h3 class="dev-name">{{ dev.name }}</h3>
                <p class="dev-detail">{{ dev.email }}</p>
                <p class="dev-detail">{{ dev.contact }}</p>
              </article>
            </div>
          </div>
        </Transition>
      </div>

      <!-- Right Arrow (shown on Overview slide to view Developers) -->
      <button
        v-if="activeSlide === 'overview'"
        type="button"
        class="nav-arrow arrow-right"
        aria-label="View Developer Details"
        @click="goToDevelopers"
      >
        &#8594;
      </button>
    </div>

    <!-- Bottom Slide Indicator Dots -->
    <div class="slide-dots">
      <button
        type="button"
        class="dot"
        :class="{ active: activeSlide === 'overview' }"
        aria-label="Overview slide"
        @click="goToOverview"
      />
      <button
        type="button"
        class="dot"
        :class="{ active: activeSlide === 'developers' }"
        aria-label="Developers slide"
        @click="goToDevelopers"
      />
    </div>
  </section>
</template>

<style scoped>
.about-section {
  min-height: 85vh;
  padding: 96px 24px 56px;
  background-color: #8b9ab1;
  color: #0f172a;
  font-family: system-ui, -apple-system, sans-serif;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  position: relative;
  overflow-x: hidden;
}

.about-container {
  position: relative;
  width: 100%;
  max-width: 1120px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 18px;
  padding: 0 52px;
}

.slide-viewport {
  width: 100%;
}

.slide-content {
  flex: 1;
  text-align: center;
  background-color: #464d6b;
  border: 1px solid #d1d5db;
  border-radius: 18px;
  padding: 36px 40px;
  box-shadow: 0 14px 32px #98a9b1;
}

.about-title {
  font-size: clamp(2rem, 4.5vw, 3rem);
  font-weight: 800;
  margin: 0 0 18px;
  color: #d6d9de;
}

/* ==================== SLIDE 1 STYLES ==================== */
.intro-text {
  max-width: 780px;
  margin: 0 auto 44px;
  font-size: 1rem;
  line-height: 1.6;
  font-weight: 600;
  color: #f8fafc;
}

.mv-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 48px;
  max-width: 900px;
  margin: 0 auto;
}

.mv-column {
  background-color: #464d6b;
  border: 1px solid #464d6b;
  border-radius: 12px;
  padding: 20px 22px;
}
.mv-column h3 {
  font-size: 1.4rem;
  font-weight: 700;
  margin: 0 0 12px;
  padding-bottom: 8px;
  border-bottom: 1px solid #0b1324;
  color: #d6d9de;
}

.mv-column p {
  margin: 0;
  font-size: 1rem;
  line-height: 1.65;
  color: #f8fafc;
}

/* ==================== SLIDE 2 (DEVELOPERS) STYLES ==================== */
.devs-subtitle {
  margin: -8px 0 32px;
  font-size: 1.05rem;
  font-weight: 600;
  color: #f8fafc;
}

/* Flex wrap centers 4 cards on row 1 and 3 cards on row 2 automatically */
.devs-grid {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 28px 24px;
  max-width: 960px;
  margin: 0 auto;
}

.dev-card {
  width: 205px;
  padding: 18px 14px;
  border-radius: 14px;
  background-color: #98a9b1;
  border: 1px solid #d1d5db;
  box-shadow: 0 6px 16px #98a9b1;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  transition: transform 0.2s ease, background-color 0.2s ease;
}

.dev-card:hover {
  transform: translateY(-3px);
  background-color: #5a637f;
}

.avatar-circle {
  width: 98px;
  height: 98px;
  border-radius: 50%;
  border: 3px solid #464d6b;
  background-color: #eef2f6;
  box-shadow: 0 4px 12px #98a9b1;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  margin-bottom: 12px;
  color: #464d6b;
}

.avatar-circle img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.avatar-placeholder-icon {
  width: 72px;
  height: 72px;
}

.dev-name {
  margin: 0 0 4px;
  font-size: 1.1rem;
  font-weight: 700;
  color: #0b1324;
}

.dev-detail {
  margin: 2px 0;
  font-size: 0.85rem;
  color: #f8fafc;
  word-break: break-word;
}

/* ==================== SIDE ARROWS & DOTS ==================== */
.nav-arrow {
  position: static;
  transform: none;
  flex-shrink: 0;
  width: 46px;
  height: 46px;
  border-radius: 50%;
  border: 1px solid #d1d5db;
  background-color: #464d6b;
  color: #ffffff;
  font-size: 1.35rem;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 6px 16px #98a9b1;
  transition: background-color 0.2s ease, transform 0.15s ease;
  z-index: 10;
}

.nav-arrow:hover {
  background-color: #2f354d;
  transform: scale(1.07);
}

.arrow-left {
  left: 0;
}

.arrow-right {
  right: 0;
}

.slide-dots {
  display: flex;
  gap: 10px;
  margin-top: 36px;
}

.dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  border: none;
  background-color: rgba(255, 255, 255, 0.45);
  cursor: pointer;
  padding: 0;
}

.dot.active {
  background-color: #464d6b;
  transform: scale(1.2);
}

/* ==================== VUE SLIDE TRANSITIONS ==================== */
.slide-left-enter-active,
.slide-left-leave-active,
.slide-right-enter-active,
.slide-right-leave-active {
  transition: opacity 0.28s ease, transform 0.28s ease;
}

.slide-left-enter-from {
  opacity: 0;
  transform: translateX(32px);
}

.slide-left-leave-to {
  opacity: 0;
  transform: translateX(-32px);
}

.slide-right-enter-from {
  opacity: 0;
  transform: translateX(-32px);
}

.slide-right-leave-to {
  opacity: 0;
  transform: translateX(32px);
}

/* Responsive adjustments */
@media (max-width: 768px) {
  .about-container {
    padding: 0 38px;
  }

  .mv-grid {
    grid-template-columns: 1fr;
    gap: 28px;
  }

  .dev-card {
    width: 160px;
  }
}
</style>