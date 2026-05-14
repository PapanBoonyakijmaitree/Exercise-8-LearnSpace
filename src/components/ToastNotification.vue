<template>
    <Teleport to="body">
        <div class="fixed bottom-6 right-6 z-[100] pointer-events-none flex flex-col gap-2 items-end">
            <TransitionGroup name="toast" tag="div" class="flex flex-col gap-2 items-end">
                <div v-for="t in toasts" :key="t.id" :class="[
                    'pointer-events-auto flex items-start gap-3 px-4 py-3.5 rounded-2xl shadow-xl w-72',
                    bgClass(t.type),
                ]">
                    <svg class="w-6 h-6 text-white shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor"
                        stroke-width="2">
                        <path stroke-linecap="round" stroke-linejoin="round" :d="getIconPath(t.type)" />
                    </svg>

                    <div class="flex-1 min-w-0">
                        <p v-if="t.title" class="text-sm font-bold text-white">{{ t.title }}</p>
                        <p class="text-xs text-white/90">{{ t.message }}</p>
                    </div>
                </div>
            </TransitionGroup>
        </div>
    </Teleport>
</template>

<script setup>
import { ref } from 'vue'

const toasts = ref([])
let counter = 0

function bgClass(type) {
    return {
        success: 'bg-green-600',
        error: 'bg-red-600',
        warning: 'bg-amber-500',
        info: 'bg-brand-600',
    }[type] ?? 'bg-brand-600'
}

function getIconPath(type) {
    const icons = {
        success: 'M9 12.75L11.25 15 15 9.75M21 12a9 9 0 11-18 0 9 9 0 0118 0z',
        error: 'M12 9v3.75m9-.75a9 9 0 11-18 0 9 9 0 0118 0zm-9 3.75h.008v.008H12v-.008z',
        warning: 'M12 9v3.75m-9.303 3.376c-.866 1.5.217 3.374 1.948 3.374h14.71c1.73 0 2.813-1.874 1.948-3.374L13.949 3.378c-.866-1.5-3.032-1.5-3.898 0L2.697 16.126zM12 15.75h.008v.008H12v-.008z',
        info: 'M11.25 11.25l.041-.02a.75.75 0 011.063.852l-.708 2.836a.75.75 0 001.063.853l.041-.021M21 12a9 9 0 11-18 0 9 9 0 0118 0zm-9-3.75h.008v.008H12v-.008z'
    }
    return icons[type] || icons.info
}

function remove(id) {
    toasts.value = toasts.value.filter(t => t.id !== id)
}

function add({ type = 'info', title = '', message = '', duration = 3500 } = {}) {
    const id = ++counter
    toasts.value.push({ id, type, title, message })
    if (duration > 0) setTimeout(() => remove(id), duration)
}

defineExpose({ add })
</script>

<style scoped>
.toast-enter-active {
    transition: all 0.35s cubic-bezier(0.16, 1, 0.3, 1);
}

.toast-leave-active {
    transition: all 0.2s ease;
}

.toast-enter-from {
    opacity: 0;
    transform: translateX(110%);
}

.toast-leave-to {
    opacity: 0;
    transform: translateX(110%) scale(0.9);
}
</style>