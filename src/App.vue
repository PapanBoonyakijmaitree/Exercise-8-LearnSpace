<template>
  <div class="min-h-screen bg-gray-50 font-sans">
    <!-- Navbar -->
    <AppNavbar
      :user="user"
      :active-nav="activeNav"
      @nav-change="activeNav = $event"
      @logout="handleLogout"
      @profile="toast.add({ type: 'info', title: 'Profile', message: 'Profile page coming soon!' })"
    />

    <main class="max-w-7xl mx-auto px-6 py-10">

      <!-- ── DASHBOARD VIEW ── -->
      <template v-if="activeNav === 'Dashboard'">
        <!-- Hero Banner -->
        <section class="relative overflow-hidden rounded-3xl bg-gradient-to-br from-brand-600 via-brand-500 to-brand-400 text-white p-10 mb-8">
          <div class="pointer-events-none absolute -top-16 -right-16 w-64 h-64 rounded-full bg-white/10 blur-2xl" />
          <div class="pointer-events-none absolute -bottom-12 -left-8 w-48 h-48 rounded-full bg-white/10 blur-2xl" />
          <p class="text-sm font-medium opacity-80 mb-1">Welcome back, {{ user.name }}</p>
          <h1 class="text-3xl md:text-4xl font-bold leading-tight mb-3">
            Continue your learning<br class="hidden sm:block"> journey today.
          </h1>
          <p class="text-sm opacity-75 max-w-md mb-6">
            Track your courses, review assignments, and monitor your learning progress in one place.
          </p>
          <button
            class="bg-white text-brand-700 font-semibold px-6 py-3 rounded-2xl hover:bg-brand-50 active:scale-95 transition-all duration-150 text-sm shadow"
            @click="activeNav = 'Courses'"
          >
            View My Courses
          </button>
        </section>

        <!-- Stats row — StarCard reused x4 via v-for -->
        <section class="grid grid-cols-2 md:grid-cols-4 gap-4 mb-10">
          <StarCard
            v-for="stat in stats"
            :key="stat.label"
            :label="stat.label"
            :value="stat.value"
          />
        </section>

        <!-- Recent Courses -->
        <section>
          <div class="flex items-center justify-between mb-5">
            <div>
              <h2 class="text-xl font-bold text-gray-900">My Courses</h2>
              <p class="text-sm text-gray-500">Review your course progress and assignment status.</p>
            </div>
            <button class="btn-outline text-xs px-4 py-2" @click="activeNav = 'Courses'">View all</button>
          </div>
          <!-- CourseCard reused via v-for -->
          <div class="grid md:grid-cols-2 gap-5">
            <CourseCard
              v-for="course in courses.slice(0, 2)"
              :key="course.code"
              :course="course"
              @view="openModal"
              @submit="handleSubmit"
            />
          </div>
        </section>
      </template>

      <!-- ── COURSES VIEW ── -->
      <template v-else-if="activeNav === 'Courses'">
        <div class="mb-7">
          <h2 class="text-2xl font-bold text-gray-900">My Courses</h2>
          <p class="text-sm text-gray-500 mt-1">Review your course progress and assignment status.</p>
        </div>
        <div class="grid md:grid-cols-2 xl:grid-cols-3 gap-5">
          <CourseCard
            v-for="course in courses"
            :key="course.code"
            :course="course"
            @view="openModal"
            @submit="handleSubmit"
          />
        </div>
      </template>

      <!-- ── ASSIGNMENTS VIEW ── -->
      <template v-else-if="activeNav === 'Assignments'">
        <div class="mb-7">
          <h2 class="text-2xl font-bold text-gray-900">Assignments</h2>
          <p class="text-sm text-gray-500 mt-1">All pending and completed assignments.</p>
        </div>
        <div class="card divide-y divide-gray-50">
          <div
            v-for="a in assignments"
            :key="a.id"
            class="flex items-center justify-between px-6 py-4 hover:bg-gray-50 transition-colors"
          >
            <div>
              <p class="font-semibold text-gray-800 text-sm">{{ a.title }}</p>
              <p class="text-xs text-gray-400 mt-0.5">{{ a.course }} · Due {{ a.due }}</p>
            </div>
            <span :class="['px-3 py-1 text-[10px] font-bold rounded-full tracking-wider', a.done ? 'bg-green-100 text-green-700' : 'bg-amber-100 text-amber-700']">
              {{ a.done ? 'Submitted' : 'Pending' }}
            </span>
          </div>
        </div>
      </template>

      <!-- ── PROGRESS VIEW ── -->
      <template v-else-if="activeNav === 'Progress'">
        <div class="mb-7">
          <h2 class="text-2xl font-bold text-gray-900">Progress</h2>
          <p class="text-sm text-gray-500 mt-1">Your learning progress across all courses.</p>
        </div>
        <div class="card p-6 space-y-6">
          <div v-for="course in courses" :key="course.code">
            <div class="flex justify-between mb-2">
              <div>
                <span class="text-sm font-bold text-gray-800">{{ course.title }}</span>
                <span class="m-2 px-3 py-1 bg-brand-50 text-brand-700 text-xs font-bold rounded-full">{{ course.code }}</span>
              </div>
              <span class="text-sm font-bold text-brand-600">{{ course.progress }}%</span>
            </div>
            <div class="h-2.5 bg-gray-100 rounded-full overflow-hidden">
              <div
                class="h-full bg-gradient-to-r from-brand-600 to-brand-400 rounded-full transition-all duration-700"
                :style="{ width: course.progress + '%' }"
              />
            </div>
          </div>
        </div>
      </template>
    </main>

    <!-- Course Detail Modal -->
    <CourseModal
      v-model="showModal"
      :course="selectedCourse"
      @submit="handleSubmit"
    />

    <!-- Toast Notifications -->
    <ToastNotification ref="toast" />
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import AppNavbar         from './components/AppNavbar.vue'
import StarCard          from './components/StarCard.vue'
import CourseCard        from './components/CourseCard.vue'
import CourseModal       from './components/CourseModal.vue'
import ToastNotification from './components/ToastNotification.vue'

