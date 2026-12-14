<script setup>
import { ref, computed } from 'vue'

// Emits the completed answers object to App.vue when the user finishes the survey
const emit = defineEmits(['submit-survey'])

// ==================== EASY-TO-EDIT QUESTIONS PLACEHOLDER ====================
// Add, remove, or edit objects in this array anytime.
const questions = ref([
  {
    id: 'q1',
    question: 'Which field are you most interested in studying?',
    options: [
      'Engineering & Architecture',
      'Information Technology & Computer Science',
      'Health & Allied Sciences',
      'Natural & Applied Sciences'
    ]
  },
  {
    id: 'q2',
    question: 'What tuition range works best for you?',
    options: [
      'Free tuition at a public university',
      'Low to moderate tuition',
      'Flexible budget at a private institution'
    ]
  },
  {
    id: 'q3',
    question: 'Where would you prefer to study?',
    options: [
      'Within Batangas',
      'Nearby CALABARZON',
      'Metro Manila',
      'Any location that fits'
    ]
  }
])

// Tracks the current question index (0 = first page)
const currentStep = ref(0)

// Stores selected answers keyed by question id (e.g., { q1: 'Answer Option A...' })
const answers = ref({})

const currentQuestion = computed(() => questions.value[currentStep.value])
const isFirstStep = computed(() => currentStep.value === 0)
const isLastStep = computed(() => currentStep.value === questions.value.length - 1)
const hasSelectedCurrent = computed(() => Boolean(answers.value[currentQuestion.value?.id]))

function selectOption(option) {
  answers.value[currentQuestion.value.id] = option
}

function goNext() {
  if (!hasSelectedCurrent.value) return

  if (!isLastStep.value) {
    currentStep.value++
  } else {
    emit('submit-survey', { ...answers.value })
  }
}

function goBack() {
  if (!isFirstStep.value) {
    currentStep.value--
  }
}
</script>

<template>
  <section id="survey" class="survey-section">
    <div class="survey-wrapper">
      <header class="survey-header">
        <div class="section-eyebrow">
          <span class="eyebrow-dot"></span>
          College preference check
        </div>
        <h2>Find the right fit <span>for you</span></h2>
        <p class="step-indicator">
          Question {{ currentStep + 1 }} of {{ questions.length }}
        </p>
        <div class="progress-track" aria-hidden="true">
          <span
            v-for="(_, idx) in questions"
            :key="idx"
            :class="{ active: idx <= currentStep }"
          ></span>
        </div>
      </header>

      <!-- Non-directional fade between questions -->
      <Transition name="fade" mode="out-in">
        <div :key="currentQuestion.id" class="question-container">
          <h3 class="question-text">{{ currentQuestion.question }}</h3>

          <!-- Answer Boxes -->
          <div class="options-list">
            <button
              v-for="(option, idx) in currentQuestion.options"
              :key="idx"
              type="button"
              class="option-box"
              :class="{ selected: answers[currentQuestion.id] === option }"
              @click="selectOption(option)"
            >
              {{ option }}
            </button>
          </div>
        </div>
      </Transition>

      <!-- Navigation Controls -->
      <div class="survey-controls">
        <!-- Back button appears after the first question -->
        <button
          v-if="!isFirstStep"
          type="button"
          class="btn-back"
          @click="goBack"
        >
          Back
        </button>
        <div v-else></div>

        <button
          type="button"
          class="btn-next"
          :disabled="!hasSelectedCurrent"
          @click="goNext"
        >
          {{ isLastStep ? 'See Results' : 'Next' }}
        </button>
      </div>
    </div>
  </section>
</template>

