<template>
  <div class="card p-6 flex flex-col gap-4 hover:shadow-md transition-shadow duration-200">

    <!-- Header row: course code badge + status badge -->
    <div class="flex items-center justify-between gap-2">
      <span class="px-3 py-1 bg-brand-50 text-brand-700 text-xs font-bold rounded-full">{{ course.code }}</span>
      <span :class="['px-3 py-1 text-[10px] font-bold rounded-full tracking-wider', statusClass]">{{ course.status }}</span>
    </div>

    <!-- Title & description -->
    <div class="flex-1">
      <h3 class="font-bold text-gray-900 text-lg leading-snug">{{ course.title }}</h3>
      <p class="text-sm text-gray-500 mt-1 leading-relaxed">{{ course.description }}</p>
    </div>

    <!-- Progress bar -->
    <div>
      <div class="flex justify-between items-center mb-1.5">
        <span class="text-xs text-gray-500 font-medium">Progress</span>
        <span class="text-xs font-bold text-brand-600">{{ course.progress }}%</span>
      </div>
      <div class="h-2 bg-gray-100 rounded-full overflow-hidden">
        <div
          class="h-full bg-brand-600 rounded-full transition-all duration-700 ease-out"
          :style="{ width: course.progress + '%' }"
        />
      </div>
    </div>

    <!-- Action buttons -->
    <div class="flex items-center gap-2">
      <button class="btn-primary flex-1" @click="$emit('view', course)">
        View Course Details
      </button>
      <button class="btn-outline flex-1" @click="$emit('submit', course)">
        Submit Assignment
      </button>
    </div>

  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  course: { type: Object, required: true },
})
defineEmits(['view', 'submit'])

const statusClass = computed(() => {
  const map = {
    'In Progress': 'bg-amber-100 text-amber-700',
    'Completed':   'bg-green-100 text-green-700',
    'Not Started': 'bg-gray-100  text-gray-600',
  }
  return map[props.course.status] ?? 'bg-gray-100 text-gray-600'
})
</script>