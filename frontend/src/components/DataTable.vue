<template>
  <div class="w-full overflow-hidden rounded-2xl border border-slate-200 bg-white shadow-sm">
    <div class="w-full overflow-x-auto">
      <table class="w-full min-w-[720px] text-left border-collapse">
        <!-- Table Header -->
        <thead>
          <tr class="border-b border-slate-200 bg-slate-50">
            <th
              v-for="col in columns"
              :key="col.key"
              class="px-6 py-3.5 text-xs font-semibold uppercase tracking-wider text-slate-500 select-none"
              :class="[col.sortable ? 'cursor-pointer hover:text-indigo-700 transition-colors' : '']"
              @click="handleSort(col)"
            >
              <div class="flex items-center gap-1.5">
                {{ col.label }}
                <!-- Sort Icons -->
                <span v-if="col.sortable" class="text-slate-400">
                  <svg
                    v-if="sortKey !== col.key"
                    class="w-3.5 h-3.5"
                    fill="none"
                    stroke="currentColor"
                    viewBox="0 0 24 24"
                  >
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 9l4-4 4 4m0 6l-4 4-4-4" />
                  </svg>
                  <svg
                    v-else-if="sortDirection === 'asc'"
                    class="w-3.5 h-3.5 text-indigo-600"
                    fill="none"
                    stroke="currentColor"
                    viewBox="0 0 24 24"
                  >
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 15l7-7 7 7" />
                  </svg>
                  <svg
                    v-else
                    class="w-3.5 h-3.5 text-indigo-600"
                    fill="none"
                    stroke="currentColor"
                    viewBox="0 0 24 24"
                  >
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
                  </svg>
                </span>
              </div>
            </th>
          </tr>
        </thead>

        <!-- Table Body -->
        <tbody>
          <!-- Loading State Skeletons -->
          <template v-if="loading">
            <tr
              v-for="i in 5"
              :key="'skeleton-' + i"
              class="border-b border-slate-100 animate-pulse"
            >
              <td
                v-for="col in columns"
                :key="'skeleton-td-' + col.key"
                class="px-6 py-4"
              >
                <div class="h-4 bg-slate-200 rounded w-2/3"></div>
              </td>
            </tr>
          </template>

          <!-- Empty State -->
          <tr v-else-if="rows.length === 0">
            <td :colspan="columns.length" class="px-6 py-12 text-center text-slate-500 text-sm">
              <svg
                class="mx-auto h-12 w-12 text-slate-300 mb-3"
                fill="none"
                stroke="currentColor"
                viewBox="0 0 24 24"
              >
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M20 13V6a2 2 0 00-2-2H6a2 2 0 00-2 2v7m16 0a2 2 0 01-2 2H6a2 2 0 01-2-2m16 0V9a2 2 0 00-2-2H6a2 2 0 00-2 2v4" />
              </svg>
              Tidak ada data tersedia.
            </td>
          </tr>

          <!-- Rows list -->
          <tr
            v-else
            v-for="(row, idx) in rows"
            :key="row.id || idx"
            class="border-b border-slate-100 last:border-b-0 hover:bg-indigo-50/40 transition-colors"
          >
            <td
              v-for="col in columns"
              :key="col.key"
              class="px-6 py-4 text-sm text-slate-700"
            >
              <slot :name="col.key" :row="row" :value="row[col.key]">
                {{ row[col.key] ?? '–' }}
              </slot>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const props = defineProps({
  columns: {
    type: Array,
    required: true,
    default: () => []
  },
  rows: {
    type: Array,
    required: true,
    default: () => []
  },
  loading: {
    type: Boolean,
    default: false
  }
})

const emit = defineEmits(['sort'])

const sortKey = ref('')
const sortDirection = ref('asc') // 'asc' or 'desc'

const handleSort = (col) => {
  if (!col.sortable) return

  if (sortKey.value === col.key) {
    sortDirection.value = sortDirection.value === 'asc' ? 'desc' : 'asc'
  } else {
    sortKey.value = col.key
    sortDirection.value = 'asc'
  }

  emit('sort', {
    key: sortKey.value,
    direction: sortDirection.value
  })
}
</script>
