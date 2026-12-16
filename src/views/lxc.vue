<template>
  <v-container fluid class="d-flex justify-center">
    <pull-to-refresh :on-refresh="getLXCs" class="w-100">
      <v-container style="width: 100%; max-width: 1920px" class="pa-0">
        <v-container fluid class="pt-2 pr-0 pl-0 pb-2">
          <div class="d-flex align-center flex-wrap ga-3 mb-4">
            <div style="width: 4px; height: 32px; border-radius: 2px; background: rgb(var(--v-theme-primary))"></div>
            <h2 class="font-weight-medium ma-0" style="font-weight: 600; line-height: 1.1">{{ t('lxc containers') }}</h2>
            <v-spacer />
            <v-text-field v-model="searchTerm" :placeholder="t('search')" density="compact" hide-details clearable class="search-field" prepend-inner-icon="mdi-magnify" />
          </div>
        </v-container>
        <v-container fluid class="pa-0">
          <v-skeleton-loader v-if="lxcsLoading" type="card" :width="'100%'" :height="'60px'" class="mb-2" />
          <v-card v-else fluid class="pa-0" :style="mdAndDown ? outerCardMobileStyle : { marginBottom: '80px' }">
            <v-card-text class="pa-0">
              <div v-if="!filteredLxcs.length" class="d-flex flex-column align-center justify-center text-medium-emphasis pa-10">
                <v-icon size="48" class="mb-2">mdi-package-variant-closed</v-icon>
                <span>{{ t('no containers found') }}</span>
              </div>

              <draggable v-if="mdAndDown" v-model="lxcs" tag="div" item-key="Id" handle=".drag-handle" class="d-flex flex-column ga-2" @end="onDragEnd">
                <template #item="{ element: lxc }">
                  <v-card v-if="filteredLxcs.includes(lxc)" :id="lxc.Id" class="lxc-card pa-3">
                    <div class="d-flex align-center ga-3">
                      <lxc-actions :lxc="lxc" v-on="actionHandlers">
                        <template #activator="{ props }">
                          <v-icon v-if="lxc.invalid_config" v-bind="props" color="error" class="drag-handle" style="cursor: pointer">mdi-file-alert</v-icon>
                          <v-img v-else v-bind="props" class="drag-handle flex-grow-0" :src="getLxcIconSrc(lxc)" alt="lxc image" width="28" height="28" style="cursor: pointer">
                            <template #error>
                              <v-icon color="grey-darken-1">mdi-image-off</v-icon>
                            </template>
                          </v-img>
                        </template>
                      </lxc-actions>
                      <div class="flex-grow-1" style="min-width: 0">
                        <div class="d-flex align-center ga-2">
                          <span class="status-dot" :class="`status-${lxc.state}`" :title="stateLabel(lxc.state)"></span>
                          <span class="font-weight-medium text-truncate">{{ lxc.name }}</span>
                        </div>
                        <div class="text-caption text-medium-emphasis text-truncate">{{ lxc.distribution || '-' }} · {{ lxc.architecture }}</div>
                      </div>
                    </div>

                    <div v-if="lxc.unprivileged || lxc.active_operation" class="d-flex flex-wrap ga-1 mt-2">
                      <v-chip v-if="lxc.unprivileged" size="x-small" variant="tonal">{{ $t('unprivileged') }}</v-chip>
                      <v-chip v-if="lxc.active_operation" size="x-small" variant="tonal" color="warning">{{ lxc.active_operation }} {{ $t('running') }}</v-chip>
                    </div>

                    <div class="d-flex ga-6 mt-1">
                      <div style="flex: 1 1 0; min-width: 0">
                        <div class="text-body-2"><span class="text-medium-emphasis">{{ $t('cpu') }}</span> {{ cpuText(lxc) }}</div>
                        <v-progress-linear :model-value="cpuPercent(lxc)" :color="usageColor(cpuPercent(lxc))" height="3" rounded bg-opacity="0.15" />
                      </div>
                      <div style="flex: 1 1 0; min-width: 0">
                        <div class="text-body-2"><span class="text-medium-emphasis">{{ $t('memory') }}</span> {{ memoryText(lxc) }}</div>
                        <v-progress-linear :model-value="memoryPercent(lxc)" :color="usageColor(memoryPercent(lxc))" height="3" rounded bg-opacity="0.15" />
                      </div>
                    </div>

                    <div class="d-flex align-center flex-wrap ga-2 mt-2">
                      <span v-if="lxc.ipv4 && lxc.ipv4.length" class="text-caption copy-ip" @click.stop="copyText(lxc.ipv4.join(', '))">{{ lxc.ipv4.join(', ') }}</span>
                      <v-spacer />
                      <span v-if="lxc.storage_size_human" class="text-caption">{{ lxc.storage_size_human }}</span>
                      <v-btn variant="text" icon size="x-small" :loading="lxc.calculating_storage" :disabled="lxc.invalid_config" :title="$t('calculate directory size')" color="primary" @click.stop="calculateContainerSize(lxc)">
                        <v-icon size="16">mdi-calculator</v-icon>
                      </v-btn>
                      <v-btn variant="text" icon="mdi-backup-restore" size="x-small" color="primary" :disabled="!lxc.name" :title="`${$t('backups')} / ${$t('snapshots')}`" @click.stop="$router.push(`/lxc/backups/${lxc.name}`)" />
                      <v-switch v-model="lxc.autostart" color="green" hide-details density="compact" class="flex-grow-0" :title="$t('autostart')" @change="switchAutostart(lxc)" />
                    </div>
                  </v-card>
                </template>
              </draggable>

              <v-table v-else-if="filteredLxcs.length" class="bg-transparent lxc-table">
                <thead>
                  <tr style="background-color: rgba(0, 0, 0, 0.04)">
                    <th style="width: 42px"></th>
                    <th style="min-width: 200px">{{ $t('name') }}</th>
                    <th style="width: 70px">{{ $t('backups') }}</th>
                    <th style="min-width: 120px">{{ $t('storage') }}</th>
                    <th style="min-width: 130px">{{ $t('cpu') }}</th>
                    <th style="min-width: 130px">{{ $t('memory') }}</th>
                    <th style="min-width: 150px">{{ $t('ip') }}</th>
                    <th style="width: 90px">{{ $t('autostart') }}</th>
                  </tr>
                </thead>

                <draggable v-model="lxcs" tag="tbody" item-key="Id" handle=".drag-handle" @end="onDragEnd">
                  <template #item="{ element: lxc }">
                    <tr v-if="filteredLxcs.includes(lxc)" :id="lxc.Id">
                      <td>
                        <lxc-actions :lxc="lxc" v-on="actionHandlers">
                          <template #activator="{ props }">
                            <v-icon v-if="lxc.invalid_config" v-bind="props" color="error" class="drag-handle" style="cursor: pointer">mdi-file-alert</v-icon>
                            <v-img v-else v-bind="props" class="drag-handle" :src="getLxcIconSrc(lxc)" alt="lxc image" width="24" height="24" style="cursor: pointer">
                              <template #error>
                                <v-icon color="grey-darken-1">mdi-image-off</v-icon>
                              </template>
                            </v-img>
                          </template>
                        </lxc-actions>
                      </td>

                      <td>
                        <div class="d-flex align-center ga-2">
                          <span class="status-dot" :class="`status-${lxc.state}`" :title="stateLabel(lxc.state)"></span>
                          <span class="font-weight-medium">{{ lxc.name }}</span>
                          <v-chip v-if="lxc.unprivileged" size="x-small" variant="tonal">{{ $t('unprivileged') }}</v-chip>
                          <v-chip v-if="lxc.active_operation" size="x-small" variant="tonal" color="warning">{{ lxc.active_operation }} {{ $t('running') }}</v-chip>
                        </div>
                        <div class="text-caption text-medium-emphasis">{{ lxc.distribution || '-' }} · {{ lxc.architecture }}</div>
                      </td>

                      <td>
                        <v-btn variant="text" icon="mdi-backup-restore" size="small" color="primary" :disabled="!lxc.name" :title="`${$t('backups')} / ${$t('snapshots')}`" @click.stop="$router.push(`/lxc/backups/${lxc.name}`)" />
                      </td>

                      <td>
                        <div class="d-flex align-center ga-1" style="overflow: hidden">
                          <span v-if="lxc.storage_size_human" class="text-body-2" style="white-space: nowrap">{{ lxc.storage_size_human }}</span>
                          <v-btn variant="text" icon size="x-small" :loading="lxc.calculating_storage" :disabled="lxc.invalid_config" :title="$t('calculate directory size')" color="primary" @click.stop="calculateContainerSize(lxc)">
                            <v-icon size="16">mdi-calculator</v-icon>
                          </v-btn>
                        </div>
                      </td>

                      <td>
                        <div class="text-body-2">{{ cpuText(lxc) }}</div>
                        <v-progress-linear :model-value="cpuPercent(lxc)" :color="usageColor(cpuPercent(lxc))" height="4" rounded bg-opacity="0.15" />
                      </td>

                      <td>
                        <div class="text-body-2">{{ memoryText(lxc) }}</div>
                        <v-progress-linear :model-value="memoryPercent(lxc)" :color="usageColor(memoryPercent(lxc))" height="4" rounded bg-opacity="0.15" />
                      </td>

                      <td>
                        <div v-if="lxc.ipv4 && lxc.ipv4.length" class="text-body-2 copy-ip" :title="$t('copy')" @click.stop="copyText(lxc.ipv4.join(', '))">{{ lxc.ipv4.join(', ') }}</div>
                        <v-tooltip v-if="lxc.ipv6 && lxc.ipv6.length" location="bottom">
                          <template #activator="{ props }">
                            <span v-bind="props" class="text-caption text-medium-emphasis copy-ip" @click.stop="copyText(lxc.ipv6.join(', '))">IPv6 ({{ lxc.ipv6.length }})</span>
                          </template>
                          <div v-for="ip in lxc.ipv6" :key="ip">{{ ip }}</div>
                        </v-tooltip>
                      </td>

                      <td>
                        <v-switch v-model="lxc.autostart" color="green" hide-details density="compact" @change="switchAutostart(lxc)" />
                      </td>
                    </tr>
                  </template>
                </draggable>
              </v-table>
            </v-card-text>
          </v-card>
        </v-container>
      </v-container>
    </pull-to-refresh>
  </v-container>

  <!-- Create LXC Dialog -->
  <v-dialog v-model="createDialog.value" max-width="700">
    <v-card class="pa-0" :title="$t('create lxc container')" prepend-icon="mdi-plus">
      <v-card-text>
        <v-text-field v-model="createDialog.name" :label="$t('name')" required />
        <v-select v-model="createDialog.distribution" :items="images.map((image) => image.name)" :label="$t('distribution')" :loading="lxcImagesLoading" required />
        <v-select v-model="createDialog.release" :items="getReleasesfromDistribution(createDialog.distribution)" :label="$t('release')" :loading="lxcImagesLoading" required />
        <v-select
          v-model="createDialog.arch"
          :items="getArchitectuesfromDistribution(createDialog.distribution, createDialog.release)"
          :label="$t('architecture')"
          :loading="lxcImagesLoading"
          required
        />
        <v-textarea v-model="createDialog.description" :label="$t('description')" rows="2" />
        <v-divider class="my-3"></v-divider>

        <div class="d-flex align-center justify-space-between mb-2">
          <span class="text-subtitle-2">{{ $t('mounts') }}</span>
          <v-btn variant="text" color="success" size="small" prepend-icon="mdi-plus" @click="createDialog.mounts.push({ source: '', destination: '', readonly: false, type: 'file' })">
            {{ $t('add') }}
          </v-btn>
        </div>

        <v-sheet v-if="!createDialog.mounts.length" border rounded class="pa-4 text-center text-medium-emphasis mb-2">
          {{ $t('no mounts defined') }}
        </v-sheet>

        <v-sheet v-for="(mount, i) in createDialog.mounts" :key="i" border rounded class="pa-3 mb-2">
          <v-row align="center">
            <v-col cols="12" sm="3">
              <v-text-field
                v-model="mount.source"
                :label="$t('source')"
                density="compact"
                variant="outlined"
                hide-details
                append-inner-icon="mdi-folder-open"
                @click:append-inner="
                  () => {
                    currentCreateMountIndex = i;
                    fsDialogVisibleCreate = true;
                  }
                "
              />
            </v-col>
            <v-col cols="12" sm="3">
              <v-text-field v-model="mount.destination" :label="$t('destination')" density="compact" variant="outlined" hide-details />
            </v-col>
            <v-col cols="6" sm="2">
              <v-select v-model="mount.type" :items="['file', 'directory']" :label="$t('type')" density="compact" variant="outlined" hide-details />
            </v-col>
            <v-col cols="4" sm="3" class="d-flex justify-center">
              <v-checkbox v-model="mount.readonly" :label="$t('readonly')" density="compact" hide-details class="flex-grow-0" style="white-space: nowrap" />
            </v-col>
            <v-col cols="2" sm="1" class="d-flex justify-end">
              <v-btn icon="mdi-delete-outline" variant="text" color="error" size="small" @click="createDialog.mounts.splice(i, 1)" />
            </v-col>
          </v-row>
        </v-sheet>

        <v-divider class="my-3"></v-divider>
        <v-switch v-model="createDialog.unprivileged" :label="$t('unprivileged')" class="mt-2" inset density="compact" hide-details="auto" color="green" />
        <v-switch v-model="createDialog.autostart" :label="$t('autostart')" class="mt-2" inset density="compact" hide-details="auto" color="green" />
        <v-switch v-model="createDialog.start_after_creation" :label="$t('start after creation')" class="mt-2" inset density="compact" hide-details="auto" color="green" />
      </v-card-text>
      <v-divider />
      <v-card-actions>
        <v-spacer />
        <v-btn text @click="createDialog.value = false" color="onPrimary">{{ $t('cancel') }}</v-btn>
        <v-btn color="onPrimary" @click="createLXC()">
          {{ $t('create') }}
        </v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>

  <!-- Delete LXC Dialog -->
  <v-dialog v-model="deleteDialog.value" max-width="500">
    <v-card class="pa-0">
      <v-card-title class="text-h6">{{ $t('delete') }} {{ deleteDialog.lxc ? deleteDialog.lxc.name : '' }}</v-card-title>
      <v-card-text>
        {{ $t('are you sure you want to delete this lxc container?') }}
      </v-card-text>
      <v-card-actions>
        <v-spacer />
        <v-btn text @click="deleteDialog.value = false" color="onPrimary">{{ $t('cancel') }}</v-btn>
        <v-btn color="red" @click="removeLXC(deleteDialog.lxc.name)">
          {{ $t('delete') }}
        </v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>

  <!-- Mounts Dialog -->
  <v-dialog v-model="mountsDialog.value" max-width="700">
    <v-card class="pa-0" :title="$t('mounts')" prepend-icon="mdi-database">
      <v-card-text>
        <div class="d-flex align-center justify-space-between mb-2">
          <span class="text-subtitle-2"></span>
          <v-btn variant="text" color="success" size="small" prepend-icon="mdi-plus" @click="mountsDialog.lxc?.mounts?.push({ source: '', destination: '', readonly: false, type: 'file' })">
            {{ $t('add') }}
          </v-btn>
        </div>

        <v-sheet v-if="!mountsDialog.lxc || !mountsDialog.lxc.mounts || !mountsDialog.lxc.mounts.length" border rounded class="pa-4 text-center text-medium-emphasis mb-2">
          {{ $t('no mounts defined') }}
        </v-sheet>

        <v-sheet v-for="(mount, i) in mountsDialog.lxc ? mountsDialog.lxc.mounts : []" :key="i" border rounded class="pa-3 mb-2">
          <v-row align="center">
            <v-col cols="12" sm="3">
              <v-text-field
                v-model="mount.source"
                :label="$t('source')"
                density="compact"
                variant="outlined"
                hide-details
                append-inner-icon="mdi-folder-open"
                @click:append-inner="
                  () => {
                    currentMountIndex = i;
                    fsDialogVisible = true;
                  }
                "
              />
            </v-col>
            <v-col cols="12" sm="3">
              <v-text-field v-model="mount.destination" :label="$t('destination')" density="compact" variant="outlined" hide-details />
            </v-col>
            <v-col cols="6" sm="2">
              <v-select v-model="mount.type" :items="['file', 'directory']" :label="$t('type')" density="compact" variant="outlined" hide-details />
            </v-col>
            <v-col cols="4" sm="3" class="d-flex justify-center">
              <v-checkbox v-model="mount.readonly" :label="$t('readonly')" density="compact" hide-details class="flex-grow-0" style="white-space: nowrap" />
            </v-col>
            <v-col cols="2" sm="1" class="d-flex justify-end">
              <v-btn icon="mdi-delete-outline" variant="text" color="error" size="small" @click="mountsDialog.lxc?.mounts?.splice(i, 1)" />
            </v-col>
          </v-row>
        </v-sheet>
      </v-card-text>
      <v-card-actions>
        <v-spacer />
        <v-btn text @click="mountsDialog.value = false" color="onPrimary">{{ $t('close') }}</v-btn>
        <v-btn color="onPrimary" @click="saveMounts(mountsDialog.lxc)" :disabled="!mountsDialog.lxc || !mountsDialog.lxc.mounts || mountsDialog.lxc.mounts.length <= 0">
          {{ $t('save') }}
        </v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>

  <!-- File Edit Dialog -->
  <FileEditDialog v-model="editFileDialogVisible" :path="selectedFilePath" :createBackup="true" :title="$t('edit file')" @saved="onFileSaved" />

  <!-- File System Navigator Dialog -->
  <FsNavigatorDialog
    v-model="fsDialogVisible"
    :initialPath="currentMountIndex >= 0 && mountsDialog.lxc?.mounts?.[currentMountIndex]?.source ? mountsDialog.lxc.mounts[currentMountIndex].source : '/'"
    :selectType="currentMountIndex >= 0 && mountsDialog.lxc?.mounts?.[currentMountIndex]?.type ? mountsDialog.lxc.mounts[currentMountIndex].type : 'directory'"
    :title="$t('select path')"
    @selected="
      (item) => {
        if (currentMountIndex >= 0 && mountsDialog.lxc?.mounts?.[currentMountIndex]) {
          mountsDialog.lxc.mounts[currentMountIndex].source = item.path;
          fsDialogVisible = false;
        }
      }
    "
  />

  <!-- File System Navigator Dialog for Create -->
  <FsNavigatorDialog
    v-model="fsDialogVisibleCreate"
    :initialPath="currentCreateMountIndex >= 0 && createDialog.mounts?.[currentCreateMountIndex]?.source ? createDialog.mounts[currentCreateMountIndex].source : '/'"
    :selectType="currentCreateMountIndex >= 0 && createDialog.mounts?.[currentCreateMountIndex]?.type ? createDialog.mounts[currentCreateMountIndex].type : 'directory'"
    :title="$t('select path')"
    @selected="
      (item) => {
        if (currentCreateMountIndex >= 0 && createDialog.mounts?.[currentCreateMountIndex]) {
          createDialog.mounts[currentCreateMountIndex].source = item.path;
          fsDialogVisibleCreate = false;
        }
      }
    "
  />

  <!-- Floating Action Button -->
  <v-fab @click="openCreateDialog()" color="primary" style="position: fixed; bottom: 32px; right: 32px; z-index: 1000" size="large" icon>
    <v-icon>mdi-plus</v-icon>
  </v-fab>
