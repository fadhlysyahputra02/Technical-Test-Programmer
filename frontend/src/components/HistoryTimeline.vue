<template>
  <div class="relative pl-6 border-l-2 border-slate-200 ml-3 space-y-6">
    <div
      v-for="(item, idx) in histories"
      :key="item.id || idx"
      class="relative"
    >
      <!-- Timeline Node Circle -->
      <span class="absolute -left-[31px] top-1 flex h-4 w-4 items-center justify-center rounded-full bg-white ring-2 ring-indigo-500">
        <span class="h-2 w-2 rounded-full bg-indigo-500"></span>
      </span>

      <!-- Card / Timeline Item -->
      <div class="bg-slate-50 border border-slate-200 rounded-xl p-5">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-3">
          <!-- Status Transition -->
          <div class="flex items-center gap-2">
            <span class="text-xs font-semibold px-2 py-0.5 rounded bg-white border border-slate-200 text-slate-500">
              {{ formatStatus(item.from_status) }}
            </span>
            <svg class="w-3.5 h-3.5 text-slate-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3" />
            </svg>
            <span :class="['text-xs font-semibold px-2 py-0.5 rounded border', getStatusClasses(item.to_status)]">
              {{ formatStatus(item.to_status) }}
            </span>
          </div>

          <!-- Timestamp -->
          <span class="text-xs text-slate-500">{{ formatDate(item.created_at) }}</span>
        </div>

        <!-- Notes -->
        <p v-if="item.notes" class="text-sm text-slate-600 italic mb-3">
          "{{ item.notes }}"
        </p>

        <!-- Actor info -->
        <div class="flex items-center gap-1.5 text-xs text-slate-500">
          <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z" />
          </svg>
          Oleh: <span class="font-semibold text-slate-800">{{ item.changed_by?.name || 'Sistem' }}</span>
        </div>
      </div>
    </div>

    <!-- Empty History State -->
    <div v-if="histories.length === 0" class="text-center py-6 text-slate-500 text-sm">
      Belum ada riwayat perubahan status.
    </div>
  </div>
</template>

<script setup>
defineProps({
  histories: {
    type: Array,
    required: true,
    default: () => []
  }
})

const formatStatus = (status) => {
  if (!status) return 'Mulai'
  const map = {
    draft: 'Draft',
    submitted: 'Diajukan',
    under_review: 'Sedang Ditinjau',
    revision_requested: 'Butuh Revisi',
    approved: 'Disetujui',
    rejected: 'Ditolak'
  }
  return map[status.toLowerCase()] || status
}

const getStatusClasses = (status) => {
  if (!status) return 'bg-slate-50 text-slate-600 border-slate-200'
  const map = {
    draft: 'bg-white text-slate-600 border-slate-200',
    submitted: 'bg-blue-50 text-blue-700 border-blue-200',
    under_review: 'bg-amber-50 text-amber-700 border-amber-200',
    revision_requested: 'bg-yellow-50 text-yellow-700 border-yellow-200',
    approved: 'bg-emerald-50 text-emerald-700 border-emerald-200',
    rejected: 'bg-rose-50 text-rose-700 border-rose-200'
  }
  return map[status.toLowerCase()] || 'bg-slate-50 text-slate-600 border-slate-200'
}

const formatDate = (dateStr) => {
  if (!dateStr) return '–'
  const date = new Date(dateStr)
  return date.toLocaleString('id-ID', {
    day: 'numeric',
    month: 'short',
    year: 'numeric',
    hour: '2-digit',
    minute: '2-digit'
  })
}
</script>
