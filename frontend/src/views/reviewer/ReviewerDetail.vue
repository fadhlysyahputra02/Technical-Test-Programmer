<template>
  <div class="space-y-6">
    <!-- Header / Back Navigation -->
    <div class="flex items-center justify-between">
      <router-link to="/reviewer/applications" class="inline-flex items-center gap-2 text-sm font-medium text-slate-500 transition-colors hover:text-indigo-700">
        <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18" />
        </svg>
        Kembali ke Antrean Persetujuan
      </router-link>
    </div>

    <!-- Loading Details -->
    <div v-if="loading" class="flex items-center justify-center py-20">
      <svg class="h-10 w-10 animate-spin text-indigo-600" fill="none" viewBox="0 0 24 24">
        <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
        <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
      </svg>
    </div>

    <!-- Main Layout Grid -->
    <div v-else class="grid grid-cols-1 gap-6 lg:grid-cols-3">
      <!-- Details & Review form (Left columns) -->
      <div class="space-y-6 lg:col-span-2">
        <!-- Information Card -->
        <div class="space-y-6 rounded-3xl border border-slate-200 bg-white p-6 shadow-sm">
          <div class="flex items-start justify-between gap-4">
            <div>
              <h2 class="text-2xl font-bold text-slate-900">Detail Permohonan</h2>
              <p class="mt-1 font-mono text-xs text-slate-500">Nomor: {{ application.application_number }} (Versi {{ application.version }})</p>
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
              <span class="mb-1 block text-xs font-semibold uppercase tracking-wider text-slate-500">Tanggal Diajukan</span>
              <span class="text-sm text-slate-700">{{ formatDate(application.submitted_at) }}</span>
            </div>
            <div>
              <span class="mb-1 block text-xs font-semibold uppercase tracking-wider text-slate-500">Penilai Terakhir</span>
              <span class="text-sm text-slate-700">{{ application.latest_reviewer?.name || 'Belum Dinilai' }}</span>
            </div>
          </div>

          <!-- Notes Section -->
          <div v-if="application.notes" class="border-t border-slate-100 pt-5">
            <span class="mb-2 block text-xs font-semibold uppercase tracking-wider text-slate-500">Catatan Pemohon</span>
            <p class="rounded-xl border border-slate-200 bg-slate-50 p-4 text-sm italic text-slate-600">
              "{{ application.notes }}"
            </p>
          </div>
        </div>

        <!-- Documents Card -->
        <div class="space-y-4 rounded-3xl border border-slate-200 bg-white p-6 shadow-sm">
          <h3 class="text-lg font-bold text-slate-900">Dokumen Terlampir</h3>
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
              Tidak ada dokumen terlampir.
            </div>
          </div>
        </div>

        <!-- Evaluation Form (Only visible if submitted / under_review) -->
        <div
          v-if="canReview"
          class="space-y-6 rounded-3xl border border-indigo-100 bg-white p-6 shadow-sm"
        >
          <h3 class="text-lg font-bold text-slate-900">Form Penilaian Permohonan</h3>

          <form @submit.prevent="handleReviewSubmit" class="space-y-5">
            <BaseSelect
              label="Keputusan Penilaian"
              v-model="reviewForm.decision"
              :options="decisionOptions"
              placeholder="Pilih keputusan review"
              required
              :error="errors.decision?.[0] || clientErrors.decision"
            />

            <div class="flex flex-col">
              <label class="mb-1.5 block text-sm font-semibold text-slate-700">Catatan Evaluasi (Min 10 karakter)</label>
              <textarea
                v-model="reviewForm.notes"
                placeholder="Masukkan umpan balik penilaian rinci untuk pemohon..."
                rows="4"
                required
                class="w-full rounded-lg border border-slate-300 bg-white px-4 py-2.5 text-sm text-slate-900 shadow-sm placeholder:text-slate-400 transition focus:border-indigo-500 focus:outline-none focus:ring-4 focus:ring-indigo-500/10"
              ></textarea>
              <span v-if="clientErrors.notes" class="mt-1.5 ml-1 text-xs text-rose-600">
                {{ clientErrors.notes }}
              </span>
              <span v-if="errors.notes" class="mt-1.5 ml-1 text-xs text-rose-600">
                {{ errors.notes?.[0] }}
              </span>
            </div>

            <div v-if="generalError" class="rounded-lg border border-rose-200 bg-rose-50 p-3 text-xs text-rose-700">
              {{ generalError }}
            </div>

            <div class="flex justify-end pt-1">
              <BaseButton
                type="submit"
                variant="primary"
              >
                Kirim Keputusan Penilaian
              </BaseButton>
            </div>
          </form>
        </div>

        <!-- Previous Reviews Log -->
        <div v-if="application.reviews && application.reviews.length > 0" class="space-y-4 rounded-3xl border border-slate-200 bg-white p-6 shadow-sm">
          <h3 class="text-lg font-bold text-slate-900">Riwayat Penilaian Sebelumnya</h3>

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
          <h3 class="mb-6 text-lg font-bold text-slate-900">Linimasa Status</h3>
          <HistoryTimeline :histories="application.status_histories || []" />
        </div>
      </div>
    </div>

    <!-- Confirm Decision Modal -->
    <ConfirmModal
      :show="showConfirmModal"
      title="Kirim Keputusan Penilaian"
      message="Apakah Anda yakin ingin mengirim keputusan penilaian ini kepada pemohon?"
      confirm-label="Kirim Keputusan"
      variant="primary"
      @confirm="submitDecision"
      @cancel="showConfirmModal = false"
    />
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { useReviewStore } from '../../stores/review'
import api from '../../utils/api'
import { useToast } from '../../composables/useToast'
import StatusBadge from '../../components/StatusBadge.vue'
import BaseButton from '../../components/BaseButton.vue'
import BaseSelect from '../../components/BaseSelect.vue'
import ConfirmModal from '../../components/ConfirmModal.vue'
import HistoryTimeline from '../../components/HistoryTimeline.vue'

