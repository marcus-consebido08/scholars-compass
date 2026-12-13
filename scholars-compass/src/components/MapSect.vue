<script setup>
import { onMounted, onBeforeUnmount, ref, watch } from 'vue'
import L from 'leaflet'
import 'leaflet/dist/leaflet.css'

const props = defineProps({
  colleges: {
    type: Array,
    required: true
  },
  selectedCollege: {
    type: Object,
    default: null
  }
})

const emit = defineEmits(['select-college'])

const mapContainer = ref(null)
const isExpanded = ref(false)

let map = null
const markersById = new Map()

function focusCollege(college) {
  if (!college || !map) return
  map.flyTo([college.lat, college.lng], 14, { duration: 0.8 })
  isExpanded.value = false
}

onMounted(() => {
  // Default center if no college is selected yet
  const initialCenter = props.colleges.length
    ? [props.colleges[0].lat, props.colleges[0].lng]
    : [14.5995, 120.9842]

  map = L.map(mapContainer.value).setView(initialCenter, 10)

  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
    attribution: '&copy; OpenStreetMap contributors'
  }).addTo(map)

  props.colleges.forEach((college) => {
    const marker = L.marker([college.lat, college.lng]).addTo(map)

    marker.on('click', () => {
      emit('select-college', college)
      focusCollege(college)
    })

    markersById.set(college.id, marker)
  })

  if (props.selectedCollege) {
    focusCollege(props.selectedCollege)
  } else if (props.colleges.length > 1) {
    const bounds = L.latLngBounds(props.colleges.map((college) => [college.lat, college.lng]))
    map.fitBounds(bounds, { padding: [36, 36], maxZoom: 10 })
  }
})

watch(
  () => props.selectedCollege,
  (newCollege) => {
    if (newCollege) {
      focusCollege(newCollege)
    }
  }
)

onBeforeUnmount(() => {
  if (map) {
    map.remove()
    map = null
  }
})
</script>

<template>
  <section id="map-section" class="map-section">
    <div class="map-heading">
      <div>
        <p class="map-kicker">College explorer</p>
        <h2>Find colleges near you</h2>
      </div>
      <span class="map-count">{{ colleges.length }} locations</span>
    </div>

    <div class="map-layout">
      <div ref="mapContainer" class="map-canvas"></div>

      <aside v-if="selectedCollege" class="info-panel">
        <div class="panel-header">
          <div>
            <p class="selected-label">Selected college</p>
            <h3>{{ selectedCollege.name }}</h3>
          </div>
          <button
            type="button"
            class="toggle-btn"
            :aria-expanded="isExpanded"
            @click="isExpanded = !isExpanded"
          >
            {{ isExpanded ? '−' : '+' }}
          </button>
        </div>

        <div v-if="isExpanded" class="expanded-box">
          <p>College overview and program details can be added here.</p>
        </div>
      </aside>

      <aside v-else class="info-panel empty-panel">
        <span class="empty-icon" aria-hidden="true">
          <svg viewBox="0 0 24 24">
            <path d="M12 21s6-5.1 6-11a6 6 0 1 0-12 0c0 5.9 6 11 6 11Z" fill="none" stroke="currentColor" stroke-width="1.7" />
            <circle cx="12" cy="10" r="2" fill="none" stroke="currentColor" stroke-width="1.7" />
          </svg>
        </span>
        <div>
          <strong>Select a campus</strong>
          <p>Tap a pin or search for a school above.</p>
        </div>
      </aside>
    </div>
  </section>
</template>

<style scoped>
.map-section {
  width: 100%;
  max-width: 480px;
  justify-self: center;
  padding: 0;
  background: rgba(255, 255, 255, 0.72);
  border: 1px solid rgba(255, 255, 255, 0.82);
  border-radius: 24px;
  padding: 16px;
  box-shadow: 0 24px 55px rgba(31, 41, 71, 0.15);
  backdrop-filter: blur(12px);
  color: #1e293b;
  font-family: Inter, system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
}

.map-heading {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: 12px;
  padding: 4px 4px 14px;
}

.map-kicker {
  margin: 0 0 3px;
  color: #64748b;
  font-size: 0.68rem;
  font-weight: 800;
  letter-spacing: 0.12em;
  text-transform: uppercase;
}

.map-heading h2 {
  margin: 0;
  color: #1f2947;
  font-family: Georgia, 'Times New Roman', serif;
  font-size: clamp(1.25rem, 2vw, 1.55rem);
  line-height: 1.15;
}

.map-count {
  flex-shrink: 0;
  margin-bottom: 2px;
  padding: 6px 9px;
  border-radius: 999px;
  background: #edf2f7;
  color: #475569;
  font-size: 0.72rem;
  font-weight: 800;
}

.map-layout {
  max-width: 100%;
  margin: 0;
  display: grid;
  grid-template-columns: 1fr;
  gap: 16px;
  align-items: start;
}

.map-canvas {
  width: 100%;
  height: auto;
  aspect-ratio: 1.04;
  border-radius: 16px;
  overflow: hidden;
  border: 1px solid #cbd5e1;
  box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.7);
  z-index: 1;
}

.info-panel {
  background: #ffffff;
  border-radius: 14px;
  padding: 14px;
  border: 1px solid #cbd5e1;
}

.empty-panel {
  display: flex;
  align-items: center;
  gap: 12px;
  color: #475569;
  background: #f8fafc;
}

.empty-panel strong {
  display: block;
  color: #1f2947;
  font-size: 0.88rem;
}

.empty-panel p {
  margin: 3px 0 0;
  color: #64748b;
  font-size: 0.78rem;
}

.empty-icon {
  width: 38px;
  height: 38px;
  display: grid;
  flex-shrink: 0;
  place-items: center;
  border-radius: 10px;
  background: #edf2f7;
  color: #475569;
}

.empty-icon svg {
  width: 21px;
  height: 21px;
}

.panel-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 12px;
}

.panel-header h3 {
  margin: 0;
  color: #1f2947;
  font-size: 1rem;
  line-height: 1.3;
}

.selected-label {
  margin: 0 0 3px;
  color: #94a3b8;
  font-size: 0.68rem;
  font-weight: 800;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.toggle-btn {
  width: 34px;
  height: 34px;
  display: grid;
  place-items: center;
  background: #f1f5f9;
  color: #1f2947;
  border: 1px solid #e2e8f0;
  border-radius: 50%;
  cursor: pointer;
  font-size: 1.2rem;
  line-height: 1;
  flex-shrink: 0;
}

.expanded-box {
  margin-top: 14px;
  padding: 14px;
  border-radius: 8px;
  background: #f1f5f9;
  border: 1px dashed #94a3b8;
  font-size: 0.9rem;
  color: #334155;
}

@media (max-width: 820px) {
  .map-section {
    max-width: min(100%, 460px);
  }
}
</style>