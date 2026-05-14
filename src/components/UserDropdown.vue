<template>
    <div class="relative" ref="dropdownRef">
        <!-- Trigger button -->
        <button @click="open = !open"
            class="flex items-center gap-2 px-3 py-1.5 rounded-2xl border border-gray-200 hover:bg-gray-50 transition-all duration-150 cursor-pointer">
            <div class="w-7 h-7 rounded-full bg-brand-100 flex items-center justify-center shrink-0">
                <span class="text-brand-700 text-xs font-bold">{{ initials }}</span>
            </div>
            <span class="text-sm font-medium text-gray-700 hidden sm:block">{{ user.name }}</span>
            <svg :class="['w-3.5 h-3.5 text-gray-400 transition-transform duration-200', open && 'rotate-180']"
                fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
            </svg>
        </button>

        <!-- Dropdown panel -->
        <Transition name="dropdown">
            <div v-if="open"
                class="absolute right-0 mt-2 w-48 bg-white rounded-2xl border border-gray-100 shadow-lg py-1.5 z-50">
                <!-- Header -->
                <div class="px-4 py-2.5 border-b border-gray-100 mb-1">
                    <p class="text-xs font-semibold text-gray-800 truncate">{{ user.name }}</p>
                    <p class="text-xs text-gray-400 truncate">{{ user.email }}</p>
                </div>

                <!-- Menu items — v-for reuse -->
                <button v-for="item in menuItems" :key="item.label" @click="handleAction(item)" :class="[
                    'w-full flex items-center gap-2.5 px-4 py-2 text-sm transition-colors duration-100 cursor-pointer',
                    item.danger ? 'text-red-500 hover:bg-red-50' : 'text-gray-700 hover:bg-gray-50',
                ]">
                    <svg class="w-4 h-4 opacity-60" fill="none" viewBox="0 0 24 24" stroke="currentColor"
                        stroke-width="2">
                        <path stroke-linecap="round" stroke-linejoin="round" :d="item.iconPath" />
                    </svg>
                    <span class="font-medium">{{ item.label }}</span>
                </button>
            </div>
        </Transition>
    </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

const props = defineProps({
    user: { type: Object, required: true },
})
const emit = defineEmits(['logout', 'profile'])

const open = ref(false)
const dropdownRef = ref(null)

const initials = computed(() =>
    props.user.name.split(' ').map(w => w[0]).join('').toUpperCase().slice(0, 2)
)


const menuItems = [
    {
        label: 'Profile',
        action: 'profile',
        iconPath: 'M15.75 6a3.75 3.75 0 11-7.5 0 3.75 3.75 0 017.5 0zM4.501 20.118a7.5 7.5 0 0114.998 0A17.933 17.933 0 0112 21.75c-2.676 0-5.216-.584-7.499-1.632z'
    },
    {
        label: 'Logout',
        action: 'logout',
        danger: true,
        iconPath: 'M15.75 9V5.25A2.25 2.25 0 0013.5 3h-6a2.25 2.25 0 00-2.25 2.25v13.5A2.25 2.25 0 007.5 21h6a2.25 2.25 0 002.25-2.25V15M12 9l-3 3m0 0l3 3m-3-3h12.75'
    },
]

function handleAction(item) {
    open.value = false
    if (item.action === 'logout') emit('logout')
    if (item.action === 'profile') emit('profile')
}

function onClickOutside(e) {
    if (dropdownRef.value && !dropdownRef.value.contains(e.target)) open.value = false
}
onMounted(() => document.addEventListener('mousedown', onClickOutside))
onUnmounted(() => document.removeEventListener('mousedown', onClickOutside))
</script>

<style scoped>
.dropdown-enter-active,
.dropdown-leave-active {
    transition: opacity 0.15s, transform 0.15s;
}

.dropdown-enter-from,
.dropdown-leave-to {
    opacity: 0;
    transform: translateY(-6px);
}
</style>