const route = useRoute()
const router = useRouter()
const reviewStore = useReviewStore()
const { success, error: toastError } = useToast()

const loading = ref(true)
const application = ref({})
const applicationId = route.params.id

const reviewForm = ref({
  decision: '',
  notes: ''
})

const errors = ref({})
const clientErrors = ref({})
const generalError = ref(null)
const showConfirmModal = ref(false)

const canReview = computed(() => {
  const status = application.value.status
  return status === 'submitted' || status === 'under_review'
})

const decisionOptions = [
  { value: 'approved', label: 'Setujui Permohonan' },
  { value: 'revision_requested', label: 'Minta Revisi' },
  { value: 'rejected', label: 'Tolak Permohonan' }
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
    toastError('Gagal memuat detail permohonan.')
    router.push('/reviewer/applications')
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

const handleReviewSubmit = () => {
  clientErrors.value = {}
  let isValid = true

  if (!reviewForm.value.decision) {
    clientErrors.value.decision = 'Keputusan review wajib dipilih.'
    isValid = false
  }

  if (reviewForm.value.notes.length < 10) {
    clientErrors.value.notes = 'Catatan evaluasi minimal 10 karakter.'
    isValid = false
  }

  if (isValid) {
    showConfirmModal.value = true
  }
}

const submitDecision = async () => {
  showConfirmModal.value = false
  errors.value = {}
  generalError.value = null

  try {
    await reviewStore.submitReview(applicationId, reviewForm.value)
    success('Penilaian permohonan berhasil dikirim!')

    // Reset review form fields
    reviewForm.value = {
      decision: '',
      notes: ''
    }

    // Refresh detail screen
    fetchApplicationDetails()
  } catch (err) {
    if (err.response?.status === 422) {
      errors.value = err.response.data.errors || {}
    } else {
      generalError.value = err.response?.data?.message || 'Gagal memproses penilaian.'
    }
  }
}

onMounted(() => {
  fetchApplicationDetails()
})
</script>
