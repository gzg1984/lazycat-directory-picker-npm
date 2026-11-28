<template>
  <div class="lazycat-directory-picker">
    <div class="lazycat-directory-picker__source">
      <span class="lazycat-directory-picker__label">{{ labels.source }}</span>
      <label>
        <input v-model="isInternal" type="radio" :value="true" :disabled="disabled" />
        {{ labels.internal }}
      </label>
      <label>
        <input v-model="isInternal" type="radio" :value="false" :disabled="disabled" />
        {{ labels.external }}
      </label>
    </div>

    <div v-if="!isInternal" class="lazycat-directory-picker__devices">
      <span class="lazycat-directory-picker__label">{{ labels.storage }}</span>
      <div v-if="loadingDevices" class="lazycat-directory-picker__muted">{{ labels.loading }}</div>
      <div v-else-if="devices.length" class="lazycat-directory-picker__device-list">
        <label v-for="device in devices" :key="device.name">
          <input
            v-model="externalDeviceName"
            type="radio"
            :value="device.name"
            :disabled="disabled"
          />
          {{ device.name }}
        </label>
      </div>
      <div v-else class="lazycat-directory-picker__muted">{{ labels.noStorage }}</div>
    </div>

    <div class="lazycat-directory-picker__browser">
      <div class="lazycat-directory-picker__actions">
        <button type="button" :disabled="disabled || isLoading" @click="selectCurrent">
          {{ labels.selectCurrent }}
        </button>
        <button type="button" :disabled="disabled || isLoading || !browseDir" @click="goParent">
          {{ labels.parent }}
        </button>
        <code>{{ browseDir || '/' }}</code>
      </div>

      <div class="lazycat-directory-picker__folders">
        <div class="lazycat-directory-picker__folder-title">
          {{ mode === 'files' ? labels.availableFiles : labels.availableFolders }}
        </div>
        <button
          v-for="entry in folderList"
          :key="`${entry.isDir ? 'folder' : 'file'}:${entry.name}`"
          type="button"
          :class="[
            'lazycat-directory-picker__folder',
            { 'lazycat-directory-picker__file': !entry.isDir }
          ]"
          :disabled="disabled || isLoading"
          @click="entry.isDir ? openFolder(entry) : selectFile(entry)"
        >
          {{ entry.isDir ? '📁' : '📄' }} {{ entry.name }}
          <span v-if="!entry.isDir && entry.size != null" class="lazycat-directory-picker__file-size">
            {{ formatSize(entry.size) }}
          </span>
        </button>
        <div v-if="!folderList.length" class="lazycat-directory-picker__muted">
          {{ isLoading ? labels.loading : (mode === 'files' ? labels.noFiles : labels.noFolders) }}
        </div>
      </div>

      <div class="lazycat-directory-picker__path">
        <label>{{ labels.path }}</label>
        <input
          :value="modelValue"
          :disabled="disabled"
          :placeholder="labels.pathPlaceholder"
          @input="onPathInput"
        />
      </div>
    </div>

    <div v-if="error" class="lazycat-directory-picker__error">{{ error }}</div>
  </div>
</template>

<script setup>
import { computed, onMounted, ref, watch } from 'vue'

const props = defineProps({
  modelValue: {
    type: String,
    default: ''
  },
  selection: {
    type: Object,
    default: null
  },
  apiBase: {
    type: String,
    default: '/api/directory-picker'
  },
  disabled: {
    type: Boolean,
    default: false
  },
  mode: {
    type: String,
    default: 'directory',
    validator: (value) => ['directory', 'files'].includes(value)
  },
  fileExtensions: {
    type: Array,
    default: () => []
  },
  labels: {
    type: Object,
    default: () => ({
      source: 'Directory source',
      internal: 'Internal storage',
      external: 'External storage',
      storage: 'Storage device',
      loading: 'Loading...',
      noStorage: 'No external storage found',
      selectCurrent: 'Select current directory',
      parent: 'Parent directory',
      availableFolders: 'Available folders',
      noFolders: 'No available folders',
      availableFiles: 'Available files',
      noFiles: 'No available files',
      path: 'Relative path',
      pathPlaceholder: "Use '/' for storage root"
    })
  }
})

