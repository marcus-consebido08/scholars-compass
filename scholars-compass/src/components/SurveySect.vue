<script setup>
import { ref, computed } from 'vue'

// Emits the completed answers object to App.vue when the user finishes the survey
const emit = defineEmits(['submit-survey'])

// ==================== EASY-TO-EDIT QUESTIONS PLACEHOLDER ====================
// Add, remove, or edit objects in this array anytime.
const questions = ref([
  {
    id: 'q1',
    question: 'Question 1 Placeholder: What field or program are you interested in?',
    options: [
      'Answer Option A (e.g., Engineering & Architecture)',
      'Answer Option B (e.g., Information Technology & Computer Science)',
      'Answer Option C (e.g., Health & Allied Sciences)',
      'Answer Option D (e.g., Natural & Applied Sciences)'
    ]
  },
  {
    id: 'q2',
    question: 'Question 2 Placeholder: What is your preferred tuition budget range?',
    options: [
      'Answer Option A (e.g., Free Tuition / Public State University)',
      'Answer Option B (e.g., Low to Moderate)',
      'Answer Option C (e.g., Flexible / Private Institution)'
    ]
  },
  {
    id: 'q3',
    question: 'Question 3 Placeholder: Which location or distance do you prefer?',
    options: [
      'Answer Option A (e.g., Within Batangas)',
      'Answer Option B (e.g., Nearby CALABARZON)',
      'Answer Option C (e.g., Metro Manila)',
      'Answer Option D (e.g., Anywhere)'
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
        <h2>College Preference Survey</h2>
        <p class="step-indicator">
          Question {{ currentStep + 1 }} of {{ questions.length }}
        </p>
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
  background-color: #ffffff;
  color: #1e293b;
  font-family: system-ui, -apple-system, sans-serif;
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

.survey-header h2 {
  margin: 0 0 8px;
  font-size: clamp(2.2rem, 4.2vw, 3.1rem);
  font-weight: 800;
  color: #1e293b;
}

.step-indicator {
  margin: 0;
  font-size: 1.15rem;
  font-weight: 600;
  color: #64748b;
}

/* Scaled-up slate-blue question container */
.question-container {
  background-color: #8fa1b5;
  border-radius: 22px;
  padding: 52px 56px;
  box-shadow: 0 14px 34px rgba(15, 23, 42, 0.12);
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
  border: 2px solid rgba(255, 255, 255, 0.5);
  background-color: rgba(255, 255, 255, 0.2);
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
  background-color: rgba(255, 255, 255, 0.32);
  border-color: #ffffff;
  transform: translateY(-2px);
}

.option-box.selected {
  background-color: #464d6b;
  border-color: #ffffff;
  color: #ffffff;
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
  background-color: #464d6b;
  color: #ffffff;
}

.btn-next:hover:not(:disabled) {
  background-color: #2f354d;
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