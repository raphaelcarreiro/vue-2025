<script setup lang="ts">
import { ref } from 'vue'

const emit = defineEmits<{
  addTask: [newTask: string]
}>()

const newTask = ref('')
const error = ref('')

function handleSubmit() {
  if (!newTask.value.trim()) {
    error.value = 'Please enter a task.'
    return
  }

  emit('addTask', newTask.value)
  newTask.value = ''
}
</script>

<template>
  <form @submit.prevent="handleSubmit">
    <label for="task">
      New Task
      <input v-model="newTask" type="text" name="newTask" :aria-invalid="!!error" @input="error = ''" />
      <small v-if="error" id="invalid-helper">
        {{ error }}
      </small>
    </label>

    <div class="button-container">
      <button>Add</button>
    </div>
  </form>
</template>

<style scoped>
.button-container {
  display: flex;
  justify-content: flex-end;
}
</style>
