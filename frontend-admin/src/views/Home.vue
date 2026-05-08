<template>
  <div class="home-page">
    <header class="el-header">
      <div class="header-content">
        <div class="header-left">
          <div class="logo-wrapper">
            <span class="logo-icon">🎓</span>
            <h1 class="logo-title">学生信息管理系统</h1>
          </div>
        </div>
        <div class="header-right">
          <div class="user-dropdown" @click="toggleDropdown" v-click-outside="closeDropdown">
            <div class="user-avatar">
              <svg viewBox="0 0 1024 1024" fill="currentColor">
                <path d="M512 64C264.6 64 64 264.6 64 512s200.6 448 448 448 448-200.6 448-448S759.4 64 512 64zm0 820c-205.4 0-372-166.6-372-372s166.6-372 372-372 372 166.6 372 372-166.6 372-372 372z"/>
                <path d="M512 304c-88.4 0-160 71.6-160 160s71.6 160 160 160 160-71.6 160-160-71.6-160-160-160zm0 256c-52.9 0-96-43.1-96-96s43.1-96 96-96 96 43.1 96 96-43.1 96-96 96zm0 128c-167.7 0-312.4 99.5-378.4 242.8 35.3 39.7 77.8 72.5 125.4 96.4C302.4 940.8 402.5 884 512 884s209.6 56.8 253 143.2c47.6-23.9 90.1-56.7 125.4-96.4C824.4 787.5 679.7 688 512 688z"/>
              </svg>
            </div>
            <span class="username">{{ username === 'admin' ? '超级管理员' : username }}</span>
            <svg class="dropdown-arrow" :class="{ 'is-open': showDropdown }" viewBox="0 0 1024 1024">
              <path d="M488.832 344.32l-339.84 356.672a32 32 0 0 0 0 44.16l.384.384a29.44 29.44 0 0 0 42.688 0l320-335.872 319.872 335.872a29.44 29.44 0 0 0 42.688 0l.384-.384a32 32 0 0 0 0-44.16L535.168 344.32a32 32 0 0 0-46.336 0z" fill="currentColor"/>
            </svg>
            <Transition name="el-zoom-in-top">
              <div v-if="showDropdown" class="dropdown-menu">
                <div class="dropdown-item" @click="handleLogout">
                  <svg viewBox="0 0 1024 1024" fill="currentColor">
                    <path d="M868 732h-70.3c-4.8 0-9.3 2.1-12.3 5.8-7 8.5-14.5 16.7-22.4 24.5a353.84 353.84 0 0 1-112.7 75.9A352.8 352.8 0 0 1 512.4 866c-47.9 0-94.3-9.4-137.9-27.8a353.84 353.84 0 0 1-112.7-75.9 353.28 353.28 0 0 1-76-112.5C167.3 606.2 158 559.9 158 512s9.4-94.2 27.8-137.8c17.8-42.1 43.4-80 76-112.5s70.5-58.1 112.7-75.9c43.6-18.4 90-27.8 137.9-27.8 47.9 0 94.3 9.3 137.9 27.8 42.2 17.8 80.1 43.4 112.7 75.9 7.9 7.9 15.3 16.1 22.4 24.5 3 3.7 7.6 5.8 12.3 5.8H868c6.3 0 10.2-7 6.7-12.3C798 160.5 663.8 81.6 511.3 82 271.7 82.6 79.6 277.1 82 516.4 84.4 751.9 276.2 942 512.4 942c152.1 0 285.7-78.8 362.3-197.7 3.4-5.3-.4-12.3-6.7-12.3zm88.9-226.3L815 393.7c-5.3-4.2-13-.4-13 6.3v76H488c-4.4 0-8 3.6-8 8v56c0 4.4 3.6 8 8 8h314v76c0 6.7 7.8 10.5 13 6.3l141.9-112a8 8 0 0 0 0-12.6z"/>
                  </svg>
                  退出登录
                </div>
              </div>
            </Transition>
          </div>
        </div>
      </div>
    </header>

    <main class="el-main">
      <div class="main-container">
        <StatisticsCards
          :studentCount="studentCount"
          :gradeCount="gradeOptions.length"
          :majorCount="majorCount"
        />
        <StudentList
          :students="students"
          @add="openAddModal"
          @edit="openEditModal"
          @delete="openDeleteConfirm"
        />
      </div>
    </main>

    <footer class="el-footer">
      <p>© 2024 学生信息管理系统 · 基于 Vue 3 + Vite 构建</p>
    </footer>

    <StudentForm
      v-model:visible="showStudentModal"
      :isEditing="isEditing"
      :student="editingStudent"
      @submit="handleFormSubmit"
    />

    <ConfirmDialog
      v-model:visible="showDeleteConfirm"
      type="danger"
      title="删除确认"
      :message="`确定要删除学生「${deleteTarget?.name}」吗？删除后数据将无法恢复。`"
      confirm-text="确认删除"
      @confirm="confirmDelete"
    />
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import ConfirmDialog from '../components/ConfirmDialog.vue'
import StatisticsCards from '../components/StatisticsCards.vue'
import StudentList from '../components/StudentList.vue'
import StudentForm from '../components/StudentForm.vue'
import { useAuth } from '../composables/useAuth'
import { useStudents } from '../composables/useStudents'
import { useToast } from '../composables/useToast'

const { logout, getUsername } = useAuth()
const { students, studentCount, addStudent, updateStudent, deleteStudent } = useStudents()
const toast = useToast()

