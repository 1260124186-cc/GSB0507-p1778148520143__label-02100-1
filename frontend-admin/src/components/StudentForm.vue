<template>
  <BaseModal
    :visible="modalVisible"
    @update:visible="handleVisibleChange"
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
      <BaseButton type="default" @click="handleCancel">取 消</BaseButton>
      <BaseButton type="primary" :loading="isSubmitting" @click="handleSubmit">
        {{ isEditing ? '保 存' : '确 定' }}
      </BaseButton>
    </template>
  </BaseModal>
</template>

<script setup>
import { ref, reactive, watch, computed } from 'vue'
import BaseButton from './BaseButton.vue'
import BaseInput from './BaseInput.vue'
import BaseSelect from './BaseSelect.vue'
import BaseModal from './BaseModal.vue'

const props = defineProps({
  visible: {
    type: Boolean,
    default: false
  },
  isEditing: {
    type: Boolean,
    default: false
  },
  student: {
    type: Object,
    default: null
  }
})

const emit = defineEmits(['update:visible', 'submit'])

const isSubmitting = ref(false)

const modalVisible = computed({
  get: () => props.visible,
  set: (val) => emit('update:visible', val)
})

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

const handleVisibleChange = (val) => {
  emit('update:visible', val)
}

watch(() => props.visible, (newVal) => {
  if (newVal && props.isEditing && props.student) {
    form.name = props.student.name
    form.major = props.student.major
    form.grade = props.student.grade
    errors.name = ''
    errors.major = ''
    errors.grade = ''
  } else if (newVal && !props.isEditing) {
    resetForm()
  }
})

const resetForm = () => {
  form.name = ''
  form.major = ''
  form.grade = ''
  errors.name = ''
  errors.major = ''
  errors.grade = ''
}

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

const handleCancel = () => {
  emit('update:visible', false)
}

const handleSubmit = async () => {
  if (!validateForm()) return

  isSubmitting.value = true
  await new Promise(resolve => setTimeout(resolve, 500))

  const studentData = {
    name: form.name.trim(),
    major: form.major.trim(),
    grade: form.grade
  }

  emit('submit', studentData)
  isSubmitting.value = false
  handleCancel()
}
</script>

<style scoped>
.student-form {
  display: flex;
  flex-direction: column;
  gap: 20px;
}
</style>
