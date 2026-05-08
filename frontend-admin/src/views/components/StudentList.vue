<template>
  <section class="el-card">
    <div class="el-card__header">
      <div class="card-title-wrapper">
        <svg class="card-icon" viewBox="0 0 1024 1024" fill="currentColor">
          <path d="M880 112H144c-17.7 0-32 14.3-32 32v736c0 17.7 14.3 32 32 32h736c17.7 0 32-14.3 32-32V144c0-17.7-14.3-32-32-32zm-40 728H184V184h656v656z"/>
          <path d="M492 400h184c4.4 0 8-3.6 8-8v-48c0-4.4-3.6-8-8-8H492c-4.4 0-8 3.6-8 8v48c0 4.4 3.6 8 8 8zm0 144h184c4.4 0 8-3.6 8-8v-48c0-4.4-3.6-8-8-8H492c-4.4 0-8 3.6-8 8v48c0 4.4 3.6 8 8 8zm0 144h184c4.4 0 8-3.6 8-8v-48c0-4.4-3.6-8-8-8H492c-4.4 0-8 3.6-8 8v48c0 4.4 3.6 8 8 8zM340 368a40 40 0 1 0 80 0 40 40 0 1 0-80 0zm0 144a40 40 0 1 0 80 0 40 40 0 1 0-80 0zm0 144a40 40 0 1 0 80 0 40 40 0 1 0-80 0z"/>
        </svg>
        <span class="card-title">学生列表</span>
        <span class="el-tag">共 {{ studentCount }} 人</span>
      </div>
      <BaseButton type="primary" @click="$emit('add')">
        <svg viewBox="0 0 1024 1024" fill="currentColor" class="btn-icon">
          <path d="M482 152h60q8 0 8 8v704q0 8-8 8h-60q-8 0-8-8V160q0-8 8-8z"/>
          <path d="M176 474h672q8 0 8 8v60q0 8-8 8H176q-8 0-8-8v-60q0-8 8-8z"/>
        </svg>
        添加学生
      </BaseButton>
    </div>
    <div class="el-card__body">
      <DataTable :columns="columns" :data="students">
        <template #id="{ row }">
          <span class="student-id">{{ row.id }}</span>
        </template>
        <template #name="{ row }">
          <div class="student-name">
            <span class="name-avatar">{{ row.name.charAt(0) }}</span>
            <span>{{ row.name }}</span>
          </div>
        </template>
        <template #grade="{ row }">
          <span class="el-tag el-tag--info">{{ row.grade }}</span>
        </template>
        <template #actions="{ row }">
          <div class="action-buttons">
            <BaseButton type="primary" size="small" plain @click="$emit('edit', row)">
              编辑
            </BaseButton>
            <BaseButton type="danger" size="small" plain @click="$emit('delete', row)">
              删除
            </BaseButton>
          </div>
        </template>
      </DataTable>
    </div>
  </section>
</template>

<script setup>
import BaseButton from '../../components/BaseButton.vue'
import DataTable from '../../components/DataTable.vue'
import { useStudents } from '../../composables/useStudents'

defineEmits(['add', 'edit', 'delete'])

const { students, studentCount } = useStudents()

const columns = [
  { key: 'id', title: '学号', width: '120px' },
  { key: 'name', title: '姓名', width: '160px' },
  { key: 'major', title: '专业' },
  { key: 'grade', title: '年级', width: '100px' },
  { key: 'actions', title: '操作', width: '160px' }
]
</script>

<style scoped>
.el-card {
  background: var(--color-bg-container);
  border-radius: var(--border-radius-md);
  border: 1px solid var(--color-border-lighter);
  box-shadow: var(--shadow-lighter);
  overflow: hidden;
}

.el-card__header {
  padding: 16px 20px;
  border-bottom: 1px solid var(--color-border-lighter);
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: linear-gradient(180deg, var(--color-fill-lighter) 0%, var(--color-bg-container) 100%);
}

.card-title-wrapper {
  display: flex;
  align-items: center;
  gap: 10px;
}

.card-icon {
  width: 20px;
  height: 20px;
  color: var(--color-primary);
}

.card-title {
  font-size: var(--font-size-medium);
  font-weight: 600;
  color: var(--color-text-primary);
}

.el-tag {
  display: inline-flex;
  align-items: center;
  height: 24px;
  padding: 0 10px;
  font-size: var(--font-size-extra-small);
  border-radius: var(--border-radius-base);
  white-space: nowrap;
}

.el-tag--info {
  background-color: var(--color-info-light);
  border: 1px solid #d3d4d6;
  color: var(--color-info);
}

.el-card__body {
  padding: 20px;
}

.student-id {
  font-family: 'Monaco', 'Menlo', 'Ubuntu Mono', monospace;
  font-size: var(--font-size-small);
  color: var(--color-text-secondary);
  background: var(--color-fill-light);
  padding: 4px 10px;
  border-radius: var(--border-radius-base);
  border: 1px solid var(--color-border-lighter);
}

.student-name {
  display: flex;
  align-items: center;
  gap: 10px;
}

.name-avatar {
  width: 32px;
  height: 32px;
  background: linear-gradient(135deg, var(--color-primary-light-7) 0%, var(--color-primary-light-5) 100%);
  color: var(--color-primary);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: var(--font-size-small);
  font-weight: 600;
}

.action-buttons {
  display: flex;
  gap: 8px;
}

.btn-icon {
  width: 14px;
  height: 14px;
  margin-right: 4px;
}

@media (max-width: 768px) {
  .el-card__header {
    flex-direction: column;
    gap: 12px;
    align-items: flex-start;
  }

  .action-buttons {
    flex-direction: column;
  }
}
</style>