</template>

<script setup>
import { ref, onMounted, reactive, onUnmounted, computed } from 'vue';
import { showSnackbarError, showSnackbarSuccess } from '@/composables/snackbar';
import draggable from 'vuedraggable';
import { useI18n } from 'vue-i18n';
import { useOverlay } from '@/composables/useOverlay';
import { useApi } from '@/composables/useApi';
import { openTerminalPopup } from '@/composables/terminalpopup';
import FileEditDialog from '@/components/fileEditDialog.vue';
import FsNavigatorDialog from '@/components/fsNavigatorDialog.vue';
import PullToRefresh from '@/components/pullToRefresh.vue';
import LxcActions from '@/components/actions/lxcActions.vue';
import { useDisplay } from 'vuetify';
import { io } from 'socket.io-client';

const editFileDialogVisible = ref(false);
const selectedFilePath = ref('');
const fsDialogVisible = ref(false);
const currentMountIndex = ref(-1);
const fsDialogVisibleCreate = ref(false);
const currentCreateMountIndex = ref(-1);
const emit = defineEmits(['refresh-drawer', 'refresh-notifications-badge']);
const lxcs = ref([]);
const images = ref([]);
const { call } = useApi();
const { t } = useI18n();
const { mdAndDown } = useDisplay();
const createDialog = reactive({
  value: false,
  name: '',
  distribution: null,
  arch: null,
  release: null,
  architectures: null,
  autostart: false,
  description: '',
  start_after_creation: false,
  mounts: [],
});
const deleteDialog = reactive({
  value: false,
  lxc: null,
});
const mountsDialog = reactive({
  value: false,
  lxc: null,
});
const lxcsLoading = ref(true);
const lxcImagesLoading = ref(true);
const searchTerm = ref('');
const filteredLxcs = computed(() => {
  const term = (searchTerm.value || '').trim().toLowerCase();
  return lxcs.value.filter((lxc) => {
    if (!term) return true;
    return lxc.name && lxc.name.toLowerCase().includes(term);
  });
});
const outerCardMobileStyle = { marginBottom: '80px', background: 'transparent', border: 'none', boxShadow: 'none' };

