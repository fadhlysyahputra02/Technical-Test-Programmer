<template>
  <div class="space-y-6">
    <!-- Profile Card -->
    <div class="relative overflow-hidden rounded-3xl border border-slate-200 bg-gradient-to-r from-white to-indigo-50 p-6 shadow-sm sm:p-8">
      <div class="pointer-events-none absolute -right-16 -top-16 h-48 w-48 rounded-full bg-indigo-200/40 blur-3xl"></div>

      <div class="relative flex flex-col items-center justify-between gap-6 sm:flex-row">
        <div class="flex flex-col items-center gap-5 sm:flex-row">
          <div class="flex h-16 w-16 items-center justify-center rounded-2xl bg-gradient-to-br from-indigo-600 to-violet-600 text-2xl font-bold text-white shadow-lg shadow-indigo-600/25">
            {{ user?.name ? user.name.charAt(0).toUpperCase() : 'U' }}
          </div>
          <div class="text-center sm:text-left">
            <p class="text-sm font-medium text-slate-500">Selamat datang,</p>
            <h2 class="text-2xl font-extrabold tracking-tight text-slate-900">{{ user?.name }}</h2>
            <p class="mt-1 text-sm text-slate-500">{{ user?.email }}</p>
            <div class="mt-3">
              <span class="rounded-full border border-indigo-200 bg-indigo-50 px-2.5 py-1 text-xs font-semibold uppercase tracking-wider text-indigo-700">
                Pemohon (Applicant)
              </span>
            </div>
          </div>
        </div>

        <div class="flex flex-wrap justify-center gap-3">
          <router-link
            to="/projects"
            class="rounded-lg border border-slate-300 bg-white px-4 py-2.5 text-sm font-semibold text-slate-700 shadow-sm transition-colors hover:bg-slate-50 hover:text-slate-900"
          >
            Lihat Proyek
          </router-link>
          <router-link
            to="/applications/create"
            class="rounded-lg bg-gradient-to-r from-indigo-600 to-violet-600 px-4 py-2.5 text-sm font-semibold text-white shadow-md shadow-indigo-600/20 transition-all hover:from-indigo-500 hover:to-violet-500"
          >
            Buat Permohonan
          </router-link>
        </div>
      </div>
    </div>

    <!-- Stats Grid -->
    <div class="grid grid-cols-2 gap-4 lg:grid-cols-4">
      <DashboardStatCard
        label="Total Pengajuan"
        :value="summary.total || 0"
        color="purple"
        icon='<svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"/></svg>'
      />
      <DashboardStatCard
        label="Draft"
        :value="summary.draft || 0"
        color="gray"
        icon='<svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z"/></svg>'
      />
      <DashboardStatCard
        label="Diajukan"
        :value="summary.submitted || 0"
        color="blue"
        icon='<svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2"/></svg>'
      />
      <DashboardStatCard
        label="Sedang Ditinjau"
        :value="summary.under_review || 0"
        color="amber"
        icon='<svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"/></svg>'
      />
      <DashboardStatCard
        label="Butuh Revisi"
        :value="summary.revision_requested || 0"
        color="rose"
        icon='<svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 1121.21 8H17"/></svg>'
      />
      <DashboardStatCard
        label="Disetujui"
        :value="summary.approved || 0"
        color="emerald"
        icon='<svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>'
      />
      <DashboardStatCard
        label="Ditolak"
        :value="summary.rejected || 0"
        color="rose"
        icon='<svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 14l2-2m0 0l2-2m-2 2l-2-2m2 2l2 2m7-2a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>'
      />
    </div>

    <!-- Analytics & Chart Section -->
    <div class="rounded-3xl border border-slate-200 bg-white p-6 shadow-sm">
      <h3 class="mb-6 text-lg font-bold text-slate-900">Tren Pengajuan Bulanan (12 Bulan Terakhir)</h3>
      <div class="relative h-[300px] w-full">
        <canvas ref="chartCanvas"></canvas>
      </div>
    </div>

    <!-- Recent Applications Table -->
    <div class="space-y-4">
      <div class="flex items-center justify-between">
        <h3 class="text-lg font-bold text-slate-900">5 Permohonan Terbaru</h3>
        <router-link to="/applications" class="text-sm font-semibold text-indigo-600 hover:text-indigo-700 hover:underline">Lihat Semua</router-link>
      </div>
      <DataTable :columns="tableColumns" :rows="recentApplications" :loading="loading">
        <template #application_number="{ row }">
          <router-link :to="`/applications/${row.id}`" class="font-mono font-semibold text-indigo-600 hover:text-indigo-700 hover:underline">
            {{ row.application_number }}
          </router-link>
        </template>
        <template #project="{ row }">
          {{ row.project?.name || '–' }}
        </template>
        <template #status="{ row }">
          <StatusBadge :status="row.status" />
        </template>
        <template #created_at="{ row }">
          {{ formatDate(row.created_at) }}
        </template>
        <template #action="{ row }">
          <router-link
            :to="`/applications/${row.id}`"
            class="rounded-lg border border-slate-300 bg-white px-3 py-1.5 text-xs font-semibold text-slate-700 shadow-sm transition-colors hover:bg-slate-50 hover:text-slate-900"
          >
            Detail
          </router-link>
        </template>
      </DataTable>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'