<style scoped>
.survey-section {
  min-height: 92vh;
  padding: 112px 32px 84px;
  background:
    radial-gradient(circle at 88% 18%, #98a9b14a, transparent 24%),
    radial-gradient(circle at 12% 82%, #ffffff6b, transparent 22%),
    linear-gradient(135deg, #edf2f7 0%, #dfe7ef 100%);
  color: #1e293b;
  font-family: Inter, system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  display: flex;
  justify-content: center;
  align-items: center;
}

.survey-wrapper {
  width: 100%;
  max-width: 1220px;
}

.survey-header {
  text-align: center;
  margin-bottom: 32px;
}

.section-eyebrow {
  width: fit-content;
  display: flex;
  align-items: center;
  gap: 9px;
  margin: 0 auto 12px;
  color: #1f2947;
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

.survey-header h2 {
  font-family: Georgia, 'Times New Roman', serif;
  margin: 0 0 8px;
  font-size: clamp(2.2rem, 4.2vw, 3.1rem);
  font-weight: 800;
  color: #1f2947;
  letter-spacing: -0.035em;
}

.survey-header h2 span {
  color: #f59e0b;
}

.step-indicator {
  margin: 0;
  font-size: 1.15rem;
  font-weight: 600;
  color: #64748b;
}

.progress-track {
  display: grid;
  grid-template-columns: repeat(v-bind('questions.length'), 1fr);
  gap: 8px;
  max-width: 420px;
  margin: 18px auto 0;
}

.progress-track span {
  height: 4px;
  border-radius: 999px;
  background: #cbd5e1;
  transition: background-color 0.2s ease;
}

.progress-track span.active {
  background: #fbbf24;
}

/* Scaled-up slate-blue question container */
.question-container {
  background:
    radial-gradient(circle at 92% 8%, #98a9b12e, transparent 22%),
    #464d6b;
  border: 1px solid #ffffff40;
  border-radius: 28px;
  padding: 52px 56px;
  box-shadow: 0 24px 60px #1b264438;
}

.question-text {
  margin: 0 0 36px;
  font-size: clamp(1.5rem, 2.5vw, 1.95rem);
  font-weight: 700;
  line-height: 1.4;
  color: #ffffff;
  text-align: center;
}

/* 2x2 Grid for answer boxes */
.options-list {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 22px;
}

/* Taller, roomier answer boxes */
.option-box {
  width: 100%;
  min-height: 96px;
  text-align: left;
  padding: 24px 28px;
  border-radius: 16px;
  border: 1px solid #ffffff38;
  background: linear-gradient(145deg, #ffffff12, #0f172a38);
  color: #ffffff;
  font-size: 1.18rem;
  font-weight: 600;
  line-height: 1.45;
  display: flex;
  align-items: center;
  cursor: pointer;
  transition: background-color 0.18s ease, border-color 0.18s ease, transform 0.12s ease;
}

.option-box:hover {
  background: #ffffff1f;
  border-color: #fbbf2480;
  transform: translateY(-2px);
}

.option-box.selected {
  background: #fbbf24;
  border-color: #fbbf24;
  color: #1f2947;
  box-shadow: 0 10px 24px #fbbf243d;
}

/* Larger Bottom Next / Back Buttons */
.survey-controls {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 28px;
}

.btn-back,
.btn-next {
  padding: 15px 44px;
  border-radius: 999px;
  font-size: 1.12rem;
  font-weight: 700;
  cursor: pointer;
  border: none;
  transition: background-color 0.2s ease, opacity 0.2s ease;
}

.btn-back {
  background-color: #e2e8f0;
  color: #1e293b;
}

.btn-back:hover {
  background-color: #cbd5e1;
}

.btn-next {
  background-color: #fbbf24;
  color: #1f2947;
  box-shadow: 0 12px 28px #fbbf243d;
}

.btn-next:hover:not(:disabled) {
  background-color: #f59e0b;
  transform: translateY(-2px);
}

.btn-next:disabled {
  opacity: 0.45;
  cursor: not-allowed;
}

/* ==================== NON-DIRECTIONAL FADE TRANSITION ==================== */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.22s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

/* Stack to 1 column only on narrow mobile screens */
@media (max-width: 768px) {
  .question-container {
    padding: 32px 22px;
  }

  .options-list {
    grid-template-columns: 1fr;
    gap: 16px;
  }

  .option-box {
    min-height: 72px;
    padding: 18px 20px;
    font-size: 1.05rem;
  }
}
</style>