const stateLabel = (state) => {
  if (state === 'running') return t('running');
  if (state === 'stopped') return t('stopped');
  if (state === 'frozen') return t('frozen');
  return state;
};

const clampPercent = (value) => {
  const num = Number(value);
  if (!Number.isFinite(num)) return 0;
  return Math.max(0, Math.min(100, num));
};

const cpuPercent = (lxc) => {
  if (lxc.state !== 'running' || !lxc.cpu || !lxc.cpu.usage) return 0;
  return clampPercent(lxc.cpu.usage);
};

const cpuText = (lxc) => {
  if (lxc.state !== 'running') return '-';
  const usage = lxc.cpu && lxc.cpu.usage ? lxc.cpu.usage.toFixed(2) : '0';
  return `${usage} ${lxc.cpu && lxc.cpu.unit ? lxc.cpu.unit : '%'}`;
};

const memoryPercent = (lxc) => {
  if (lxc.state !== 'running' || !lxc.memory) return 0;
  const m = lxc.memory;
  if (typeof m.percent === 'number') return clampPercent(m.percent);
  const limit = m.limit || m.total;
  if (typeof m.usage === 'number' && typeof limit === 'number' && limit > 0) return clampPercent((m.usage / limit) * 100);
  return 0;
};

const memoryText = (lxc) => {
  if (lxc.state !== 'running') return '-';
  return lxc.memory && lxc.memory.formatted ? lxc.memory.formatted : '-';
};

