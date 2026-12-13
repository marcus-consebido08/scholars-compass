<script setup>
import { ref } from 'vue'
import collegesData from './data/Colleges.json'
import logoUrl from './assets/LogoTr.png'
import LandingPage from './components/LandingPage.vue'
import MapSect from './components/MapSect.vue'
import SurveySect from './components/SurveySect.vue'
import AboutSect from './components/AboutSect2.vue'

const colleges = collegesData
const selectedCollege = ref(null)
const searchQuery = ref('')

function scrollToSurvey() {
  document.getElementById('survey')?.scrollIntoView({ behavior: 'smooth' })
}

function handleSelectCollege(college) {
  selectedCollege.value = college
}

function handleSearch() {
  const query = searchQuery.value.trim().toLowerCase()
  if (!query) return

  const match = colleges.find((college) => college.name.toLowerCase().includes(query))
  if (!match) {
    alert(`No matching pin yet for "${searchQuery.value}".`)
    return
  }

  handleSelectCollege(match)
  document.getElementById('map-section')?.scrollIntoView({ behavior: 'smooth' })
}
</script>

<template>
  <header class="navbar">
    <div class="nav-left">
      <div class="logo-circle">
        <img class="logo-image" :src="logoUrl" alt="Scholar Compass logo" />
      </div>
      <a href="#login" class="login-link">Scholar's Compass</a>
    </div>

    <form class="search-form" @submit.prevent="handleSearch">
      <input
        v-model="searchQuery"
        type="text"
        placeholder="Search Colleges Here..."
        aria-label="Search colleges"
      />
    </form>

    <nav class="nav-right">
      <a href="#home">Home</a>
      <a href="#survey" @click.prevent="scrollToSurvey">Survey</a>
      <a href="#about">About</a>
    </nav>
  </header>

  <main>
    <div class="hero-map-layout">
      <LandingPage @start-survey="scrollToSurvey" />
      <MapSect
        :colleges="colleges"
        :selected-college="selectedCollege"
        @select-college="handleSelectCollege"
      />
    </div>
    <SurveySect />
    <AboutSect />
  </main>
</template>

<style scoped>
.hero-map-layout {
  min-height: calc(100vh - 80px);
  display: grid;
  grid-template-columns: minmax(0, 1.42fr) minmax(300px, 0.58fr);
  align-items: center;
  gap: clamp(20px, 2.2vw, 36px);
  padding: 32px clamp(24px, 5vw, 72px);
  background:
    radial-gradient(circle at 12% 20%, rgba(255, 255, 255, 0.42), transparent 22%),
    linear-gradient(135deg, #edf2f7 0%, #dfe7ef 100%);
}

.hero-map-layout > * {
  min-width: 0;
}

.navbar {
  position: sticky;
  top: 0;
  z-index: 1000;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  height: 80px;
  padding: 14px clamp(24px, 5vw, 72px);
  background: rgba(31, 41, 71, 0.97);
  box-shadow: 0 8px 30px rgba(15, 23, 42, 0.12);
  backdrop-filter: blur(14px);
  font-family: Inter, system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
}

.nav-left {
  display: flex;
  align-items: center;
  gap: 18px;
}

.logo-circle {
  width: 52px;
  height: 52px;
  border-radius: 50%;
  background-color: #464d6b;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  overflow: hidden;
}

.logo-image {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.login-link,
.nav-right a {
  color: #ffffff;
  text-decoration: none;
  font-weight: 700;
  font-size: 1.05rem;
}

.login-link:hover,
.nav-right a:hover {
  text-decoration: underline;
}

.search-form {
  flex: 1;
  max-width: 460px;
}

.search-form input {
  width: 100%;
  padding: 12px 18px;
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.11);
  color: #1e293b;
  font-size: 0.95rem;
  font-family: system-ui, -apple-system, sans-serif;
  outline: none;
}

.search-form input {
  color: #ffffff;
  transition: border-color 0.18s ease, background-color 0.18s ease;
}

.search-form input::placeholder {
  color: rgba(255, 255, 255, 0.62);
}

.search-form input:focus {
  border-color: #fbbf24;
  background: rgba(255, 255, 255, 0.16);
}

.nav-right {
  display: flex;
  align-items: center;
  gap: 24px;
}

@media (max-width: 768px) {
  .navbar {
    flex-wrap: wrap;
    padding: 14px 16px;
  }

  .search-form {
    order: 3;
    max-width: 100%;
    flex-basis: 100%;
  }

  .hero-map-layout {
    min-height: 0;
    grid-template-columns: 1fr;
    gap: 16px;
    padding: 32px 20px 48px;
  }
}
</style>
