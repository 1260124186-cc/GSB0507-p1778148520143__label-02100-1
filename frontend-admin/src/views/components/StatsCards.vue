<template>
  <div class="stats-row">
    <div class="stat-card stat-card--primary">
      <div class="stat-icon">
        <svg viewBox="0 0 1024 1024" fill="currentColor">
          <path d="M512 64C264.6 64 64 264.6 64 512s200.6 448 448 448 448-200.6 448-448S759.4 64 512 64zm0 820c-205.4 0-372-166.6-372-372s166.6-372 372-372 372 166.6 372 372-166.6 372-372 372z"/>
          <path d="M512 304c-88.4 0-160 71.6-160 160s71.6 160 160 160 160-71.6 160-160-71.6-160-160-160zm0 256c-52.9 0-96-43.1-96-96s43.1-96 96-96 96 43.1 96 96-43.1 96-96 96z"/>
        </svg>
      </div>
      <div class="stat-content">
        <div class="stat-value">{{ studentCount }}</div>
        <div class="stat-label">学生总数</div>
      </div>
    </div>
    <div class="stat-card stat-card--success">
      <div class="stat-icon">
        <svg viewBox="0 0 1024 1024" fill="currentColor">
          <path d="M880 112H144c-17.7 0-32 14.3-32 32v736c0 17.7 14.3 32 32 32h736c17.7 0 32-14.3 32-32V144c0-17.7-14.3-32-32-32zm-40 728H184V184h656v656z"/>
          <path d="M492 400h184c4.4 0 8-3.6 8-8v-48c0-4.4-3.6-8-8-8H492c-4.4 0-8 3.6-8 8v48c0 4.4 3.6 8 8 8zm0 144h184c4.4 0 8-3.6 8-8v-48c0-4.4-3.6-8-8-8H492c-4.4 0-8 3.6-8 8v48c0 4.4 3.6 8 8 8zm0 144h184c4.4 0 8-3.6 8-8v-48c0-4.4-3.6-8-8-8H492c-4.4 0-8 3.6-8 8v48c0 4.4 3.6 8 8 8zM340 368a40 40 0 1 0 80 0 40 40 0 1 0-80 0zm0 144a40 40 0 1 0 80 0 40 40 0 1 0-80 0zm0 144a40 40 0 1 0 80 0 40 40 0 1 0-80 0z"/>
        </svg>
      </div>
      <div class="stat-content">
        <div class="stat-value">{{ gradeCount }}</div>
        <div class="stat-label">年级数量</div>
      </div>
    </div>
    <div class="stat-card stat-card--warning">
      <div class="stat-icon">
        <svg viewBox="0 0 1024 1024" fill="currentColor">
          <path d="M928 160H96c-17.7 0-32 14.3-32 32v640c0 17.7 14.3 32 32 32h832c17.7 0 32-14.3 32-32V192c0-17.7-14.3-32-32-32zm-40 632H136V232h752v560z"/>
          <path d="M610.3 476h-82.6c-1.7 0-3.1 1.4-3.1 3.1v45.8c0 1.7 1.4 3.1 3.1 3.1h82.6c1.7 0 3.1-1.4 3.1-3.1v-45.8c0-1.7-1.4-3.1-3.1-3.1zm0 144h-82.6c-1.7 0-3.1 1.4-3.1 3.1v45.8c0 1.7 1.4 3.1 3.1 3.1h82.6c1.7 0 3.1-1.4 3.1-3.1v-45.8c0-1.7-1.4-3.1-3.1-3.1zM496.3 332h-82.6c-1.7 0-3.1 1.4-3.1 3.1v45.8c0 1.7 1.4 3.1 3.1 3.1h82.6c1.7 0 3.1-1.4 3.1-3.1v-45.8c0-1.7-1.4-3.1-3.1-3.1zm0 144h-82.6c-1.7 0-3.1 1.4-3.1 3.1v45.8c0 1.7 1.4 3.1 3.1 3.1h82.6c1.7 0 3.1-1.4 3.1-3.1v-45.8c0-1.7-1.4-3.1-3.1-3.1zm0 144h-82.6c-1.7 0-3.1 1.4-3.1 3.1v45.8c0 1.7 1.4 3.1 3.1 3.1h82.6c1.7 0 3.1-1.4 3.1-3.1v-45.8c0-1.7-1.4-3.1-3.1-3.1z"/>
        </svg>
      </div>
      <div class="stat-content">
        <div class="stat-value">{{ majorCount }}</div>
        <div class="stat-label">专业数量</div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'
import { useStudents } from '../../composables/useStudents'

const { students, studentCount } = useStudents()

const gradeCount = 7

const majorCount = computed(() => {
  const majors = new Set(students.value.map(s => s.major))
  return majors.size
})
</script>

<style scoped>
.stats-row {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

.stat-card {
  background: var(--color-bg-container);
  border-radius: var(--border-radius-md);
  padding: 24px;
  display: flex;
  align-items: center;
  gap: 20px;
  box-shadow: var(--shadow-lighter);
  border: 1px solid var(--color-border-lighter);
  transition: all var(--transition-fast);
}

.stat-card:hover {
  transform: translateY(-2px);
  box-shadow: var(--shadow-light);
}

.stat-icon {
  width: 56px;
  height: 56px;
  border-radius: var(--border-radius-md);
  display: flex;
  align-items: center;
  justify-content: center;
}

.stat-icon svg {
  width: 28px;
  height: 28px;
}

.stat-card--primary .stat-icon {
  background: var(--color-primary-light-9);
  color: var(--color-primary);
}

.stat-card--success .stat-icon {
  background: var(--color-success-light);
  color: var(--color-success);
}

.stat-card--warning .stat-icon {
  background: var(--color-warning-light);
  color: var(--color-warning);
}

.stat-content {
  flex: 1;
}

.stat-value {
  font-size: 28px;
  font-weight: 700;
  color: var(--color-text-primary);
  line-height: 1.2;
}

.stat-label {
  font-size: var(--font-size-small);
  color: var(--color-text-secondary);
  margin-top: 4px;
}

@media (max-width: 768px) {
  .stats-row {
    grid-template-columns: 1fr;
  }
}
</style>