const emit = defineEmits(['update:modelValue', 'change', 'file-selected'])

const isInternal = ref(props.selection?.internal !== false)
const externalDeviceName = ref(props.selection?.externalDeviceName || '')
const browseDir = ref('')
const devices = ref([])
const folderList = ref([])
const loadingDevices = ref(false)
const loadingFolders = ref(false)
const error = ref('')

const isLoading = computed(() => loadingDevices.value || loadingFolders.value)

function devicesUrl() {
  const base = String(props.apiBase || '').replace(/\/+$/, '')
  return base.endsWith('/path')
    ? `${base}/external-devices`
    : `${base}/devices`
}

function optionsUrl(params) {
  const base = String(props.apiBase || '').replace(/\/+$/, '')
  const optionsBase = base.endsWith('/path')
    ? `${base}/options`
    : `${base}/options`
  return `${optionsBase}?${params}`
}

function formatSize(size) {
  const value = Number(size)
  if (!Number.isFinite(value) || value < 0) return ''
  if (value >= 1024 * 1024 * 1024) return `${(value / 1024 / 1024 / 1024).toFixed(2)} GiB`
  if (value >= 1024 * 1024) return `${(value / 1024 / 1024).toFixed(2)} MiB`
  if (value >= 1024) return `${(value / 1024).toFixed(2)} KiB`
  return `${value} B`
}

async function fetchDevices() {
  loadingDevices.value = true
  error.value = ''
  try {
    const response = await fetch(devicesUrl())
    if (!response.ok) throw new Error(await readError(response))
    const data = await response.json()
    devices.value = Array.isArray(data.devices) ? data.devices : []
  } catch (cause) {
    devices.value = []
    error.value = cause.message || 'Failed to load storage devices'
  } finally {
    loadingDevices.value = false
  }
}

async function fetchFolders(dir = '') {
  if (!isInternal.value && !externalDeviceName.value) {
    folderList.value = []
    browseDir.value = ''
    return
  }

  loadingFolders.value = true
  error.value = ''
  try {
    const params = new URLSearchParams({
      internal: String(isInternal.value),
      dir
    })
    if (!isInternal.value) {
      params.set('external_device_name', externalDeviceName.value)
    }
    if (props.mode === 'files') {
      params.set('include_files', 'true')
      if (props.fileExtensions.length) {
        params.set('extensions', props.fileExtensions
          .map((extension) => String(extension).replace(/^\./, ''))
          .join(','))
      }
    }
    const response = await fetch(optionsUrl(params))
    if (!response.ok) throw new Error(await readError(response))
    const data = await response.json()
    browseDir.value = data.dir || ''
    emitSelection(browseDir.value)
    folderList.value = Array.isArray(data.entries) ? data.entries : []
  } catch (cause) {
    folderList.value = []
    error.value = cause.message || 'Failed to load folders'
  } finally {
    loadingFolders.value = false
  }
}

function emitSelection(path) {
  const normalizedPath = String(path || '').trim()
  const selectedPath = normalizedPath === '' ? '/' : normalizedPath
  const selection = {
    path: selectedPath,
    internal: isInternal.value,
    externalDeviceName: isInternal.value ? '' : externalDeviceName.value
  }
  emit('update:modelValue', selectedPath)
  emit('change', selection)
}

function selectCurrent() {
  emitSelection(browseDir.value)
}

function goParent() {
  const parts = browseDir.value.split('/').filter(Boolean)
  parts.pop()
  fetchFolders(parts.join('/'))
}