const usageColor = (percent) => {
  if (percent >= 90) return 'error';
  if (percent >= 70) return 'warning';
  return 'primary';
};

const copyText = async (text) => {
  if (!window.isSecureContext || !navigator.clipboard) {
    showSnackbarError(t('clipboard api not available in this context'));
    return;
  }
  try {
    await navigator.clipboard.writeText(text);
    showSnackbarSuccess(t('value copied to clipboard'));
  } catch (e) {
    showSnackbarError(t('clipboard api not available in this context'));
  }
};
let socket = null;

onMounted(() => {
  getLXCs();
  getLXCWS();
});

onUnmounted(() => {
  if (socket) {
    socket.removeAllListeners();
    socket.disconnect();
    socket = null;
  }
});

const actionHandlers = {
  webui: (lxc) => showWebui(lxc),
  terminal: (lxc) => openTerminal(lxc.name),
  start: (lxc) => startLXC(lxc.name),
  stop: (lxc) => stopLXC(lxc.name),
  restart: (lxc) => restartLXC(lxc.name),
  kill: (lxc) => killLXC(lxc.name),
  freeze: (lxc) => freezeLXC(lxc.name),
  unfreeze: (lxc) => unfreezeLXC(lxc.name),
  mounts: (lxc) => openMountsDialog(lxc),
  config: (lxc) => openFileEditor(lxc.config),
  delete: (lxc) => openDeleteDialog(lxc),
};

