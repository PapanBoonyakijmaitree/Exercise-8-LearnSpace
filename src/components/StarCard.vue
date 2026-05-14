<template>
  <div class="stat-card hover:shadow-md transition-shadow duration-200">
    <p class="text-sm text-gray-500 font-medium">{{ label }}</p>
    <p class="text-3xl font-bold text-gray-900 mt-1 tracking-tight">{{ value }}</p>
    <p v-if="sub" class="text-xs text-gray-400 mt-0.5">{{ sub }}</p>
  </div>
</template>

<script setup>
defineProps({
  label: { type: String,           required: true },
  value: { type: [String, Number], required: true },
  sub:   { type: String,           default: '' },
})
</script>