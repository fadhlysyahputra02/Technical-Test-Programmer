<template>
  <div class="space-y-6">
    <!-- Header -->
    <div class="flex flex-col justify-between gap-4 sm:flex-row sm:items-center">
      <div>
        <h1 class="text-3xl font-extrabold tracking-tight text-slate-900">Daftar Proyek</h1>
        <p class="mt-1 text-sm text-slate-500">Kelola proyek pengajuan permohonan Anda</p>
      </div>
      <router-link
        to="/projects/create"
        class="inline-flex items-center justify-center gap-2 rounded-lg bg-gradient-to-r from-indigo-600 to-violet-600 px-5 py-2.5 text-sm font-semibold text-white shadow-md shadow-indigo-600/20 transition-all hover:from-indigo-500 hover:to-violet-500 active:scale-[0.98]"
      >
        <svg class="h-4 w-4" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4" />
        </svg>
        Buat Proyek Baru
      </router-link>
    </div>

    <!-- Filters Section -->
    <div class="grid grid-cols-1 gap-4 rounded-2xl border border-slate-200 bg-white p-5 shadow-sm sm:grid-cols-2 lg:grid-cols-3">
      <BaseInput
        label="Cari Nama Proyek"
        v-model="filters.search"
        placeholder="Cari berdasarkan nama..."
        @input="handleFilterChange"
      />

      <BaseSelect
        label="Status Proyek"
        v-model="filters.status"
        :options="statusOptions"
        placeholder="Semua Status"
        @update:modelValue="handleFilterChange"
      />
    </div>

    <!-- Data Table -->
    <DataTable
      :columns="columns"
      :rows="projects"
      :loading="loading"
      @sort="handleSort"
    >
      <template #name="{ row }">
        <span class="block font-semibold text-slate-900">{{ row.name }}</span>
        <span class="mt-0.5 line-clamp-1 text-xs text-slate-500">{{ row.description || 'Tanpa deskripsi.' }}</span>
      </template>
      <template #status="{ row }">
        <span
          :class="[
            'inline-flex items-center whitespace-nowrap rounded-full border px-2.5 py-1 text-xs font-semibold',
            row.status === 'active'
              ? 'border-emerald-200 bg-emerald-50 text-emerald-700'
              : 'border-slate-200 bg-slate-50 text-slate-600'
          ]"
        >
          {{ row.status === 'active' ? 'Aktif' : 'Non-Aktif' }}
        </span>
      </template>
      <template #applications_count="{ row }">
        <span class="font-mono text-sm">{{ row.applications_count }}</span>
      </template>
      <template #created_at="{ row }">
        {{ formatDate(row.created_at) }}
      </template>
      <template #action="{ row }">
        <div class="flex items-center gap-2">
          <router-link
            :to="`/projects/${row.id}/edit`"
            class="rounded-lg border border-slate-300 bg-white px-3 py-1.5 text-xs font-semibold text-slate-700 shadow-sm transition-colors hover:bg-slate-50 hover:text-slate-900"
          >
            Edit
          </router-link>
          <BaseButton
            v-if="row.applications_count === 0"
            variant="danger"
            size="sm"
            customClass="px-3 py-1.5"
            @click="confirmDelete(row)"
          >
            Hapus
          </BaseButton>
        </div>
      </template>
    </DataTable>

    <!-- Pagination -->
    <Pagination
      v-if="pagination.last_page > 1"
      :current-page="pagination.current_page"
      :last-page="pagination.last_page"
      :total="pagination.total"
      :per-page="pagination.per_page"
      @change="handlePageChange"
    />

    <!-- Confirm Delete Modal -->
    <ConfirmModal
      :show="showDeleteModal"
      title="Hapus Proyek"
      :message="`Apakah Anda yakin ingin menghapus proyek '${projectToDelete?.name}'? Tindakan ini tidak dapat dibatalkan.`"
      confirm-label="Hapus Proyek"
      variant="danger"
      @confirm="deleteProject"
      @cancel="showDeleteModal = false"
    />
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import api from '../../utils/api'
import { useToast } from '../../composables/useToast'
import BaseInput from '../../components/BaseInput.vue'
import BaseSelect from '../../components/BaseSelect.vue'
import DataTable from '../../components/DataTable.vue'
import Pagination from '../../components/Pagination.vue'
import BaseButton from '../../components/BaseButton.vue'
import ConfirmModal from '../../components/ConfirmModal.vue'

const { success, error: toastError } = useToast()

const loading = ref(true)
const projects = ref([])
const filters = ref({
  search: '',
  status: '',
  page: 1,
  sort_by: 'created_at',
  order: 'desc'
})

const pagination = ref({
  current_page: 1,
  last_page: 1,
  per_page: 20,
  total: 0
})

const columns = [
  { key: 'name', label: 'Nama Proyek', sortable: true },
  { key: 'status', label: 'Status' },
  { key: 'applications_count', label: 'Jumlah Permohonan' },
  { key: 'created_at', label: 'Tanggal Dibuat', sortable: true },
  { key: 'action', label: 'Aksi' }
]

const statusOptions = [
  { value: 'active', label: 'Aktif' },
  { value: 'inactive', label: 'Non-Aktif' }
]

const formatDate = (dateStr) => {
  if (!dateStr) return '–'
  return new Date(dateStr).toLocaleDateString('id-ID', {
    day: 'numeric',
    month: 'short',
    year: 'numeric'
  })
}

const fetchProjects = async () => {
  loading.value = true
  try {
    const response = await api.get('/api/projects', { params: filters.value })
    projects.value = response.data.data || []
    if (response.data.meta) {
      pagination.value = response.data.meta
    }
  } catch (err) {
    toastError('Gagal mengambil daftar proyek.')
  } finally {
    loading.value = false
  }
}

const handleFilterChange = () => {
  filters.value.page = 1
  fetchProjects()
}

const handlePageChange = (page) => {
  filters.value.page = page
  fetchProjects()
}

const handleSort = ({ key, direction }) => {
  filters.value.sort_by = key
  filters.value.order = direction
  fetchProjects()
}

// Delete Logic
const showDeleteModal = ref(false)
const projectToDelete = ref(null)

const confirmDelete = (project) => {
  projectToDelete.value = project
  showDeleteModal.value = true
}

const deleteProject = async () => {
  if (!projectToDelete.value) return
  try {
    await api.delete(`/api/projects/${projectToDelete.value.id}`)
    success('Proyek berhasil dihapus.')
    showDeleteModal.value = false
    fetchProjects()
  } catch (err) {
    toastError(err.response?.data?.message || 'Gagal menghapus proyek.')
  }
}

onMounted(() => {
  fetchProjects()
})
</script>