const openFileEditor = (path) => {
  selectedFilePath.value = path;
  editFileDialogVisible.value = true;
};
const onFileSaved = (file) => {};

const getLXCs = async () => {
  try {
    const [result, mosResult, usageResult] = await Promise.all([
      call('/api/v1/lxc/containers', {
        errorLabel: t('lxc containers could not be loaded'),
        showOverlay: false,
      }),
      call('/api/v1/lxc/mos/containers', {
        errorLabel: t('lxc mos data could not be loaded'),
        showOverlay: false,
      }),
      call('/api/v1/lxc/containers/usage', {
        errorLabel: t('lxc usage data could not be loaded'),
        showOverlay: false,
      }),
    ]);

    if (Array.isArray(mosResult)) {
      result.sort((a, b) => {
        const objA = mosResult.find((item) => item.name === a.name);
        const objB = mosResult.find((item) => item.name === b.name);
        const idxA = objA ? objA.index : Number.MAX_SAFE_INTEGER;
        const idxB = objB ? objB.index : Number.MAX_SAFE_INTEGER;
        return idxA - idxB;
      });
    }

    result.forEach((lxc) => {
      const mos = mosResult.find((item) => item.name === lxc.name);
      lxc.autostart = mos ? mos.autostart : false;
    });

    result.forEach((lxc) => {
      const usage = usageResult.find((item) => item.name === lxc.name);
      lxc.cpu = usage && usage.cpu ? usage.cpu : {};
      lxc.memory = usage && usage.memory ? usage.memory : {};
    });

    lxcs.value = result;
  } catch (e) {
  } finally {
    lxcsLoading.value = false;
  }
};