import Chart from 'chart.js/auto'
import api from '../utils/api'
import DashboardStatCard from '../components/DashboardStatCard.vue'
import DataTable from '../components/DataTable.vue'
import StatusBadge from '../components/StatusBadge.vue'

defineProps({
  user: {
    type: Object,
    required: true
  }
})

const loading = ref(true)
const summary = ref({})
const recentApplications = ref([])
const chartCanvas = ref(null)
let chartInstance = null

const tableColumns = [
  { key: 'application_number', label: 'Nomor Permohonan' },
  { key: 'project', label: 'Proyek' },
  { key: 'status', label: 'Status' },
  { key: 'created_at', label: 'Tanggal Dibuat' },
  { key: 'action', label: 'Aksi' }
]

const formatDate = (dateStr) => {
  if (!dateStr) return '–'
  return new Date(dateStr).toLocaleDateString('id-ID', {
    day: 'numeric',
    month: 'short',
    year: 'numeric'
  })
}

const fetchDashboardData = async () => {
  try {
    const response = await api.get('/api/dashboard')
    const { summary: sum, chart_monthly: chartData, recent_applications: recent } = response.data
    summary.value = sum || {}
    recentApplications.value = recent || []

    renderChart(chartData || [])
  } catch (err) {
    console.error('Gagal mengambil data dashboard applicant:', err)
  } finally {
    loading.value = false
  }
}

const renderChart = (chartData) => {
  if (!chartCanvas.value) return

  // Destroy previous instance if any
  if (chartInstance) {
    chartInstance.destroy()
  }

  const labels = chartData.map((d) => d.month)
  const totals = chartData.map((d) => d.total)
  const approved = chartData.map((d) => d.approved)
  const rejected = chartData.map((d) => d.rejected)

  chartInstance = new Chart(chartCanvas.value, {
    type: 'bar',
    data: {
      labels,
      datasets: [
        {
          label: 'Total Pengajuan',
          data: totals,
          backgroundColor: 'rgba(99, 102, 241, 0.75)',
          borderColor: 'rgb(79, 70, 229)',
          borderWidth: 1.5,
          borderRadius: 6
        },
        {
          label: 'Disetujui',
          data: approved,
          backgroundColor: 'rgba(16, 185, 129, 0.75)',
          borderColor: 'rgb(5, 150, 105)',
          borderWidth: 1.5,
          borderRadius: 6
        },
        {
          label: 'Ditolak',
          data: rejected,
          backgroundColor: 'rgba(244, 63, 94, 0.75)',
          borderColor: 'rgb(225, 29, 72)',
          borderWidth: 1.5,
          borderRadius: 6
        }
      ]
    },
    options: {
      responsive: true,
      maintainAspectRatio: false,
      plugins: {
        legend: {
          labels: {
            color: '#475569',
            font: { family: 'Inter, system-ui' }
          }
        }
      },
      scales: {
        x: {
          grid: { color: 'rgba(148, 163, 184, 0.15)' },
          ticks: { color: '#64748b' }
        },
        y: {
          grid: { color: 'rgba(148, 163, 184, 0.15)' },
          ticks: { color: '#64748b', stepSize: 1 }
        }
      }
    }
  })
}

onMounted(() => {
  fetchDashboardData()
})

onBeforeUnmount(() => {
  if (chartInstance) {
    chartInstance.destroy()
  }
})
</script>
