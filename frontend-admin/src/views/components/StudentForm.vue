<template>
  <BaseModal
    :visible="props.visible"
    @update:visible="emit('update:visible', $event)"
    :title="isEditing ? '编辑学生信息' : '添加新学生'"
    width="500px"
  >
    <form class="student-form" @submit.prevent="handleSubmit">
      <BaseInput
        v-model="form.name"
        label="姓名"
        placeholder="请输入学生姓名"
        :error="errors.name"
      />
      <BaseInput
        v-model="form.major"
        label="专业"
        placeholder="请输入专业名称"
        :error="errors.major"
      />
      <BaseSelect
        v-model="form.grade"
        label="年级"
        placeholder="请选择年级"
        :options="gradeOptions"
        :error="errors.grade"
      />
    </form>
    <template #footer>
      <BaseButton type="default" @click="emit('update:visible', false)">取 消</BaseButton>
      <BaseButton type="primary" :loading="isSubmitting" @click="handleSubmit">
        {{ isEditing ? '保 存' : '确 定' }}
      </BaseButton>
    </template>
  </BaseModal>
</template>

<script setup>
import { ref, reactive, watch } from 'vue'
import BaseButton from '../../components/BaseButton.vue'
import BaseInput from '../../components/BaseInput.vue'
import BaseSelect from '../../components/BaseSelect.vue'
import BaseModal from '../../components/BaseModal.vue'
import { useStudents } from '../../composables/useStudents'
import { useToast } from '../../composables/useToast'

const props = defineProps({
  visible: Boolean,
  editingStudent: {
    type: Object,
    default: null
  }
})

const emit = defineEmits(['update:visible', 'saved'])

const { addStudent, updateStudent } = useStudents()
const toast = useToast()

const isSubmitting = ref(false)
const isEditing = ref(false)
const editingId = ref(null)

const form = reactive({
  name: '',
  major: '',
  grade: ''
})

const errors = reactive({
  name: '',
  major: '',
  grade: ''
})

const gradeOptions = [
  { value: '大一', label: '大一' },
  { value: '大二', label: '大二' },
  { value: '大三', label: '大三' },
  { value: '大四', label: '大四' },
  { value: '研一', label: '研一' },
  { value: '研二', label: '研二' },
  { value: '研三', label: '研三' }
]

const resetForm = () => {
  form.name = ''
  form.major = ''
  form.grade = ''
  errors.name = ''
  errors.major = ''
  errors.grade = ''
}

watch(() => props.editingStudent, (student) => {
  if (student) {
    isEditing.value = true
    editingId.value = student.id
    form.name = student.name
    form.major = student.major
    form.grade = student.grade
    errors.name = ''
    errors.major = ''
    errors.grade = ''
  } else {
    isEditing.value = false
    editingId.value = null
    resetForm()
  }
}, { immediate: true })

const validateForm = () => {
  let isValid = true
  errors.name = ''
  errors.major = ''
  errors.grade = ''

  if (!form.name.trim()) {
    errors.name = '请输入学生姓名'
    isValid = false
  }

  if (!form.major.trim()) {
    errors.major = '请输入专业名称'
    isValid = false
  }

  if (!form.grade) {
    errors.grade = '请选择年级'
    isValid = false
  }

  return isValid
}

const handleSubmit = async () => {
  if (!validateForm()) return

  isSubmitting.value = true
  await new Promise(resolve => setTimeout(resolve, 500))

  if (isEditing.value) {
    updateStudent(editingId.value, {
      name: form.name.trim(),
      major: form.major.trim(),
      grade: form.grade
    })
    toast.success(`学生「${form.name}」信息已更新`)
  } else {
    const newStudent = addStudent({
      name: form.name.trim(),
      major: form.major.trim(),
      grade: form.grade
    })
    toast.success(`学生「${newStudent.name}」添加成功`)
  }

  isSubmitting.value = false
  emit('update:visible', false)
  emit('saved')
  resetForm()
}
</script>

<style scoped>
.student-form {
  display: flex;
  flex-direction: column;
  gap: 20px;
}
</style>