const getImages = async () => {
  try {
    const imagesResult = await call('/api/v1/lxc/images', {
      errorLabel: t('lxc images could not be loaded'),
      showOverlay: false,
    });

    images.value = Object.keys(imagesResult.distributions).map((key) => ({
      name: key,
      releases: imagesResult.distributions[key],
    }));
  } catch (e) {}
};

const stopLXC = async (name) => {
  try {
    await call(`/api/v1/lxc/containers/${name}/stop`, {
      method: 'POST',
      errorLabel: t('lxc container could not be stopped'),
      successLabel: t('lxc container stopped successfully'),
    });
    getLXCs();
  } catch (e) {}
};

const startLXC = async (name) => {
  try {
    await call(`/api/v1/lxc/containers/${name}/start`, {
      method: 'POST',
      errorLabel: t('lxc container could not be started'),
      successLabel: t('lxc container started successfully'),
    });
    getLXCs();
  } catch (e) {}
};

const killLXC = async (name) => {
  try {
    await call(`/api/v1/lxc/containers/${name}/kill`, {
      method: 'POST',
      errorLabel: t('lxc container could not be killed'),
      successLabel: t('lxc container killed successfully'),
    });
    getLXCs();
  } catch (e) {}
};

const createLXC = async () => {
  const newLXC = {
    name: createDialog.name,
    distribution: createDialog.distribution,
    release: createDialog.release,
    arch: createDialog.arch,
    unprivileged: createDialog.unprivileged,
    autostart: createDialog.autostart,
    description: createDialog.description,
    start_after_creation: createDialog.start_after_creation,
    mounts: createDialog.mounts.map((mount) => ({
      source: mount.source,
      destination: mount.destination,
      readonly: mount.readonly,
      type: mount.type,
    })),
  };

  try {
    await call('/api/v1/lxc/containers/create', {
      method: 'POST',
      body: newLXC,
      errorLabel: t('lxc container could not be created'),
      successLabel: t('lxc container created successfully'),
    });
    getLXCs();
    createDialog.value = false;
  } catch (e) {}
};

