<script setup lang="ts">
import { computed, ref } from 'vue'
import TaskForm from './components/task-form.vue'
import type { Task, TaskFilter } from './types'
import TaskList from './components/task-list.vue'
import FilterButton from './components/filter-button.vue'

const tasks = ref<Task[]>([])
const totalDone = computed(() => tasks.value.filter((task) => task.done).length)

const filter = ref<TaskFilter>('all')

const filteredTasks = computed(() => {
  const mapping = {
    all: tasks.value,
    todo: tasks.value.filter((task) => !task.done),
    done: tasks.value.filter((task) => task.done),
  }

  return mapping[filter.value] || tasks
})

function addTask(newTask: string) {
  tasks.value.push({
    id: crypto.randomUUID(),
    title: newTask,
    done: false,
  })
}

function toggleTaskDone(id: string) {
  const task = tasks.value.find((task) => task.id === id)

  if (task) {
    task.done = !task.done
  }
}

function handleRemoveTask(id: string) {
  tasks.value = tasks.value.filter((task) => task.id !== id)
}

function handleFilterChange(value: TaskFilter) {
  filter.value = value
}
</script>

<template>
  <main>
    <h1>Tasks App</h1>
    <TaskForm @add-task="addTask" />

    <h3 v-if="!tasks.length">Add a task to get started.</h3>
    <h3 v-else>{{ totalDone }} / {{ tasks.length }} tasks completed</h3>

    <div v-if="tasks.length" class="button-container">
      <FilterButton :current-filter="filter" :filter="'all'" @on-filter-change="handleFilterChange" />
      <FilterButton :current-filter="filter" :filter="'todo'" @on-filter-change="handleFilterChange" />
      <FilterButton :current-filter="filter" :filter="'done'" @on-filter-change="handleFilterChange" />
    </div>

    <TaskList :tasks="filteredTasks" @toggle-done="toggleTaskDone" @remove-task="handleRemoveTask" />
  </main>
</template>

<style scoped>
main {
  max-width: 800px;
  margin: 1rem auto;
}

.button-container {
  display: flex;
  justify-content: flex-end;
  gap: 0.5rem;
}
</style>
