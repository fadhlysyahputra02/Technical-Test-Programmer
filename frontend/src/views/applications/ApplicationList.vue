<template>
  <div class="space-y-6">
    <!-- Header -->
    <div class="flex flex-col justify-between gap-4 sm:flex-row sm:items-center">
      <div>
        <h1 class="text-3xl font-extrabold tracking-tight text-slate-900">Daftar Permohonan</h1>
        <p class="mt-1 text-sm text-slate-500">Lacak dan kelola status permohonan Anda</p>
      </div>
      <router-link
        to="/applications/create"
        class="inline-flex items-center justify-center gap-2 rounded-lg bg-gradient-to-r from-indigo-600 to-violet-600 px-5 py-2.5 text-sm font-semibold text-white shadow-md shadow-indigo-600/20 transition-all hover:from-indigo-500 hover:to-violet-500 active:scale-[0.98]"
      >
        <svg class="h-4 w-4" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4" />
        </svg>
        Buat Permohonan Baru
      </router-link>
    </div>

    <!-- Filters Section -->
    <div class="grid grid-cols-1 gap-4 rounded-2xl border border-slate-200 bg-white p-5 shadow-sm sm:grid-cols-2 lg:grid-cols-4">
      <BaseSelect
        label="Pilih Proyek"
        v-model="filters.project_id"
        :options="projectOptions"
        placeholder="Semua Proyek"
        @update:modelValue="handleFilterChange"
      />

      <BaseSelect
        label="Pilih Status"
        v-model="filters.status"
        :options="statusOptions"
        placeholder="Semua Status"
        @update:modelValue="handleFilterChange"
      />

      <BaseInput
        label="Tanggal Mulai"
        v-model="filters.date_from"
        type="date"
        @input="handleFilterChange"
      />

      <BaseInput
        label="Tanggal Selesai"
        v-model="filters.date_to"
        type="date"
        @input="handleFilterChange"
      />
    </div>

    <!-- Data Table -->
    <DataTable
      :columns="columns"
      :rows="applicationStore.list"
      :loading="applicationStore.loading"
    >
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
      <template #submitted_at="{ row }">
        {{ formatDate(row.submitted_at) }}
      </template>
      <template #action="{ row }">
        <div class="flex items-center gap-2">
          <router-link
            :to="`/applications/${row.id}`"
            class="rounded-lg border border-slate-300 bg-white px-3 py-1.5 text-xs font-semibold text-slate-700 shadow-sm transition-colors hover:bg-slate-50 hover:text-slate-900"
          >
            Detail
          </router-link>
          <router-link
            v-if="row.status === 'draft' || row.status === 'revision_requested'"
            :to="`/applications/${row.id}/edit`"
            class="rounded-lg border border-indigo-200 bg-indigo-50 px-3 py-1.5 text-xs font-semibold text-indigo-700 transition-colors hover:bg-indigo-100"
          >
            Edit
          </router-link>
        </div>
      </template>
    </DataTable>

    <!-- Pagination -->
    <Pagination
      v-if="applicationStore.pagination.last_page > 1"
      :current-page="applicationStore.pagination.current_page"
      :last-page="applicationStore.pagination.last_page"
      :total="applicationStore.pagination.total"
      :per-page="applicationStore.pagination.per_page"
      @change="handlePageChange"
    />
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useApplicationStore } from '../../stores/application'
import api from '../../utils/api'
import { useToast } from '../../composables/useToast'
import BaseInput from '../../components/BaseInput.vue'
import BaseSelect from '../../components/BaseSelect.vue'
import DataTable from '../../components/DataTable.vue'
import Pagination from '../../components/Pagination.vue'
import StatusBadge from '../../components/StatusBadge.vue'

const applicationStore = useApplicationStore()
const { error: toastError } = useToast()

const projectOptions = ref([])

const filters = ref({
  project_id: '',
  status: '',
  date_from: '',
  date_to: '',
  page: 1
})

const columns = [
  { key: 'application_number', label: 'Nomor Permohonan' },
  { key: 'project', label: 'Proyek' },
  { key: 'status', label: 'Status' },
  { key: 'submitted_at', label: 'Tanggal Diajukan' },
  { key: 'action', label: 'Aksi' }
]

const statusOptions = [
  { value: 'draft', label: 'Draft' },
  { value: 'submitted', label: 'Diajukan' },
  { value: 'under_review', label: 'Sedang Ditinjau' },
  { value: 'revision_requested', label: 'Butuh Revisi' },
  { value: 'approved', label: 'Disetujui' },
  { value: 'rejected', label: 'Ditolak' }
]

const formatDate = (dateStr) => {
  if (!dateStr) return '–'
  return new Date(dateStr).toLocaleDateString('id-ID', {
    day: 'numeric',
    month: 'short',
    year: 'numeric',
    hour: '2-digit',
    minute: '2-digit'
  })
}

const fetchProjects = async () => {
  try {
    const response = await api.get('/api/projects', { params: { limit: 100 } })
    projectOptions.value = (response.data.data || []).map((p) => ({
      value: p.id,
      label: p.name
    }))
  } catch (err) {
    console.error('Gagal mengambil daftar proyek filter:', err)
  }
}

const fetchApplications = () => {
  applicationStore.fetchApplications(filters.value).catch(() => {
    toastError('Gagal mengambil daftar permohonan.')
  })
}

const handleFilterChange = () => {
  filters.value.page = 1
  fetchApplications()
}

const handlePageChange = (page) => {
  filters.value.page = page
  fetchApplications()
}

onMounted(() => {
  fetchProjects()
  fetchApplications()
})
</script>
