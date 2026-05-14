<template>
  <nav class="w-full bg-white border-b border-gray-100 sticky top-0 z-40 shadow-sm">
    <div class="w-full px-6 flex items-center h-16 gap-6">

      <!-- Logo -->
      <div class="flex items-center gap-3 shrink-0">
        <div class="w-9 h-9 rounded-xl bg-brand-600 flex items-center justify-center">
          <span class="text-white font-bold text-sm">LS</span>
        </div>
        <div class="leading-tight">
          <p class="font-bold text-gray-900 text-sm leading-none">LearnSpace</p>
          <p class="text-xs text-gray-400">Student Dashboard</p>
        </div>
      </div>

      <!-- Nav links — v-for reuse -->
      <div class="hidden md:flex items-center gap-1 flex-1 justify-center">
        <button
          v-for="link in navLinks"
          :key="link"
          @click="$emit('nav-change', link)"
          :class="[
            'px-4 py-2 rounded-xl text-sm font-medium transition-all duration-150 cursor-pointer',
            activeNav === link
              ? 'text-brand-600 bg-brand-50 font-semibold'
              : 'text-gray-500 hover:text-gray-800 hover:bg-gray-50',
          ]"
        >
          {{ link }}
        </button>
      </div>

      <!-- User Dropdown -->
      <div class="ml-auto shrink-0">
        <UserDropdown
          :user="user"
          @logout="$emit('logout')"
          @profile="$emit('profile')"
        />
      </div>
    </div>
  </nav>
</template>

<script setup>
import UserDropdown from './UserDropdown.vue'

defineProps({
  user:      { type: Object, required: true },
  activeNav: { type: String, default: 'Dashboard' },
})
defineEmits(['nav-change', 'logout', 'profile'])

const navLinks = ['Dashboard', 'Courses', 'Assignments', 'Progress']
</script>