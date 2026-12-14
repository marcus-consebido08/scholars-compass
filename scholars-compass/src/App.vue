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
      <div class="brand-name" aria-label="Scholar's Compass">
        <span>Scholar's</span>
        <strong>Compass</strong>
      </div>
    </div>

    <form class="search-form" @submit.prevent="handleSearch">
      <svg class="search-icon" viewBox="0 0 24 24" aria-hidden="true">
        <circle cx="11" cy="11" r="6" fill="none" stroke="currentColor" stroke-width="2" />
        <path d="m16 16 4 4" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" />
      </svg>
      <input
        v-model="searchQuery"
        type="text"
        placeholder="Search colleges..."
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
    radial-gradient(circle at 12% 20%, #ffffff6b, transparent 22%),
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
  background: #1f2947f7;
  box-shadow: 0 8px 30px #0f172a1e;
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
  border: 1px solid #ffffff24;
  background: #ffffff10;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  overflow: hidden;
  box-shadow: 0 6px 18px #0f172a26;
}

.logo-image {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.nav-right a {
  color: #ffffff;
  text-decoration: none;
  font-weight: 700;
  font-size: 1.05rem;
}

.brand-name {
  display: flex;
  align-items: baseline;
  gap: 6px;
  color: #ffffff;
  line-height: 1;
  white-space: nowrap;
  user-select: none;
}

.brand-name span {
  font-size: 0.9rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  opacity: 0.82;
}

.brand-name strong {
  color: #fbbf24;
  font-size: 1.25rem;
  font-weight: 800;
  letter-spacing: 0.01em;
}

.search-form {
  position: relative;
  flex: 1;
  max-width: 460px;
}

.search-icon {
  position: absolute;
  left: 16px;
  top: 50%;
  width: 18px;
  height: 18px;
  color: #f8fafc;
  transform: translateY(-50%);
  pointer-events: none;
  opacity: 0.72;
}

.search-form input {
  width: 100%;
  padding: 12px 18px 12px 44px;
  border: 1px solid #ffffff1e;
  border-radius: 999px;
  background: #ffffff1c;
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
  color: #ffffff9e;
}

.search-form input:focus {
  border-color: #fbbf24;
  background: #ffffff29;
}

.nav-right {
  display: flex;
  align-items: center;
  gap: 24px;
}

.nav-right a {
  position: relative;
  padding: 8px 0;
  font-size: 0.95rem;
  transition: color 0.18s ease;
}

.nav-right a::after {
  content: '';
  position: absolute;
  left: 0;
  right: 100%;
  bottom: 0;
  height: 2px;
  border-radius: 999px;
  background: #fbbf24;
  transition: right 0.18s ease;
}

.nav-right a:hover {
  color: #fbbf24;
}

.nav-right a:hover::after {
  right: 0;
}

@media (max-width: 768px) {
  .navbar {
    height: auto;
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