function openFolder(entry) {
  const next = browseDir.value
    ? `${browseDir.value}/${entry.name}`
    : entry.name
  fetchFolders(next)
}

function selectFile(entry) {
  const relativePath = browseDir.value
    ? `${browseDir.value}/${entry.name}`
    : entry.name
  const file = {
    path: relativePath,
    name: entry.name,
    size: Number(entry.size || 0),
    internal: isInternal.value,
    externalDeviceName: isInternal.value ? '' : externalDeviceName.value
  }
  emit('update:modelValue', relativePath)
  emit('change', file)
  emit('file-selected', file)
}

function onPathInput(event) {
  emitSelection(event.target.value)
}

async function readError(response) {
  try {
    const data = await response.json()
    return data.error || `Request failed (${response.status})`
  } catch {
    return `Request failed (${response.status})`
  }
}

watch(isInternal, async (value) => {
  browseDir.value = ''
  folderList.value = []
  externalDeviceName.value = ''
  if (!value) {
    await fetchDevices()
  } else {
    await fetchFolders('')
  }
})

watch(externalDeviceName, async (value) => {
  if (!isInternal.value && value) {
    await fetchFolders('')
  }
})

watch(
  () => props.selection,
  (selection) => {
    if (!selection) return
    isInternal.value = selection.internal !== false
    externalDeviceName.value = selection.externalDeviceName || ''
  },
  { deep: true }
)

onMounted(async () => {
  if (isInternal.value) {
    await fetchFolders('')
  } else {
    await fetchDevices()
  }
})
</script>

<style scoped>
.lazycat-directory-picker {
  display: grid;
  gap: 12px;
  width: 100%;
}
.lazycat-directory-picker__source,
.lazycat-directory-picker__devices,
.lazycat-directory-picker__actions,
.lazycat-directory-picker__path {
  display: flex;
  align-items: center;
  gap: 12px;
  flex-wrap: wrap;
}
.lazycat-directory-picker__label,
.lazycat-directory-picker__path label {
  min-width: 110px;
  font-weight: 600;
}
.lazycat-directory-picker__device-list {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}
.lazycat-directory-picker__browser {
  display: grid;
  gap: 10px;
  padding: 12px;
  border: 1px solid #cbd5e1;
  border-radius: 10px;
  background: #fff;
}
.lazycat-directory-picker__actions button,
.lazycat-directory-picker__folder {
  border: 1px solid #94a3b8;
  border-radius: 6px;
  background: #fff;
  padding: 7px 10px;
  cursor: pointer;
}
.lazycat-directory-picker__actions button:disabled,
.lazycat-directory-picker__folder:disabled {
  cursor: not-allowed;
  opacity: 0.55;
}
.lazycat-directory-picker__actions code {
  color: #475569;
  overflow-wrap: anywhere;
}
.lazycat-directory-picker__folders {
  display: grid;
  gap: 6px;
  min-height: 80px;
  max-height: 220px;
  overflow: auto;
}
.lazycat-directory-picker__folder-title {
  font-weight: 600;
  color: #334155;
}
.lazycat-directory-picker__folder {
  text-align: left;
  border: 0;
  border-bottom: 1px solid #e2e8f0;
  border-radius: 0;
  padding: 8px 6px;
}
.lazycat-directory-picker__folder:hover {
  background: #eff6ff;
}
.lazycat-directory-picker__file {
  display: flex;
  justify-content: space-between;
  gap: 12px;
  color: #1e293b;
}
.lazycat-directory-picker__file-size {
  color: #64748b;
  white-space: nowrap;
}
.lazycat-directory-picker__muted {
  color: #64748b;
  font-size: 13px;
}
.lazycat-directory-picker__path input {
  flex: 1;
  min-width: 220px;
  border: 1px solid #cbd5e1;
  border-radius: 6px;
  padding: 8px 10px;
}
.lazycat-directory-picker__error {
  color: #b91c1c;
  font-size: 13px;
}
</style>