const activeNav      = ref('Dashboard')
const showModal      = ref(false)
const selectedCourse = ref(null)
const toast          = ref(null)

const user = ref({
  name:  'Student',
  email: 'student@learnspace.ac.th',
})

const courses = ref([
  {
    code:        'INT250',
    title:       'CSS Framework',
    description: 'Learn how to build responsive and interactive web applications using Vue.js and Tailwind CSS.',
    status:      'In Progress',
    progress:    72,
    instructor:  'T. Wongabut',
    credits:     3,
    semester:    '2/2025',
  },
  {
    code:        'INT161',
    title:       'Object-Oriented Programming',
    description: 'Practice Java programming, object-oriented design, and software development principles.',
    status:      'In Progress',
    progress:    58,
    instructor:  'A. Charoenwong',
    credits:     3,
    semester:    '2/2025',
  },
  {
    code:        'INT310',
    title:       'Database Systems',
    description: 'Design and implement relational databases with SQL, normalization, and query optimization.',
    status:      'Not Started',
    progress:    12,
    instructor:  'S. Thongchai',
    credits:     3,
    semester:    '2/2025',
  },
])

const assignments = ref([
  { id: 1, title: 'Vue Component Lab',        course: 'INT250', due: 'May 18, 2026', done: false },
  { id: 2, title: 'Tailwind Responsive Grid', course: 'INT250', due: 'May 25, 2026', done: false },
  { id: 3, title: 'Java Inheritance Exercise',course: 'INT161', due: 'May 15, 2026', done: true  },
  { id: 4, title: 'ER Diagram Task',          course: 'INT310', due: 'Jun 1, 2026',  done: true  },
])

const stats = computed(() => [
  { label: 'Active Courses',      value: courses.value.length },
  { label: 'Pending Assignments', value: assignments.value.filter(a => !a.done).length },
  { label: 'Completed Tasks',     value: assignments.value.filter(a => a.done).length + 6 },
  { label: 'Overall Progress',    value: Math.round(courses.value.reduce((s, c) => s + c.progress, 0) / courses.value.length) + '%' },
])

function openModal(course) {
  selectedCourse.value = course
  showModal.value = true
}

function handleSubmit(course) {
  toast.value?.add({
    type:    'success',
    title:   'Assignment Submitted!',
    message: `Your submission for ${course.title} has been received.`,
  })
}

function handleLogout() {
  toast.value?.add({
    type:    'info',
    title:   'Logged out',
    message: 'You have been logged out successfully.',
  })
}
</script>