const username = computed(() => getUsername())
const showDropdown = ref(false)
const showStudentModal = ref(false)
const showDeleteConfirm = ref(false)
const isEditing = ref(false)
const editingStudent = ref(null)
const deleteTarget = ref(null)

const gradeOptions = [
  { value: '大一', label: '大一' },
  { value: '大二', label: '大二' },
  { value: '大三', label: '大三' },
  { value: '大四', label: '大四' },
  { value: '研一', label: '研一' },
  { value: '研二', label: '研二' },
  { value: '研三', label: '研三' }
]

const majorCount = computed(() => {
  const majors = new Set(students.value.map(s => s.major))
  return majors.size
})

const toggleDropdown = () => {
  showDropdown.value = !showDropdown.value
}

const closeDropdown = () => {
  showDropdown.value = false
}

const vClickOutside = {
  mounted(el, binding) {
    el._clickOutside = (event) => {
      if (!(el === event.target || el.contains(event.target))) {
        binding.value()
      }
    }
    document.addEventListener('click', el._clickOutside)
  },
  unmounted(el) {
    document.removeEventListener('click', el._clickOutside)
  }
}

const openAddModal = () => {
  isEditing.value = false
  editingStudent.value = null
  showStudentModal.value = true
}

const openEditModal = (student) => {
  isEditing.value = true
  editingStudent.value = student
  showStudentModal.value = true
}

const handleFormSubmit = (studentData) => {
  if (isEditing.value) {
    updateStudent(editingStudent.value.id, studentData)
    toast.success(`学生「${studentData.name}」信息已更新`)
  } else {
    const newStudent = addStudent(studentData)
    toast.success(`学生「${newStudent.name}」添加成功`)
  }
}

const openDeleteConfirm = (student) => {
  deleteTarget.value = student
  showDeleteConfirm.value = true
}

const confirmDelete = () => {
  if (deleteTarget.value) {
    deleteStudent(deleteTarget.value.id)
    toast.success(`学生「${deleteTarget.value.name}」已删除`)
    deleteTarget.value = null
  }
}

const handleLogout = () => {
  closeDropdown()
  logout()
  toast.info('已退出登录')
}
</script>

<style scoped>
.home-page {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background: var(--color-bg-page);
}

.el-header {
  background: linear-gradient(135deg, #409eff 0%, #337ecc 100%);
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
  position: sticky;
  top: 0;
  z-index: 100;
}

.header-content {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 24px;
  height: 60px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.header-left {
  display: flex;
  align-items: center;
}

.logo-wrapper {
  display: flex;
  align-items: center;
  gap: 12px;
}

.logo-icon {
  font-size: 28px;
  filter: drop-shadow(0 2px 4px rgba(0, 0, 0, 0.2));
}

.logo-title {
  font-size: 18px;
  font-weight: 600;
  color: #fff;
  letter-spacing: 1px;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.1);
}

.header-right {
  display: flex;
  align-items: center;
}

.user-dropdown {
  position: relative;
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 6px 12px;
  cursor: pointer;
  border-radius: var(--border-radius-round);
  background: rgba(255, 255, 255, 0.15);
  transition: all var(--transition-fast);
}

.user-dropdown:hover {
  background: rgba(255, 255, 255, 0.25);
}

.user-avatar {
  width: 32px;
  height: 32px;
  background: #fff;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--color-primary);
}

.user-avatar svg {
  width: 20px;
  height: 20px;
}

.username {
  font-size: var(--font-size-base);
  font-weight: 500;
  color: #fff;
}

.dropdown-arrow {
  width: 12px;
  height: 12px;
  color: rgba(255, 255, 255, 0.8);
  transition: transform var(--transition-fast);
  transform: rotate(180deg);
}

.dropdown-arrow.is-open {
  transform: rotate(0deg);
}

.dropdown-menu {
  position: absolute;
  top: calc(100% + 8px);
  right: 0;
  min-width: 150px;
  background: var(--color-bg-overlay);
  border: 1px solid var(--color-border-lighter);
  border-radius: var(--border-radius-md);
  box-shadow: var(--shadow-light);
  overflow: hidden;
  z-index: 1000;
}

.dropdown-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 12px 16px;
  font-size: var(--font-size-base);
  color: var(--color-text-regular);
  cursor: pointer;
  transition: all var(--transition-fast);
}

.dropdown-item:hover {
  background: var(--color-danger-light);
  color: var(--color-danger);
}

.dropdown-item svg {
  width: 16px;
  height: 16px;
}

.el-main {
  flex: 1;
  padding: 24px;
}

.main-container {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.el-footer {
  background: var(--color-bg-container);
  border-top: 1px solid var(--color-border-lighter);
  padding: 16px;
  text-align: center;
}

.el-footer p {
  font-size: var(--font-size-small);
  color: var(--color-text-secondary);
}

.el-zoom-in-top-enter-active,
.el-zoom-in-top-leave-active {
  opacity: 1;
  transform: scaleY(1);
  transition: transform var(--transition-fast), opacity var(--transition-fast);
  transform-origin: center top;
}

.el-zoom-in-top-enter-from,
.el-zoom-in-top-leave-to {
  opacity: 0;
  transform: scaleY(0);
}

@media (max-width: 768px) {
  .header-content {
    padding: 0 16px;
  }

  .logo-title {
    font-size: 16px;
  }
}
</style>
