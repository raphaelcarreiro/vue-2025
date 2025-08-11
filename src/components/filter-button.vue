<script lang="ts" setup>
import type { TaskFilter } from '@/types'

type Props = {
  filter: TaskFilter
  currentFilter: TaskFilter
}

type Emits = {
  onFilterChange: [filter: TaskFilter]
}

const props = defineProps<Props>()
const emits = defineEmits<Emits>()
</script>

<template>
  <button
    @click="emits('onFilterChange', props.filter)"
    class="secondary"
    :class="{ contrast: props.currentFilter === props.filter }"
  >
    {{ props.filter }}
  </button>
</template>

<style scoped>
button {
  text-transform: capitalize;
}
</style>
