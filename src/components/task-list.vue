<script lang="ts" setup>
import type { Task } from '@/types'

type Props = {
  tasks: Task[]
}

type Emits = {
  toggleDone: [id: string]
  removeTask: [id: string]
}

const props = defineProps<Props>()
const emits = defineEmits<Emits>()
</script>

<template>
  <TransitionGroup name="task-list" tag="div" class="task-list">
    <article v-for="task in props.tasks" :key="task.id">
      <label>
        <input type="checkbox" @input="emits('toggleDone', task.id)" :checked="task.done" />
        <span class="task-title" :class="{ done: task.done }">{{ task.title }}</span>
      </label>
      <button class="outline" @click="emits('removeTask', task.id)">Remove</button>
    </article>
  </TransitionGroup>
</template>

<style scoped>
.task-list {
  margin-top: 1rem;
}

.task-list article {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  justify-content: space-between;
}

.done {
  text-decoration: line-through;
}

.task-list-move,
.task-list-enter-active,
.task-list-leave-active {
  transition: all 0.5s ease;
}

.task-list-enter-from,
.task-list-leave-to {
  opacity: 0;
  transform: translateX(300px);
}
</style>
