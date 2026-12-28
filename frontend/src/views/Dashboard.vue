<template>
  <!-- Navbar dan footer ditangani App.vue, halaman ini hanya isi dashboard per role -->
  <DashboardApplicant v-if="authStore.role === 'applicant'" :user="authStore.user" />
  <DashboardReviewer v-else-if="authStore.role === 'reviewer'" :user="authStore.user" />
  <div v-else class="rounded-2xl border border-slate-200 bg-white px-6 py-20 text-center text-slate-500 shadow-sm">
    Role Anda tidak terdefinisi. Silakan hubungi admin.
  </div>
</template>

<script setup>
import { useAuthStore } from '../stores/auth'
import DashboardApplicant from './DashboardApplicant.vue'
import DashboardReviewer from './DashboardReviewer.vue'

const authStore = useAuthStore()
</script>