const removeLXC = async (name) => {
  try {
    await call(`/api/v1/lxc/containers/${name}`, {
      method: 'DELETE',
      errorLabel: t('lxc container could not be removed'),
      successLabel: t('lxc container removed successfully'),
    });
    getLXCs();
    deleteDialog.value = false;
  } catch (e) {}
};

const openTerminal = async (lxcName) => {
  const sessionId = await createLXCTerminalSession(lxcName);
  if (sessionId) {
    openTerminalPopup(sessionId);
  } else {
    showSnackbarError(t('failed to create terminal session'));
  }
};

const createLXCTerminalSession = async (lxcName) => {
  try {
    const result = await call('/api/v1/terminal/create', {
      method: 'POST',
      body: {
        command: 'lxc-attach',
        args: ['-n', lxcName],
      },
      errorLabel: t('failed to create terminal session'),
    });
    return result?.sessionId;
  } catch (e) {}
};

const switchAutostart = async (lxc) => {
  const autostart = [{ name: lxc.name, autostart: lxc.autostart }];

  try {
    await call(`/api/v1/lxc/mos/containers`, {
      method: 'POST',
      body: autostart,
      errorLabel: t('autostart setting could not be saved'),
      successLabel: t('autostart setting saved successfully'),
    });
  } catch (e) {}
};

const calculateContainerSize = async (lxc) => {
  try {
    lxc.calculating_storage = true;
    const result = await call(`/api/v1/lxc/containers/${lxc.name}/calc`, {
      errorLabel: t('error calculating directory size'),
      successLabel: t('directory size calculated'),
    });
    lxc.storage_size_human = result.size_human;
  } catch (e) {
  } finally {
    lxc.calculating_storage = false;
  }
};

const onDragEnd = async () => {
  const newOrder = lxcs.value.map((lxc, idx) => ({
    name: lxc.name,
    index: idx + 1,
    autostart: lxc.autostart,
  }));

  try {
    await call('/api/v1/lxc/mos/containers', {
      method: 'POST',
      body: newOrder,
      errorLabel: t('lxc container order could not be saved'),
      successLabel: t('lxc container order saved successfully'),
    });
  } catch (e) {}
};

const restartLXC = async (name) => {
  try {
    await call(`/api/v1/lxc/containers/${name}/restart`, {
      method: 'POST',
      errorLabel: t('lxc container could not be restarted'),
      successLabel: t('lxc container restarted successfully'),
    });
    getLXCs();
  } catch (e) {}
};

const freezeLXC = async (name) => {
  try {
    await call(`/api/v1/lxc/containers/${name}/freeze`, {
      method: 'POST',
      errorLabel: t('lxc container could not be freezed'),
      successLabel: t('lxc container freezed successfully'),
    });
    getLXCs();
  } catch (e) {}
};

const unfreezeLXC = async (name) => {
  try {
    await call(`/api/v1/lxc/containers/${name}/unfreeze`, {
      method: 'POST',
      errorLabel: t('lxc container could not be unfreezed'),
      successLabel: t('lxc container unfreezed successfully'),
    });
    getLXCs();
  } catch (e) {}
};

const openDeleteDialog = (lxc) => {
  deleteDialog.value = true;
  deleteDialog.lxc = lxc;
};

