<template>
    <Teleport to="body">
        <Transition name="modal">
            <div v-if="modelValue" class="fixed inset-0 z-50 flex items-center justify-center p-4">
                <!-- Backdrop -->
                <div class="absolute inset-0 bg-black/40 backdrop-blur-sm" @click="$emit('update:modelValue', false)" />

                <!-- Modal panel -->
                <div class="relative bg-white rounded-3xl shadow-2xl w-full max-w-lg overflow-hidden">

                    <!-- Top colour bar -->
                    <div class="h-1.5 bg-linear-to-r from-brand-500 to-brand-400" />

                    <div class="p-7">
                        <!-- Header -->
                        <div class="flex items-start justify-between gap-4 mb-4">
                            <div>
                                <span class="badge bg-brand-50 text-brand-700 mb-2 block w-fit">
                                    {{ course?.code }}
                                </span>
                                <h2 class="text-xl font-bold text-gray-900 leading-snug">
                                    {{ course?.title }}
                                </h2>
                            </div>
                            <!-- ปุ่มปิดใน CourseModal.vue -->
                            <button @click="$emit('update:modelValue', false)" class="...">
                                <svg class="w-6 h-6" fill="none" viewBox="0 0 24 24" stroke="currentColor"
                                    stroke-width="1.5">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
                                </svg>
                            </button>
                        </div>

                        <!-- Description -->
                        <p class="text-sm text-gray-600 leading-relaxed mb-5">
                            {{ course?.description }}
                        </p>

                        <!-- Progress -->
                        <div class="mb-5">
                            <div class="flex justify-between mb-1.5">
                                <span class="text-xs font-semibold text-gray-600">Overall Progress</span>
                                <span class="text-xs font-bold text-brand-600">{{ course?.progress }}%</span>
                            </div>
                            <div class="h-2.5 bg-gray-100 rounded-full overflow-hidden">
                                <div class="h-full bg-linear-to-r from-brand-500 to-brand-400 rounded-full transition-all duration-700"
                                    :style="{ width: (course?.progress ?? 0) + '%' }" />
                            </div>
                        </div>

                        <!-- Info tiles — v-for reuse -->
                        <div class="grid grid-cols-2 gap-3 mb-6">
                            <div v-for="info in infoTiles" :key="info.label" class="bg-gray-50 rounded-xl px-4 py-3">
                                <p class="text-xs text-gray-400 mb-0.5">{{ info.label }}</p>
                                <p class="text-sm font-semibold text-gray-800">{{ info.value ?? '—' }}</p>
                            </div>
                        </div>

                        <!-- Actions -->
                        <div class="flex gap-3">
                            <button class="btn-primary flex-1"
                                @click="$emit('submit', course); $emit('update:modelValue', false)">
                                Submit Assignment
                            </button>
                            <button class="btn-outline" @click="$emit('update:modelValue', false)">
                                Close
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </Transition>
    </Teleport>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
    modelValue: { type: Boolean, required: true },
    course: { type: Object, default: null },
})
defineEmits(['update:modelValue', 'submit'])

const infoTiles = computed(() => [
    { label: 'Status', value: props.course?.status },
    { label: 'Instructor', value: props.course?.instructor },
    { label: 'Credits', value: props.course?.credits },
    { label: 'Semester', value: props.course?.semester },
])
</script>

<style scoped>
.modal-enter-active,
.modal-leave-active {
    transition: opacity 0.2s;
}

.modal-enter-from,
.modal-leave-to {
    opacity: 0;
}
</style>