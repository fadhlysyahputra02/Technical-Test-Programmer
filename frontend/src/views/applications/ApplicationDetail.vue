<template>
  <div class="space-y-6">
    <!-- Header / Nav -->
    <div class="flex items-center justify-between gap-4">
      <router-link to="/applications" class="inline-flex items-center gap-2 text-sm font-medium text-slate-500 transition-colors hover:text-indigo-700">
        <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18" />
        </svg>
        Kembali ke Daftar Permohonan
      </router-link>

      <router-link
        v-if="isEditable"
        :to="`/applications/${application.id}/edit`"
        class="rounded-lg bg-indigo-600 px-4 py-2 text-sm font-semibold text-white shadow-sm transition-colors hover:bg-indigo-500"
      >
        Edit Permohonan
      </router-link>
    </div>

    <!-- Loading State -->
    <div v-if="loading" class="flex items-center justify-center py-20">
      <svg class="h-10 w-10 animate-spin text-indigo-600" fill="none" viewBox="0 0 24 24">
        <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
        <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
      </svg>
    </div>

    <!-- Main Content Grid -->
    <div v-else class="grid grid-cols-1 gap-6 lg:grid-cols-3">
      <!-- Details & Documents (Left Columns) -->
      <div class="space-y-6 lg:col-span-2">
        <!-- Information Card -->
        <div class="space-y-6 rounded-3xl border border-slate-200 bg-white p-6 shadow-sm">
          <div class="flex items-start justify-between gap-4">
            <div>
              <h2 class="text-2xl font-bold text-slate-900">Detail Permohonan</h2>
              <p class="mt-1 font-mono text-xs text-slate-500">{{ application.application_number }} (Versi {{ application.version }})</p>
            </div>
            <StatusBadge :status="application.status" />
          </div>

          <div class="grid grid-cols-1 gap-6 border-t border-slate-100 pt-5 sm:grid-cols-2">
            <div>
              <span class="mb-1 block text-xs font-semibold uppercase tracking-wider text-slate-500">Nama Proyek</span>
              <span class="text-sm font-semibold text-slate-900">{{ application.project?.name }}</span>
            </div>
            <div>
              <span class="mb-1 block text-xs font-semibold uppercase tracking-wider text-slate-500">Pemohon</span>
              <span class="text-sm font-semibold text-slate-900">{{ application.applicant?.name }}</span>
            </div>
            <div>
              <span class="mb-1 block text-xs font-semibold uppercase tracking-wider text-slate-500">Tanggal Dibuat</span>
              <span class="text-sm text-slate-700">{{ formatDate(application.created_at) }}</span>
            </div>
            <div>
              <span class="mb-1 block text-xs font-semibold uppercase tracking-wider text-slate-500">Tanggal Pengajuan</span>
              <span class="text-sm text-slate-700">{{ formatDate(application.submitted_at) }}</span>
            </div>
          </div>

          <!-- Notes Section -->
          <div v-if="application.notes" class="border-t border-slate-100 pt-5">
            <span class="mb-2 block text-xs font-semibold uppercase tracking-wider text-slate-500">Catatan Pemohon</span>
            <p class="rounded-xl border border-slate-200 bg-slate-50 p-4 text-sm italic leading-relaxed text-slate-600">
              "{{ application.notes }}"
            </p>
          </div>
        </div>

        <!-- Documents Card -->
        <div class="space-y-4 rounded-3xl border border-slate-200 bg-white p-6 shadow-sm">
          <h3 class="text-lg font-bold text-slate-900">Dokumen Pendukung</h3>

          <div class="grid grid-cols-1 gap-4 sm:grid-cols-2">
            <div
              v-for="doc in application.documents"
              :key="doc.id"
              class="flex items-center justify-between gap-4 rounded-xl border border-slate-200 bg-slate-50 p-4"
            >
              <div class="overflow-hidden">
                <p class="truncate text-xs font-semibold text-slate-800">{{ doc.file_name }}</p>
                <p class="text-[11px] text-slate-500">{{ formatSize(doc.file_size) }}</p>
              </div>

              <BaseButton
                variant="secondary"
                size="sm"
                customClass="px-3 py-1.5 shrink-0"
                @click="downloadFile(doc)"
              >
                Unduh
              </BaseButton>
            </div>

            <div v-if="!application.documents || application.documents.length === 0" class="py-10 text-center text-sm italic text-slate-500 sm:col-span-2">
              Tidak ada dokumen pendukung terlampir.
            </div>
          </div>
        </div>

        <!-- Reviewer Decisions Outcomes -->
        <div v-if="application.reviews && application.reviews.length > 0" class="space-y-4 rounded-3xl border border-slate-200 bg-white p-6 shadow-sm">
          <h3 class="text-lg font-bold text-slate-900">Keputusan Penilaian</h3>

          <div class="space-y-4">
            <div
              v-for="review in application.reviews"
              :key="review.id"
              class="rounded-xl border border-slate-200 bg-slate-50 p-5"
            >
              <div class="mb-3 flex flex-col justify-between gap-2 sm:flex-row sm:items-center">
                <div class="flex items-center gap-2">
                  <span :class="['rounded-full border px-2.5 py-1 text-xs font-semibold', getDecisionClasses(review.decision)]">
                    {{ formatDecision(review.decision) }}
                  </span>
                </div>
                <span class="text-xs text-slate-500">{{ formatDate(review.created_at) }}</span>
              </div>
              <p class="mb-4 text-sm italic leading-relaxed text-slate-600">"{{ review.notes }}"</p>
              <div class="flex items-center gap-1 text-xs text-slate-500">
                <span>Penilai:</span>
                <span class="font-semibold text-slate-800">{{ review.reviewer?.name || 'Sistem' }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- History Timeline (Right Column) -->
      <div class="space-y-6">
        <div class="rounded-3xl border border-slate-200 bg-white p-6 shadow-sm">
          <h3 class="mb-6 text-lg font-bold text-slate-900">Linimasa Perubahan Status</h3>
          <HistoryTimeline :histories="application.status_histories || []" />
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import api from '../../utils/api'
import { useToast } from '../../composables/useToast'
import StatusBadge from '../../components/StatusBadge.vue'
import BaseButton from '../../components/BaseButton.vue'
import HistoryTimeline from '../../components/HistoryTimeline.vue'

const route = useRoute()
const router = useRouter()
const { error: toastError } = useToast()

const loading = ref(true)
const application = ref({})
const applicationId = route.params.id

const isEditable = computed(() => {
  const status = application.value.status
  return status === 'draft' || status === 'revision_requested'
})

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

const formatSize = (bytes) => {
  if (!bytes) return '–'
  if (bytes < 1024) return bytes + ' B'
  if (bytes < 1048576) return (bytes / 1024).toFixed(1) + ' KB'
  return (bytes / 1048576).toFixed(2) + ' MB'
}

const formatDecision = (decision) => {
  const map = {
    approved: 'Disetujui',
    rejected: 'Ditolak',
    revision_requested: 'Butuh Revisi'
  }
  return map[decision] || decision
}

const getDecisionClasses = (decision) => {
  const map = {
    approved: 'bg-emerald-50 text-emerald-700 border-emerald-200',
    rejected: 'bg-rose-50 text-rose-700 border-rose-200',
    revision_requested: 'bg-yellow-50 text-yellow-700 border-yellow-200'
  }
  return map[decision] || 'bg-slate-50 text-slate-600 border-slate-200'
}

const fetchApplicationDetails = async () => {
  try {
    const response = await api.get(`/api/applications/${applicationId}`)
    application.value = response.data.data
  } catch (err) {
    toastError('Gagal memuat rincian permohonan.')
    router.push('/applications')
  } finally {
    loading.value = false
  }
}

const downloadFile = async (doc) => {
  try {
    const response = await api.get(`/api/documents/${doc.id}/download`, {
      responseType: 'blob'
    })

    const blob = new Blob([response.data], { type: doc.file_type })
    const link = document.createElement('a')
    link.href = window.URL.createObjectURL(blob)
    link.download = doc.file_name
    link.click()
    window.URL.revokeObjectURL(link.href)
  } catch (err) {
    toastError('Gagal mengunduh file.')
  }
}

onMounted(() => {
  fetchApplicationDetails()
})
</script>