const openCreateDialog = async () => {
  createDialog.value = true;
  createDialog.name = '';
  createDialog.distribution = null;
  createDialog.release = null;
  createDialog.arch = null;
  await getImages();
  lxcImagesLoading.value = false;
};

const openMountsDialog = async (lxc) => {
  mountsDialog.value = true;
  mountsDialog.lxc = lxc;
  if (!mountsDialog.lxc.mounts) {
    mountsDialog.lxc.mounts = (await getMounts(lxc)) || [];
  }
};

const getMounts = async (lxc) => {
  try {
    return await call(`/api/v1/lxc/containers/${lxc.name}/mounts`, {
      errorLabel: t('mounts could not be loaded'),
      showOverlay: false,
    });
  } catch (e) {
    return [];
  }
};

const saveMounts = async (lxc) => {
  try {
    await call(`/api/v1/lxc/containers/${lxc.name}/mounts`, {
      method: 'PUT',
      body: lxc.mounts,
      errorLabel: t('mounts could not be saved'),
      successLabel: t('mounts saved successfully'),
    });
    mountsDialog.value = false;
    getLXCs();
  } catch (e) {}
};

const getLxcIconSrc = (lxc) => {
  if (lxc.custom_icon) {
    return `/lxc_custom/${lxc.name}.png`;
  } else {
    return `/os_icons/${lxc.distribution}.png`;
  }
};

const getReleasesfromDistribution = (distribution) => {
  const image = images.value.find((img) => img.name === distribution);
  return image ? Object.keys(image.releases) : [];
};

const getArchitectuesfromDistribution = (distribution, release) => {
  const image = images.value.find((img) => img.name === distribution);
  if (image && image.releases && image.releases[release]) {
    return image.releases[release].architectures || [];
  }
  return image ? image.architectures : [];
};

const showWebui = (lxc) => {
  if (!lxc.webui) return;
  let webui = lxc.webui;

  const addressMatch = webui.match(/\[ADDRESS\]/g);
  if (addressMatch) {
    const ipv4 = Array.isArray(lxc.ipv4) && lxc.ipv4.length > 0 ? lxc.ipv4[0] : '';
    webui = webui.replace(/\[ADDRESS\]/g, ipv4);
  }

  window.open(webui, '_blank');
};

const getLXCWS = () => {
  const authToken = localStorage.getItem('authToken');
  if (!authToken) {
    showSnackbarError(t('unknown error'), 'No auth token found');
    return;
  }

  if (socket) {
    socket.removeAllListeners();
    socket.disconnect();
    socket = null;
  }

  const wsUrl = __WS_BASE_URL__ || '';
  socket = io(wsUrl ? `${wsUrl}/lxc` : '/lxc', { path: '/api/v1/socket.io/', transports: ['websocket'], upgrade: false });

  socket.on('connect', () => {
    socket.emit('subscribe-container-usage', { token: authToken });
  });

  socket.on('connect_error', (err) => {
    showSnackbarError(t('unknown error'), `Connection error: ${err}`);
  });

  const apply = (data) => {
    if (!data) return;

    const updates = Array.isArray(data) ? data : data.containers && Array.isArray(data.containers) ? data.containers : [data];

    updates.forEach((update) => {
      if (!update || !update.name) return;

      const lxc = lxcs.value.find((x) => x.name === update.name);
      if (!lxc) return;

      if (update.cpu) lxc.cpu = update.cpu;
      if (update.memory) lxc.memory = update.memory;
      if (update.network) {
        if (Array.isArray(update.network.ipv4)) lxc.ipv4 = update.network.ipv4;
        if (Array.isArray(update.network.ipv6)) lxc.ipv6 = update.network.ipv6;
      }

      if (typeof update.state === 'string') lxc.state = update.state;
      if (typeof update.autostart === 'boolean') lxc.autostart = update.autostart;
    });
  };

  socket.on('container-usage-update', apply);
  socket.on('error', (err) => {
    console.log(err);
    showSnackbarError(t('unknown error'), `Socket error: ${String(err)}`);
  });
};
</script>

<style scoped>
.lxc-table {
  --v-table-header-height: 36px;
}
.lxc-table td,
.lxc-table th {
  padding: 6px 8px !important;
  vertical-align: middle;
}
.status-dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  flex-shrink: 0;
  background: rgb(var(--v-theme-error));
}
.status-running {
  background: rgb(var(--v-theme-success));
}
.status-stopped {
  background: rgba(var(--v-theme-on-surface), 0.4);
}
.status-frozen {
  background: rgb(var(--v-theme-info));
}
.copy-ip {
  cursor: pointer;
}
.copy-ip:hover {
  text-decoration: underline;
}
</style>
