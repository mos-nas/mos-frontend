<template>
  <v-container fluid class="d-flex justify-center">
    <pull-to-refresh :on-refresh="getVMs" class="w-100">
      <v-container style="width: 100%; max-width: 1920px" class="pa-0">
        <v-container fluid class="pt-2 pr-0 pl-0 pb-2">
          <div class="d-flex align-center flex-wrap ga-3 mb-4">
            <div style="width: 4px; height: 32px; border-radius: 2px; background: rgb(var(--v-theme-primary))"></div>
            <h2 class="font-weight-medium ma-0" style="font-weight: 600; line-height: 1.1">{{ t('vm') }}</h2>
            <v-spacer />
            <v-text-field v-model="searchTerm" :placeholder="t('search')" density="compact" hide-details clearable class="search-field" prepend-inner-icon="mdi-magnify" />
          </div>
        </v-container>
        <v-container fluid class="pa-0">
          <v-skeleton-loader v-if="vmsloading" :loading="true" type="card" :width="'100%'" :height="'60px'" class="mb-2" />
          <v-card v-else fluid class="pa-0" :style="mdAndDown ? outerCardMobileStyle : { marginBottom: '80px' }">
            <v-card-text class="pa-0">
              <div v-if="!filteredVms.length" class="d-flex flex-column align-center justify-center text-medium-emphasis pa-10">
                <v-icon size="48" class="mb-2">mdi-monitor-off</v-icon>
                <span>{{ t('no vms found') }}</span>
              </div>

              <div v-else-if="mdAndDown" class="d-flex flex-column ga-2">
                <v-card v-for="vm in filteredVms" :key="vm.name" class="vm-card pa-3">
                  <div class="d-flex align-center ga-3">
                    <vm-actions :vm="vm" v-on="actionHandlers">
                      <template #activator="{ props }">
                        <v-img v-bind="props" class="flex-grow-0" :src="getVmIconSrc(vm)" alt="vm image" width="28" height="28" style="cursor: pointer">
                          <template #error>
                            <v-icon color="grey-darken-1">mdi-image-off</v-icon>
                          </template>
                        </v-img>
                      </template>
                    </vm-actions>
                    <div class="flex-grow-1" style="min-width: 0">
                      <div class="d-flex align-center ga-2">
                        <span class="status-dot" :class="`status-${vm.state}`" :title="vm.state"></span>
                        <span class="font-weight-medium text-truncate">{{ vm.name }}</span>
                      </div>
                      <div v-if="vm.description" class="text-caption text-medium-emphasis text-truncate">{{ vm.description }}</div>
                    </div>
                    <v-icon color="grey-darken-1" style="cursor: pointer" @click="openInfoDialog(vm.name)">mdi-information-outline</v-icon>
                  </div>

                  <div class="d-flex ga-6 mt-2">
                    <div style="flex: 1 1 0; min-width: 0">
                      <div class="text-body-2"><span class="text-medium-emphasis">{{ $t('cpu') }}</span> {{ cpuText(vm) }}</div>
                      <v-progress-linear :model-value="cpuPercent(vm)" :color="usageColor(cpuPercent(vm))" height="3" rounded bg-opacity="0.15" />
                    </div>
                    <div style="flex: 1 1 0; min-width: 0">
                      <div class="text-body-2"><span class="text-medium-emphasis">{{ $t('memory') }}</span> {{ memoryText(vm) }}</div>
                      <v-progress-linear :model-value="memoryPercent(vm)" :color="usageColor(memoryPercent(vm))" height="3" rounded bg-opacity="0.15" />
                    </div>
                  </div>

                  <div class="d-flex align-center flex-wrap ga-2 mt-2">
                    <span v-if="vm.state === 'running' && vm.vncPort" class="text-caption">{{ $t('port') }} {{ vm.vncPort }}</span>
                    <v-spacer />
                    <span v-if="vm.storage_size_human" class="text-caption">{{ vm.storage_size_human }}</span>
                    <v-btn variant="text" icon size="x-small" :loading="vm.calculating_storage" :title="$t('calculate directory size')" color="primary" @click.stop="calculateVMSize(vm)">
                      <v-icon size="16">mdi-calculator</v-icon>
                    </v-btn>
                    <v-switch v-model="vm.autostart" color="green" hide-details density="compact" class="flex-grow-0" :title="$t('autostart')" @change="switchAutostart(vm)" />
                  </div>
                </v-card>
              </div>

              <v-table v-else class="bg-transparent vm-table">
                <thead>
                  <tr style="background-color: rgba(0, 0, 0, 0.04)">
                    <th style="width: 42px"></th>
                    <th style="min-width: 200px">{{ $t('name') }}</th>
                    <th style="min-width: 120px">{{ $t('storage') }}</th>
                    <th style="min-width: 130px">{{ $t('cpu load') }}</th>
                    <th style="min-width: 130px">{{ $t('memory') }}</th>
                    <th>{{ $t('disks') }}</th>
                    <th>{{ $t('port') }}</th>
                    <th style="width: 90px">{{ $t('autostart') }}</th>
                    <th style="width: 42px">{{ $t('info') }}</th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="vm in filteredVms" :key="vm.name">
                    <td>
                      <vm-actions :vm="vm" v-on="actionHandlers">
                        <template #activator="{ props }">
                          <v-img v-bind="props" :src="getVmIconSrc(vm)" alt="vm image" width="24" height="24" style="cursor: pointer">
                            <template #error>
                              <v-icon color="grey-darken-1">mdi-image-off</v-icon>
                            </template>
                          </v-img>
                        </template>
                      </vm-actions>
                    </td>

                    <td>
                      <div class="d-flex align-center ga-2">
                        <span class="status-dot" :class="`status-${vm.state}`" :title="vm.state"></span>
                        <span class="font-weight-medium">{{ vm.name }}</span>
                      </div>
                      <div v-if="vm.description" class="text-caption text-medium-emphasis">{{ vm.description }}</div>
                    </td>

                    <td>
                      <div class="d-flex align-center ga-1" style="overflow: hidden">
                        <span v-if="vm.storage_size_human" class="text-body-2" style="white-space: nowrap">{{ vm.storage_size_human }}</span>
                        <v-btn variant="text" icon size="x-small" :loading="vm.calculating_storage" :title="$t('calculate directory size')" color="primary" @click.stop="calculateVMSize(vm)">
                          <v-icon size="16">mdi-calculator</v-icon>
                        </v-btn>
                      </div>
                    </td>

                    <td>
                      <div class="text-body-2">{{ cpuText(vm) }}</div>
                      <v-progress-linear :model-value="cpuPercent(vm)" :color="usageColor(cpuPercent(vm))" height="4" rounded bg-opacity="0.15" />
                    </td>

                    <td>
                      <div class="text-body-2">{{ memoryText(vm) }}</div>
                      <v-progress-linear :model-value="memoryPercent(vm)" :color="usageColor(memoryPercent(vm))" height="4" rounded bg-opacity="0.15" />
                    </td>

                    <td>
                      <div v-if="vm.disks && vm.disks.length > 0">
                        <div v-for="(disk, index) in vm.disks" :key="index" class="text-caption">{{ disk.source }}</div>
                      </div>
                      <span v-else>-</span>
                    </td>

                    <td>{{ vm.state === 'running' ? vm.vncPort || '-' : '-' }}</td>

                    <td>
                      <v-switch v-model="vm.autostart" color="green" hide-details density="compact" @change="switchAutostart(vm)" />
                    </td>

                    <td>
                      <v-icon color="grey-darken-1" style="cursor: pointer" @click="openInfoDialog(vm.name)">mdi-information-outline</v-icon>
                    </td>
                  </tr>
                </tbody>
              </v-table>
            </v-card-text>
          </v-card>
        </v-container>
      </v-container>
    </pull-to-refresh>
  </v-container>

  <!-- Create VM Dialog -->
  <v-dialog v-model="createVmDialog" max-width="800">
    <v-card class="pa-0" :title="$t('create vm')" prepend-icon="mdi-plus">
      <v-card-text style="overflow: auto">
        <v-text-field v-model="newVm.name" :label="$t('name')" variant="outlined" class="my-2" hide-details="auto">
          <template #append-inner>
            <v-menu :close-on-content-click="true" location="bottom end">
              <template #activator="{ props }">
                <div v-bind="props" class="icon-picker">
                  <v-img v-if="newVm.icon" :src="`/os_icons/${newVm.icon}.png`" width="24" height="24">
                    <template #error>
                      <v-icon color="grey-darken-1">mdi-image-off</v-icon>
                    </template>
                  </v-img>
                  <v-icon v-else color="grey-darken-1">mdi-image-plus</v-icon>
                </div>
              </template>
              <v-card max-width="350" max-height="400" style="overflow-x: hidden; overflow-y: auto">
                <v-card-text class="pa-2">
                  <div class="icon-grid">
                    <div
                      v-for="iconItem in vmCapabilities.icons || []"
                      :key="iconItem.icon"
                      class="icon-tile"
                      :class="{ 'icon-tile-selected': newVm.icon === iconItem.icon }"
                      @click="newVm.icon = iconItem.icon"
                    >
                      <v-img :src="`/os_icons/${iconItem.icon}.png`" width="32" height="32">
                        <template #error>
                          <v-icon color="grey-darken-1">mdi-image-off</v-icon>
                        </template>
                      </v-img>
                      <span class="icon-tile-label">{{ iconItem.namePretty }}</span>
                    </div>
                  </div>
                </v-card-text>
              </v-card>
            </v-menu>
          </template>
        </v-text-field>
        <v-row class="ga-4">
          <v-col cols="auto" class="flex-grow-1">
            <v-slider
              style="margin-top: 12px"
              v-model="newVm.memorySize"
              :label="$t('Memory Size (GB)')"
              step="1"
              min="2"
              :max="availableSystemMemory - 4"
              thumb-label="always"
              variant="outlined"
              class="mb-0 thumb-bottom"
            />
          </v-col>
          <v-col v-if="vmSettings.hugepages?.enabled" cols="auto" class="d-flex flex-column justify-center align-center">
            <v-checkbox v-model="newVm.hugepages" hide-details density="compact" />
            <small class="text-center mt-0">{{ $t('Hugepages') }}</small>
          </v-col>
        </v-row>
        <v-divider class="my-4" />
        <!-- Cpu Configuration -->
        <div class="mb-4">
          <v-row>
            <v-col cols="12" class="d-flex align-center justify-space-between">
              <span class="text-title-medium font-weight-bold">{{ $t('cpu') }}</span>
            </v-col>
          </v-row>
          <v-slider
            :model-value="newVm.selectedCores.length"
            @update:model-value="selectFirstNCores"
            :label="$t('cores')"
            min="1"
            :max="(cpu.cores || []).length || 0"
            step="1"
            thumb-label="always"
            variant="outlined"
          />
          <details>
            <summary style="cursor: pointer; color: var(--v-theme-primary); text-decoration: underline" class="text-body-2 mb-0">{{ $t('core pinning') }}</summary>
            <v-row v-for="(core, i) in (cpu.cores || []).filter((c) => c.isPhysical)" :key="i" density="comfortable" class="align-center flex-wrap ga-2" no-gutters>
              <v-col cols="auto" class="py-0">
                <div class="core-row" style="min-width: 0; display: flex; align-items: center; gap: 6px">
                  <v-checkbox v-model="newVm.selectedCores" :name="`core-${core.number}`" :value="core.number" hide-details density="compact" />
                  <div class="core-label text-body-2">
                    <small>
                      <b>Core-{{ core.number }}</b>
                    </small>
                  </div>
                </div>
              </v-col>
              <v-col cols="auto" class="py-0" v-for="(thread, ti) in (cpu.cores || []).filter((c) => c.isHyperThreaded && c.physicalCoreNumber === core.number)" :key="ti">
                <div class="core-row" style="min-width: 0; display: flex; align-items: center; gap: 6px">
                  <v-checkbox v-model="newVm.selectedCores" :name="`thread-${thread.number}`" :value="thread.number" hide-details density="compact" />
                  <div class="core-label text-body-2">
                    <small>
                      <b>Ht-{{ thread.number }}</b>
                    </small>
                  </div>
                </div>
              </v-col>
            </v-row>
          </details>
        </div>
        <v-divider class="my-4" />
        <v-select v-model="newVm.machineTypeArchitecture" :items="availableMachineTypeArchitectures" :label="$t('machine type')" variant="outlined" class="mt-8 mb-3" />
        <v-select
          v-if="newVm.machineTypeArchitecture"
          v-model="newVm.machineType"
          :items="selectedMachineTypeVersions"
          item-title="title"
          item-value="value"
          :label="$t('version')"
          variant="outlined"
          class="mb-3"
        />
        <v-select v-model="newVm.biosType" :items="vmCapabilities.biosTypes" :label="$t('BIOS Type')" variant="outlined" class="mb-4" />
        <v-divider class="my-4" />
        <!-- Disks Configuration -->
        <div class="mb-4">
          <v-row>
            <v-col cols="12" class="d-flex align-center justify-space-between">
              <span class="text-title-medium font-weight-bold">{{ $t('disks') }}</span>
              <v-btn variant="text" size="small" color="green" class="ma-1 pa-0 float-right" style="min-width: 0; color: green" @click="addDisk()" title="Add" aria-label="add">
                <v-icon size="18" class="mr-1">mdi-plus</v-icon>
                {{ $t('add') }}
              </v-btn>
            </v-col>
          </v-row>
          <v-card v-for="(disk, index) in newVm.disks" :key="index" class="mb-3 pa-3" variant="outlined">
            <div class="d-flex align-items-center mb-2">
              <span class="text-subtitle-2">{{ $t('disk') }} {{ index + 1 }}</span>
              <v-spacer />
              <v-btn size="x-small" icon="mdi-delete" variant="text" color="error" @click="removeDisk(index)" />
            </div>
            <v-row density="comfortable">
              <v-col cols="12" md="12">
                <v-text-field
                  v-model="disk.source"
                  :label="$t('source')"
                  append-inner-icon="mdi-folder"
                  variant="outlined"
                  density="compact"
                  hide-details
                  placeholder="/path/to/disk.qcow2"
                  @click:append-inner="
                    fsDialogDisk = true;
                    fsDialogInitialPath = vmCapabilities.vdisk_directory || '/';
                    fsDialogCallback = (item) => {
                      disk.source = item.path;
                    };
                  "
                />
              </v-col>
              <v-col cols="12" md="3">
                <v-text-field v-model="disk.size" :label="$t('size')" variant="outlined" density="compact" hide-details placeholder="20G" />
              </v-col>

              <v-col cols="12" md="3">
                <v-select v-model="disk.bus" :items="vmCapabilities.diskBuses" :label="$t('bus')" variant="outlined" density="compact" hide-details />
              </v-col>
              <v-col cols="12" md="3">
                <v-select v-model="disk.format" :items="vmCapabilities.diskFormats" :label="$t('format')" variant="outlined" density="compact" hide-details />
              </v-col>
              <v-col cols="12" md="3">
                <v-text-field v-model="disk.boot_order" :label="$t('boot order')" variant="outlined" density="compact" hide-details type="number" placeholder="1" />
              </v-col>
            </v-row>
          </v-card>
        </div>
        <v-divider class="my-4" />
        <!-- CD-ROM Configuration -->
        <div class="mb-4">
          <v-row>
            <v-col cols="12" class="d-flex align-center justify-space-between">
              <span class="text-title-medium font-weight-bold">{{ $t('CD-ROM') }}</span>
              <v-btn variant="text" size="small" color="green" class="ma-1 pa-0 float-right" style="min-width: 0; color: green" @click="addCdrom()" title="Add" aria-label="add">
                <v-icon size="18" class="mr-1">mdi-plus</v-icon>
                {{ $t('add') }}
              </v-btn>
            </v-col>
          </v-row>
          <v-card v-for="(cdrom, index) in newVm.cdroms" :key="index" class="mb-3 pa-3" variant="outlined">
            <div class="d-flex align-items-center mb-2">
              <span class="text-subtitle-2">{{ $t('CD-ROM') }} {{ index + 1 }}</span>
              <v-spacer />
              <v-btn size="x-small" icon="mdi-delete" variant="text" color="error" @click="removeCdrom(index)" />
            </div>
            <v-row density="comfortable">
              <v-col cols="12" md="12">
                <v-text-field
                  v-model="cdrom.source"
                  :label="$t('source')"
                  append-inner-icon="mdi-folder"
                  variant="outlined"
                  density="compact"
                  hide-details
                  placeholder="/path/to/image.iso"
                  @click:append-inner="
                    fsDialogCdRom = true;
                    fsDialogInitialPath = '/';
                    fsDialogCallback = (item) => {
                      cdrom.source = item.path;
                    };
                  "
                />
              </v-col>
              <v-col cols="12" md="8">
                <v-select v-model="cdrom.bus" :items="vmCapabilities.diskBuses" :label="$t('bus')" variant="outlined" density="compact" hide-details />
              </v-col>
              <v-col cols="12" md="4">
                <v-text-field v-model="cdrom.boot_order" :label="$t('boot order')" variant="outlined" density="compact" hide-details type="number" placeholder="2" />
              </v-col>
            </v-row>
          </v-card>
        </div>
        <v-divider class="my-4" />

        <!-- VirtIO ISO Configuration -->
        <div class="mb-4">
          <div class="d-flex align-items-center mb-2">
            <span class="text-title-medium font-weight-bold">{{ $t('virtio drivers') }}</span>
          </div>
          <v-select
            v-model="newVm.virtioIso"
            :items="virtioIsoOptions"
            item-title="title"
            item-value="value"
            :label="$t('virtio iso')"
            variant="outlined"
            density="compact"
            clearable
            hide-details
            append-icon="mdi-download"
            @click:append="downloadVirtioIso()"
            append-inner-icon="mdi-refresh"
            @click:append-inner="getVmCapabilities()"
          />
        </div>
        <v-divider class="my-4" />

        <!-- Networks Configuration -->
        <div class="mb-4">
          <v-row>
            <v-col cols="12" class="d-flex align-center justify-space-between">
              <span class="text-title-medium font-weight-bold">{{ $t('network adapter') }}</span>
              <v-btn variant="text" size="small" color="green" class="ma-1 pa-0 float-right" style="min-width: 0; color: green" @click="addNetwork()" title="Add" aria-label="add">
                <v-icon size="18" class="mr-1">mdi-plus</v-icon>
                {{ $t('add') }}
              </v-btn>
            </v-col>
          </v-row>
          <v-card v-for="(network, index) in newVm.networks" :key="index" class="mb-3 pa-3" variant="outlined">
            <div class="d-flex align-items-center mb-2">
              <span class="text-subtitle-2">{{ $t('network') }} {{ index + 1 }}</span>
              <v-spacer />
              <v-btn size="x-small" icon="mdi-delete" variant="text" color="error" @click="removeNetwork(index)" />
            </div>
            <v-row density="comfortable">
              <v-col cols="12" md="6">
                <v-select v-model="network.type" :items="vmCapabilities.networkTypes" :label="$t('type')" variant="outlined" density="compact" hide-details />
              </v-col>
              <v-col cols="12" md="6">
                <v-select v-model="network.source" :items="vmCapabilities.networks.bridges" :label="$t('source')" variant="outlined" density="compact" hide-details />
              </v-col>
              <v-col cols="12" md="6">
                <v-select v-model="network.model" :items="vmCapabilities.networkModels" :label="$t('model')" variant="outlined" density="compact" hide-details />
              </v-col>
              <v-col cols="12" md="6">
                <v-text-field v-model="network.mac" :label="$t('MAC Address')" variant="outlined" density="compact" hide-details placeholder="XX:XX:XX:XX:XX:XX" />
              </v-col>
            </v-row>
          </v-card>
        </div>
        <v-divider class="my-4" />

        <!-- Graphics Configuration -->
        <div class="mb-4">
          <span class="text-title-medium font-weight-bold">{{ $t('graphics') }}</span>
          <v-card class="pa-3" variant="outlined">
            <v-row density="comfortable">
              <v-col cols="12" md="3">
                <v-select v-model="newVm.graphics.type" :items="vmCapabilities.graphicsTypes" :label="$t('type')" variant="outlined" density="compact" hide-details />
              </v-col>
              <v-col cols="12" md="3">
                <v-select v-model="newVm.graphics.keymap" :items="vmCapabilities.vncKeymaps" :label="$t('keymap')" variant="outlined" density="compact" hide-details />
              </v-col>
              <v-col cols="12" md="3">
                <v-text-field v-model="newVm.graphics.port" :label="$t('port')" variant="outlined" density="compact" hide-details placeholder="auto if empty" />
              </v-col>
              <v-col cols="12" md="3">
                <v-text-field v-model="newVm.graphics.listen" :label="$t('listen')" variant="outlined" density="compact" hide-details placeholder="0.0.0.0" />
              </v-col>
            </v-row>
          </v-card>
        </div>
        <v-divider class="my-4" />

        <!-- Host Devices Configuration -->
        <div class="mb-4">
          <v-row>
            <v-col cols="12" class="d-flex align-center justify-space-between">
              <span class="text-title-medium font-weight-bold">{{ $t('host devices') }}</span>
              <v-btn variant="text" size="small" color="green" class="ma-1 pa-0 float-right" style="min-width: 0; color: green" @click="addHostDevice()" title="Add" aria-label="add">
                <v-icon size="18" class="mr-1">mdi-plus</v-icon>
                {{ $t('add') }}
              </v-btn>
            </v-col>
          </v-row>
          <v-card v-for="(hostdevice, index) in newVm.hostdevices" :key="index" class="mb-3 pa-3" variant="outlined">
            <div class="d-flex align-items-center mb-2">
              <span class="text-subtitle-2">{{ $t('host devices') }} {{ index + 1 }}</span>
              <v-spacer />
              <v-btn size="x-small" icon="mdi-delete" variant="text" color="error" @click="removeHostDevice(index)" />
            </div>
            <v-row density="comfortable">
              <v-col cols="12">
                <v-select
                  v-model="hostdevice.address"
                  :items="Object.entries(pcieDevices).map(([value, text]) => ({ value, title: `${value} - ${text}` }))"
                  :label="$t('PCI Address')"
                  variant="outlined"
                  density="compact"
                  hide-details
                  placeholder="0000:01:00.0"
                />
              </v-col>
            </v-row>
          </v-card>
        </div>
        <v-divider class="my-4" />

        <!-- USB Devices Configuration -->
        <div class="mb-4">
          <v-row>
            <v-col cols="12" class="d-flex align-center justify-space-between">
              <span class="text-title-medium font-weight-bold">{{ $t('usb devices') }}</span>
              <v-btn variant="text" size="small" color="green" class="ma-1 pa-0 float-right" style="min-width: 0; color: green" @click="addUsbDevice()" title="Add" aria-label="add">
                <v-icon size="18" class="mr-1">mdi-plus</v-icon>
                {{ $t('add') }}
              </v-btn>
            </v-col>
          </v-row>
          <v-card v-for="(usbdevice, index) in newVm.usbdevices" :key="index" class="mb-3 pa-3" variant="outlined">
            <div class="d-flex align-items-center mb-2">
              <span class="text-subtitle-2">{{ $t('usb devices') }} {{ index + 1 }}</span>
              <v-spacer />
              <v-btn size="x-small" icon="mdi-delete" variant="text" color="error" @click="removeUsbDevice(index)" />
            </div>
            <v-row density="comfortable">
              <v-col cols="12">
                <v-select
                  v-model="usbdevice.device"
                  :items="Object.entries(usbDevices).map(([value, text]) => ({ value, title: `${value} - ${text}` }))"
                  :label="$t('USB Device')"
                  variant="outlined"
                  density="compact"
                  hide-details
                  placeholder="1234:5678"
                />
              </v-col>
            </v-row>
          </v-card>
        </div>
      </v-card-text>
      <v-divider />
      <v-card-actions style="flex-shrink: 0">
        <v-btn color="onPrimary" @click="createVmDialog = false">{{ $t('cancel') }}</v-btn>
        <v-btn color="onPrimary" @click="createVM()">{{ $t('create') }}</v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>

  <!-- Edit VM Dialog -->
  <v-dialog v-model="editVmDialog" max-width="800">
    <v-card class="pa-0" :title="$t('edit vm')" prepend-icon="mdi-pencil">
      <v-card-text style="overflow: auto">
        <v-alert type="warning" variant="tonal" density="compact" class="mb-2" style="font-size: 0.875rem" icon="mdi-alert-circle" :icon-size="20">
          {{ $t('Custom XML changes will be overwritten by this dialog') }}
        </v-alert>
        <v-text-field v-model="editedVm.name" :label="$t('name')" variant="outlined" class="my-2" hide-details="auto" readonly>
          <template #append-inner>
            <v-menu :close-on-content-click="true" location="bottom end">
              <template #activator="{ props }">
                <div v-bind="props" class="icon-picker">
                  <v-img v-if="editedVm.icon" :src="`/os_icons/${editedVm.icon}.png`" width="24" height="24">
                    <template #error>
                      <v-icon color="grey-darken-1">mdi-image-off</v-icon>
                    </template>
                  </v-img>
                  <v-icon v-else color="grey-darken-1">mdi-image-plus</v-icon>
                </div>
              </template>
              <v-card max-width="350" max-height="400" style="overflow-x: hidden; overflow-y: auto">
                <v-card-text class="pa-2">
                  <div class="icon-grid">
                    <div
                      v-for="iconItem in vmCapabilities.icons || []"
                      :key="iconItem.icon"
                      class="icon-tile"
                      :class="{ 'icon-tile-selected': editedVm.icon === iconItem.icon }"
                      @click="editedVm.icon = iconItem.icon"
                    >
                      <v-img :src="`/os_icons/${iconItem.icon}.png`" width="32" height="32">
                        <template #error>
                          <v-icon color="grey-darken-1">mdi-image-off</v-icon>
                        </template>
                      </v-img>
                      <span class="icon-tile-label">{{ iconItem.namePretty }}</span>
                    </div>
                  </div>
                </v-card-text>
              </v-card>
            </v-menu>
          </template>
        </v-text-field>
        <v-row class="align-center" no-gutters>
          <v-col>
            <v-slider
              style="margin-top: 12px"
              v-model="editedVm.memorySize"
              :label="$t('Memory Size (GB)')"
              step="1"
              min="1"
              :max="availableSystemMemory - 4"
              thumb-label="always"
              variant="outlined"
              class="mb-0 thumb-bottom"
            />
          </v-col>
          <v-col v-if="vmSettings.hugepages?.enabled" cols="auto" class="d-flex flex-column justify-center align-center ml-3">
            <v-checkbox v-model="editedVm.hugepages" hide-details density="compact" />
            <small class="text-center mt-0">{{ $t('Hugepages') }}</small>
          </v-col>
        </v-row>
        <v-divider class="my-4" />
        <!-- Cpu Configuration -->
        <div class="mb-4">
          <v-row>
            <v-col cols="12" class="d-flex align-center justify-space-between">
              <span class="text-title-medium font-weight-bold">{{ $t('cpu') }}</span>
            </v-col>
          </v-row>
          <v-slider
            :model-value="editedVm.selectedCores.length"
            @update:model-value="selectFirstNCoresEdit"
            :label="$t('cores')"
            min="1"
            :max="(cpu.cores || []).length || 0"
            step="1"
            thumb-label="always"
            variant="outlined"
            class="mb-4"
          />
          <details>
            <summary style="cursor: pointer; color: var(--v-theme-primary); text-decoration: underline" class="text-body-2 mb-0">{{ $t('core pinning') }}</summary>
            <v-row v-for="(core, i) in (cpu.cores || []).filter((c) => c.isPhysical)" :key="i" density="comfortable" class="align-center flex-wrap ga-2" no-gutters>
              <v-col cols="auto" class="py-0">
                <div class="core-row" style="min-width: 0; display: flex; align-items: center; gap: 6px">
                  <v-checkbox v-model="editedVm.selectedCores" :name="`core-${core.number}`" :value="core.number" hide-details density="compact" />
                  <div class="core-label text-body-2">
                    <small>
                      <b>Core-{{ core.number }}</b>
                    </small>
                  </div>
                </div>
              </v-col>
              <v-col cols="auto" class="py-0" v-for="(thread, ti) in (cpu.cores || []).filter((c) => c.isHyperThreaded && c.physicalCoreNumber === core.number)" :key="ti">
                <div class="core-row" style="min-width: 0; display: flex; align-items: center; gap: 6px">
                  <v-checkbox v-model="editedVm.selectedCores" :name="`thread-${thread.number}`" :value="thread.number" hide-details density="compact" />
                  <div class="core-label text-body-2">
                    <small>
                      <b>Ht-{{ thread.number }}</b>
                    </small>
                  </div>
                </div>
              </v-col>
            </v-row>
          </details>
        </div>
        <v-divider class="my-4" />
        <v-select v-model="editedVm.machineTypeArchitecture" :items="availableMachineTypeArchitectures" :label="$t('machine type')" variant="outlined" class="mt-8 mb-3" />
        <v-select
          v-if="editedVm.machineTypeArchitecture"
          v-model="editedVm.machineType"
          :items="selectedMachineTypeVersions"
          item-title="title"
          item-value="value"
          :label="$t('version')"
          variant="outlined"
          class="mb-3"
        />
        <v-select v-model="editedVm.biosType" :items="vmCapabilities.biosTypes" :label="$t('BIOS Type')" variant="outlined" class="mb-4" />
        <v-divider class="my-4" />
        <!-- Disks Configuration -->
        <div class="mb-4">
          <v-row>
            <v-col cols="12" class="d-flex align-center justify-space-between">
              <span class="text-title-medium font-weight-bold">{{ $t('disks') }}</span>
              <v-btn variant="text" size="small" color="green" class="ma-1 pa-0 float-right" style="min-width: 0; color: green" @click="addDiskEdit" title="Add" aria-label="add">
                <v-icon size="18" class="mr-1">mdi-plus</v-icon>
                {{ $t('add') }}
              </v-btn>
            </v-col>
          </v-row>
          <v-card v-for="(disk, index) in editedVm.disks" :key="index" class="mb-3 pa-3" variant="outlined">
            <div class="d-flex align-items-center mb-2">
              <span class="text-subtitle-2">{{ $t('disk') }} {{ index + 1 }}</span>
              <v-spacer />
              <v-btn size="x-small" icon="mdi-delete" variant="text" color="error" @click="removeDiskEdit(index)" />
            </div>
            <v-row density="comfortable">
              <v-col cols="12" md="12">
                <v-text-field
                  v-model="disk.source"
                  :label="$t('source')"
                  append-inner-icon="mdi-folder"
                  variant="outlined"
                  density="compact"
                  hide-details
                  placeholder="/path/to/disk.qcow2"
                  @click:append-inner="
                    fsDialogDisk = true;
                    fsDialogInitialPath = vmCapabilities.vdisk_directory || '/';
                    fsDialogCallback = (item) => {
                      disk.source = item.path;
                    };
                  "
                />
              </v-col>
              <v-col cols="12" md="3">
                <v-text-field v-model="disk.size" :label="$t('size')" variant="outlined" density="compact" hide-details placeholder="20G" />
              </v-col>
              <v-col cols="12" md="3">
                <v-select v-model="disk.bus" :items="vmCapabilities.diskBuses" :label="$t('bus')" variant="outlined" density="compact" hide-details />
              </v-col>
              <v-col cols="12" md="3">
                <v-select v-model="disk.format" :items="vmCapabilities.diskFormats" :label="$t('format')" variant="outlined" density="compact" hide-details />
              </v-col>
              <v-col cols="12" md="3">
                <v-text-field v-model="disk.boot_order" :label="$t('boot order')" variant="outlined" density="compact" hide-details type="number" placeholder="1" />
              </v-col>
            </v-row>
          </v-card>
        </div>
        <v-divider class="my-4" />
        <!-- CD-ROM Configuration -->
        <div class="mb-4">
          <v-row>
            <v-col cols="12" class="d-flex align-center justify-space-between">
              <span class="text-title-medium font-weight-bold">{{ $t('CD-ROM') }}</span>
              <v-btn variant="text" size="small" color="green" class="ma-1 pa-0 float-right" style="min-width: 0; color: green" @click="addCdromEdit" title="Add" aria-label="add">
                <v-icon size="18" class="mr-1">mdi-plus</v-icon>
                {{ $t('add') }}
              </v-btn>
            </v-col>
          </v-row>
          <v-card v-for="(cdrom, index) in editedVm.cdroms" :key="index" class="mb-3 pa-3" variant="outlined">
            <div class="d-flex align-items-center mb-2">
              <span class="text-subtitle-2">{{ $t('CD-ROM') }} {{ index + 1 }}</span>
              <v-spacer />
              <v-btn size="x-small" icon="mdi-delete" variant="text" color="error" @click="removeCdromEdit(index)" />
            </div>
            <v-row density="comfortable">
              <v-col cols="12" md="12">
                <v-text-field
                  v-model="cdrom.source"
                  :label="$t('source')"
                  append-inner-icon="mdi-folder"
                  variant="outlined"
                  density="compact"
                  hide-details
                  placeholder="/path/to/image.iso"
                  @click:append-inner="
                    fsDialogCdRom = true;
                    fsDialogInitialPath = '/';
                    fsDialogCallback = (item) => {
                      cdrom.source = item.path;
                    };
                  "
                />
              </v-col>
              <v-col cols="12" md="8">
                <v-select v-model="cdrom.bus" :items="vmCapabilities.diskBuses" :label="$t('bus')" variant="outlined" density="compact" hide-details />
              </v-col>
              <v-col cols="12" md="4">
                <v-text-field v-model="cdrom.boot_order" :label="$t('boot order')" variant="outlined" density="compact" hide-details type="number" placeholder="2" />
              </v-col>
            </v-row>
          </v-card>
        </div>
        <v-divider class="my-4" />

        <!-- VirtIO ISO Configuration -->
        <div class="mb-4">
          <div class="d-flex align-items-center mb-2">
            <span class="text-title-medium font-weight-bold">{{ $t('virtio drivers') }}</span>
          </div>
          <v-select
            v-model="editedVm.virtioIso"
            :items="virtioIsoOptions"
            item-title="title"
            item-value="value"
            :label="$t('virtio iso')"
            variant="outlined"
            density="compact"
            clearable
            hide-details
            append-icon="mdi-download"
            @click:append="downloadVirtioIso()"
            append-inner-icon="mdi-refresh"
            @click:append-inner="getVmCapabilities()"
          />
        </div>
        <v-divider class="my-4" />

        <!-- Networks Configuration -->
        <div class="mb-4">
          <v-row>
            <v-col cols="12" class="d-flex align-center justify-space-between">
              <span class="text-title-medium font-weight-bold">{{ $t('network adapter') }}</span>
              <v-btn variant="text" size="small" color="green" class="ma-1 pa-0 float-right" style="min-width: 0; color: green" @click="addNetworkEdit" title="Add" aria-label="add">
                <v-icon size="18" class="mr-1">mdi-plus</v-icon>
                {{ $t('add') }}
              </v-btn>
            </v-col>
          </v-row>
          <v-card v-for="(network, index) in editedVm.networks" :key="index" class="mb-3 pa-3" variant="outlined">
            <div class="d-flex align-items-center mb-2">
              <span class="text-subtitle-2">{{ $t('network') }} {{ index + 1 }}</span>
              <v-spacer />
              <v-btn size="x-small" icon="mdi-delete" variant="text" color="error" @click="removeNetworkEdit(index)" />
            </div>
            <v-row density="comfortable">
              <v-col cols="12" md="6">
                <v-select v-model="network.type" :items="vmCapabilities.networkTypes" :label="$t('type')" variant="outlined" density="compact" hide-details />
              </v-col>
              <v-col cols="12" md="6">
                <v-select v-model="network.source" :items="vmCapabilities.networks.bridges" :label="$t('source')" variant="outlined" density="compact" hide-details />
              </v-col>
              <v-col cols="12" md="6">
                <v-select v-model="network.model" :items="vmCapabilities.networkModels" :label="$t('model')" variant="outlined" density="compact" hide-details />
              </v-col>
              <v-col cols="12" md="6">
                <v-text-field v-model="network.mac" :label="$t('MAC Address')" variant="outlined" density="compact" hide-details placeholder="XX:XX:XX:XX:XX:XX" />
              </v-col>
            </v-row>
          </v-card>
        </div>
        <v-divider class="my-4" />

        <!-- Graphics Configuration -->
        <div class="mb-4">
          <span class="text-title-medium font-weight-bold">{{ $t('graphics') }}</span>
          <v-card class="pa-3" variant="outlined">
            <v-row density="comfortable">
              <v-col cols="12" md="3">
                <v-select v-model="editedVm.graphics.type" :items="vmCapabilities.graphicsTypes" :label="$t('type')" variant="outlined" density="compact" hide-details />
              </v-col>
              <v-col cols="12" md="3">
                <v-select v-model="editedVm.graphics.keymap" :items="vmCapabilities.vncKeymaps" :label="$t('keymap')" variant="outlined" density="compact" hide-details />
              </v-col>
              <v-col cols="12" md="3">
                <v-text-field v-model="editedVm.graphics.port" :label="$t('port')" variant="outlined" density="compact" hide-details placeholder="auto if empty" />
              </v-col>
              <v-col cols="12" md="3">
                <v-text-field v-model="editedVm.graphics.listen" :label="$t('listen')" variant="outlined" density="compact" hide-details placeholder="0.0.0.0" />
              </v-col>
            </v-row>
          </v-card>
        </div>
        <v-divider class="my-4" />

        <!-- Host Devices Configuration -->
        <div class="mb-4">
          <v-row>
            <v-col cols="12" class="d-flex align-center justify-space-between">
              <span class="text-title-medium font-weight-bold">{{ $t('host devices') }}</span>
              <v-btn variant="text" size="small" color="green" class="ma-1 pa-0 float-right" style="min-width: 0; color: green" @click="addHostDeviceEdit" title="Add" aria-label="add">
                <v-icon size="18" class="mr-1">mdi-plus</v-icon>
                {{ $t('add') }}
              </v-btn>
            </v-col>
          </v-row>
          <v-card v-for="(hostdevice, index) in editedVm.hostdevices" :key="index" class="mb-3 pa-3" variant="outlined">
            <div class="d-flex align-items-center mb-2">
              <span class="text-subtitle-2">{{ $t('Host Device') }} {{ index + 1 }}</span>
              <v-spacer />
              <v-btn size="x-small" icon="mdi-delete" variant="text" color="error" @click="removeHostDeviceEdit(index)" />
            </div>
            <v-row density="comfortable">
              <v-col cols="12">
                <v-select
                  v-model="hostdevice.address"
                  :items="Object.entries(pcieDevices).map(([value, text]) => ({ value, title: `${value} - ${text}` }))"
                  :label="$t('PCI Address')"
                  variant="outlined"
                  density="compact"
                  hide-details
                  placeholder="0000:01:00.0"
                />
              </v-col>
            </v-row>
          </v-card>
        </div>
        <v-divider class="my-4" />

        <!-- USB Devices Configuration -->
        <div class="mb-4">
          <v-row>
            <v-col cols="12" class="d-flex align-center justify-space-between">
              <span class="text-title-medium font-weight-bold">{{ $t('usb devices') }}</span>
              <v-btn variant="text" size="small" color="green" class="ma-1 pa-0 float-right" style="min-width: 0; color: green" @click="addUsbDeviceEdit" title="Add" aria-label="add">
                <v-icon size="18" class="mr-1">mdi-plus</v-icon>
                {{ $t('add') }}
              </v-btn>
            </v-col>
          </v-row>
          <v-card v-for="(usbdevice, index) in editedVm.usbdevices" :key="index" class="mb-3 pa-3" variant="outlined">
            <div class="d-flex align-items-center mb-2">
              <span class="text-subtitle-2">{{ $t('USB Device') }} {{ index + 1 }}</span>
              <v-spacer />
              <v-btn size="x-small" icon="mdi-delete" variant="text" color="error" @click="removeUsbDeviceEdit(index)" />
            </div>
            <v-row density="comfortable">
              <v-col cols="12">
                <v-select
                  v-model="usbdevice.device"
                  :items="Object.entries(usbDevices).map(([value, text]) => ({ value, title: `${value} - ${text}` }))"
                  :label="$t('USB Device')"
                  variant="outlined"
                  density="compact"
                  hide-details
                  placeholder="1234:5678"
                />
              </v-col>
            </v-row>
          </v-card>
        </div>
      </v-card-text>
      <v-divider />
      <v-card-actions style="flex-shrink: 0">
        <v-btn color="onPrimary" @click="editVmDialog = false">{{ $t('cancel') }}</v-btn>
        <v-btn color="onPrimary" @click="editVM()">{{ $t('save') }}</v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>

  <!-- Edit XML Dialog -->
  <v-dialog v-model="editXmlDialog" max-width="1500">
    <v-card class="pa-0">
      <v-card-title>{{ $t('edit xml') }} {{ $t('for') }} {{ editXmlVmData.name }}</v-card-title>
      <v-card-text style="overflow: auto; max-height: 70vh">
        <xmlEditor v-model="editXmlVmData.xml" />
      </v-card-text>
      <v-divider />
      <v-card-actions style="flex-shrink: 0">
        <v-btn @click="editXmlDialog = false">{{ $t('cancel') }}</v-btn>
        <v-btn color="onPrimary" @click="changeXml()">{{ $t('save') }}</v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>

  <!-- Delete VM Dialog -->
  <v-dialog v-model="deleteVmDialog" max-width="500">
    <v-card class="pa-0">
      <v-card-title>{{ $t('delete vm') }}</v-card-title>
      <v-card-text style="overflow: auto; max-height: 70vh">
        <p class="mb-4">
          {{ $t('Are you sure you want to delete') }}
          <strong>{{ deleteVmData.name }}</strong>
          ?
        </p>
        <v-checkbox v-model="deleteVmData.removeDisks" :label="$t('Remove disks')" hide-details density="compact" />
        <v-checkbox v-model="deleteVmData.removeNvram" :label="$t('Remove NVRAM')" hide-details density="compact" />
      </v-card-text>
      <v-divider />
      <v-card-actions style="flex-shrink: 0">
        <v-btn @click="deleteVmDialog = false">{{ $t('cancel') }}</v-btn>
        <v-btn color="error" @click="deleteVM()">{{ $t('delete') }}</v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>

  <!-- VM Info Dialog -->
  <v-dialog v-model="infoDialog" max-width="700">
    <v-card class="pa-0" :title="infoDialogData.name">
      <template #prepend>
        <v-img :src="getVmIconSrc(infoDialogData)" alt="vm icon" width="40" height="40" class="rounded">
          <template #error>
            <v-sheet class="d-flex align-center justify-center" height="100%" width="100%">
              <v-icon color="grey-darken-1">mdi-image-off</v-icon>
            </v-sheet>
          </template>
        </v-img>
      </template>
      <v-card-text style="overflow: auto; max-height: 70vh">
        <v-skeleton-loader v-if="infoDialogLoading" />
        <template v-else>
          <h3 class="text-h6">{{ $t('general') }}</h3>
          <v-table density="compact" class="mb-4">
            <tbody>
              <tr>
                <td class="font-weight-medium" style="width: 150px">UUID</td>
                <td>{{ infoDialogData.uuid }}</td>
              </tr>
              <tr>
                <td class="font-weight-medium">{{ $t('memory') }}</td>
                <td>{{ infoDialogData.memoryHuman }}</td>
              </tr>
              <tr>
                <td class="font-weight-medium">{{ $t('cores') }}</td>
                <td>{{ infoDialogData.cpus }}</td>
              </tr>
              <tr v-if="infoDialogData.cpuPins?.length">
                <td class="font-weight-medium">{{ $t('pinned cores') }}</td>
                <td>{{ infoDialogData.cpuPins?.join(', ') }}</td>
              </tr>
              <tr>
                <td class="font-weight-medium">{{ $t('platform') }}</td>
                <td>{{ infoDialogData.platform }}</td>
              </tr>
              <tr>
                <td class="font-weight-medium">{{ $t('bios') }}</td>
                <td>{{ infoDialogData.bios }}</td>
              </tr>
            </tbody>
          </v-table>
          <template v-if="infoDialogData.disks?.length">
            <h3 class="text-h6">{{ $t('disks') }}</h3>
            <v-table density="compact" class="mb-4">
              <thead>
                <tr>
                  <th>{{ $t('source') }}</th>
                  <th>{{ $t('format') }}</th>
                  <th>{{ $t('bus') }}</th>
                  <th>{{ $t('target') }}</th>
                  <th>{{ $t('boot order') }}</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="(disk, i) in infoDialogData.disks" :key="i">
                  <td class="text-caption">{{ disk.source }}</td>
                  <td>{{ disk.format }}</td>
                  <td>{{ disk.bus }}</td>
                  <td>{{ disk.target }}</td>
                  <td>{{ disk.boot_order || '-' }}</td>
                </tr>
              </tbody>
            </v-table>
          </template>
          <template v-if="infoDialogData.cdroms?.length">
            <h3 class="text-h6">{{ $t('CD-ROM') }}</h3>
            <v-table density="compact" class="mb-4">
              <thead>
                <tr>
                  <th>{{ $t('source') }}</th>
                  <th>{{ $t('bus') }}</th>
                  <th>{{ $t('boot order') }}</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="(cdrom, i) in infoDialogData.cdroms" :key="i">
                  <td class="text-caption">{{ cdrom.source }}</td>
                  <td>{{ cdrom.bus }}</td>
                  <td>{{ cdrom.boot_order || '-' }}</td>
                </tr>
              </tbody>
            </v-table>
          </template>
          <template v-if="infoDialogData.networks?.length">
            <h3 class="text-h6">{{ $t('network adapter') }}</h3>
            <v-table density="compact" class="mb-4">
              <thead>
                <tr>
                  <th>{{ $t('type') }}</th>
                  <th>{{ $t('source') }}</th>
                  <th>{{ $t('model') }}</th>
                  <th>{{ $t('MAC Address') }}</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="(net, i) in infoDialogData.networks" :key="i">
                  <td>{{ net.type }}</td>
                  <td>{{ net.source }}</td>
                  <td>{{ net.model }}</td>
                  <td>{{ net.mac }}</td>
                </tr>
              </tbody>
            </v-table>
          </template>
          <template v-if="infoDialogData.graphics">
            <h3 class="text-h6">{{ $t('graphics') }}</h3>
            <v-table density="compact" class="mb-4">
              <tbody>
                <tr>
                  <td class="font-weight-medium" style="width: 150px">{{ $t('type') }}</td>
                  <td>{{ infoDialogData.graphics.type }}</td>
                </tr>
                <tr>
                  <td class="font-weight-medium">{{ $t('port') }}</td>
                  <td>{{ infoDialogData.graphics.port || 'auto' }}</td>
                </tr>
                <tr>
                  <td class="font-weight-medium">{{ $t('listen') }}</td>
                  <td>{{ infoDialogData.graphics.listen }}</td>
                </tr>
              </tbody>
            </v-table>
          </template>
          <template v-if="infoDialogData.pciDevices?.length">
            <h3 class="text-h6">{{ $t('Host Devices') }}</h3>
            <v-table density="compact" class="mb-4">
              <thead>
                <tr>
                  <th>{{ $t('address') }}</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="(pci, i) in infoDialogData.pciDevices" :key="i">
                  <td>{{ pci.address }}</td>
                </tr>
              </tbody>
            </v-table>
          </template>
          <template v-if="infoDialogData.usbDevices?.length">
            <h3 class="text-h6">{{ $t('USB Devices') }}</h3>
            <v-table density="compact" class="mb-4">
              <thead>
                <tr>
                  <th>{{ $t('vendor') }}</th>
                  <th>{{ $t('product') }}</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="(usb, i) in infoDialogData.usbDevices" :key="i">
                  <td>{{ usb.vendor }}</td>
                  <td>{{ usb.product }}</td>
                </tr>
              </tbody>
            </v-table>
          </template>
        </template>
      </v-card-text>
      <v-divider />
      <v-card-actions style="flex-shrink: 0">
        <v-btn @click="infoDialog = false">{{ $t('close') }}</v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>

  <!-- File System Navigator Dialog for Disks -->
  <fsNavigatorDialog
    v-model="fsDialogDisk"
    :initial-path="fsDialogInitialPath"
    :roots="fsDialogInitialPath != '' ? fsDialogInitialPath : ''"
    :selectType="'all'"
    :title="$t('select disk file')"
    @selected="handleFsSelected"
  />

  <!-- File System Navigator Dialog for CD-ROMs -->
  <fsNavigatorDialog
    v-model="fsDialogCdRom"
    :initial-path="fsDialogInitialPath"
    :roots="fsDialogInitialPath != '' ? fsDialogInitialPath : ''"
    :selectType="'all'"
    :title="$t('select ISO file')"
    @selected="handleFsSelected"
  />

  <!-- Floating Action Button with Menu -->
  <v-menu location="top">
    <template v-slot:activator="{ props }">
      <v-fab v-bind="props" color="primary" style="position: fixed; bottom: 32px; right: 32px; z-index: 1000" size="large" icon>
        <v-icon color="onPrimary">mdi-dots-vertical</v-icon>
      </v-fab>
    </template>
    <v-list>
      <v-list-item @click="openCreateVmDialog()">
        <template v-slot:prepend>
          <v-icon>mdi-plus</v-icon>
        </template>
        <v-list-item-title>{{ $t('create vm') }}</v-list-item-title>
      </v-list-item>
    </v-list>
  </v-menu>
</template>

<script setup>
import { ref, onMounted, onUnmounted, computed, watch } from 'vue';
import { showSnackbarError, showSnackbarSuccess } from '@/composables/snackbar';
import { useI18n } from 'vue-i18n';
import { useOverlay } from '@/composables/useOverlay';
import { useApi } from '@/composables/useApi';
import { io } from 'socket.io-client';
import fsNavigatorDialog from '@/components/fsNavigatorDialog.vue';
import xmlEditor from '@/components/xmlEditor.vue';
import PullToRefresh from '@/components/pullToRefresh.vue';
import VmActions from '@/components/actions/vmActions.vue';
import { useDisplay } from 'vuetify';
import { useRouter } from 'vue-router';

const emit = defineEmits(['refresh-drawer', 'refresh-notifications-badge']);
const vms = ref([]);
const vmUsage = ref([]);
const { overlay } = useOverlay();
const { call } = useApi();
const { t } = useI18n();
const { mdAndDown } = useDisplay();
const vmsloading = ref(true);
const searchTerm = ref('');
const filteredVms = computed(() => {
  const term = (searchTerm.value || '').trim().toLowerCase();
  if (!term) return vms.value;
  return vms.value.filter((vm) => vm.name && vm.name.toLowerCase().includes(term));
});
const outerCardMobileStyle = { marginBottom: '80px', background: 'transparent', border: 'none', boxShadow: 'none' };

const clampPercent = (value) => {
  const num = Number(value);
  if (!Number.isFinite(num)) return 0;
  return Math.max(0, Math.min(100, num));
};

const cpuPercent = (vm) => {
  if (vm.state !== 'running' || !vm.cpu || !vm.cpu.usage) return 0;
  return clampPercent(vm.cpu.usage);
};

const cpuText = (vm) => {
  if (vm.state !== 'running') return '-';
  return `${vm.cpu?.usage ?? '-'}${vm.cpu?.unit ?? ''}`;
};

const memoryPercent = (vm) => {
  if (vm.state !== 'running' || !vm.memory) return 0;
  const m = vm.memory;
  if (typeof m.percent === 'number') return clampPercent(m.percent);
  const limit = m.limit || m.total;
  if (typeof m.usage === 'number' && typeof limit === 'number' && limit > 0) return clampPercent((m.usage / limit) * 100);
  return 0;
};

const memoryText = (vm) => {
  if (vm.state !== 'running') return '-';
  return vm.memory && vm.memory.formatted ? vm.memory.formatted : '-';
};

const usageColor = (percent) => {
  if (percent >= 90) return 'error';
  if (percent >= 70) return 'warning';
  return 'primary';
};

const isConnected = ref(false);
const error = ref(null);
const router = useRouter();
const vmCapabilities = ref({
  vdisk_directory: '',
  qemuPath: '',
  libvirtPath: '',
  biosTypes: [],
  biosFiles: {},
  diskBuses: [],
  diskFormats: [],
  networkTypes: [],
  networkModels: [],
  graphicsTypes: [],
  machines: [],
  networks: {
    bridges: [],
    interfaces: [],
    libvirtNetworks: [],
  },
  virtioIsos: [],
});
const createVmDialog = ref(false);
const editVmDialog = ref(false);
const editXmlDialog = ref(false);
const editXmlVmData = ref({
  name: '',
  xml: '',
});
const deleteVmDialog = ref(false);
const deleteVmData = ref({
  name: '',
  removeDisks: false,
  removeNvram: false,
});
const infoDialog = ref(false);
const infoDialogLoading = ref(false);
const infoDialogData = ref({});
const fsDialogDisk = ref(false);
const fsDialogCdRom = ref(false);
const fsDialogCallback = ref(null);
const fsDialogInitialPath = ref('/');
const newVm = ref({
  name: '',
  icon: '',
  memorySize: 2,
  hughepages: false,
  machineTypeArchitecture: 'q35',
  machineType: 'q35',
  biosType: 'ovmf',
  selectedCores: [],
  disks: [],
  cdroms: [],
  networks: [],
  graphics: {
    type: 'vnc',
    port: null,
    listen: '0.0.0.0',
    vncKeymap: null,
  },
  hostdevices: [],
  usbdevices: [],
});
const editedVm = ref({
  name: '',
  icon: '',
  memorySize: 2,
  hugepages: false,
  machineTypeArchitecture: 'q35',
  machineType: 'q35',
  biosType: 'ovmf',
  selectedCores: [],
  disks: [],
  cdroms: [],
  networks: [],
  graphics: {
    type: 'vnc',
    port: null,
    listen: '0.0.0.0',
    keymap: 'en-us',
  },
  hostdevices: [],
  usbdevices: [],
  virtioIso: null,
});
const systemInfo = ref({
  os: {},
  cpu: {},
  memory: {},
  disks: [],
  network: [],
  processes: {},
});
const pcieDevices = ref({});
const usbDevices = ref({});
const availableSystemMemory = ref(0);
const cpu = ref({});
const vmSettings = ref({});

let socket = null;

onMounted(() => {
  getVMs();
  getVmUsage();
  getLoadWS();
  getSystemInfo();
  getVmCapabilities();
  getPCIeDevices();
  getUSBDevices();
  getVMService();
});

onUnmounted(() => {
  if (socket) {
    socket.disconnect();
    socket = null;
  }
});

const getVMs = async () => {
  try {
    const result = await call('/api/v1/vm/machines', {
      errorLabel: t('Could not fetch VMs'),
      showOverlay: false,
    });
    vms.value = result;
  } catch (e) {
  } finally {
    vmsloading.value = false;
  }
};

const getVmUsage = async () => {
  try {
    const result = await call('/api/v1/vm/machines/usage', {
      errorLabel: t('Could not fetch VM usage'),
      showOverlay: false,
    });
    vmUsage.value = result;
  } catch (e) {
  }
};

const getVmUsageByName = (name) => {
  return vmUsage.value.find((u) => u.name === name);
};

watch(
  vmUsage,
  (newUsage) => {
    if (!newUsage || !vms.value) return;

    vms.value.forEach((vm) => {
      const usage = getVmUsageByName(vm.name);
      if (usage) {
        vm.cpu = usage.cpu;
        vm.memory = usage.memory;
        vm.state = usage.state;
      }
    });
  },
  { deep: true },
);

const actionHandlers = {
  start: (vm) => startVM(vm.name),
  'start-vnc': (vm) => startVM(vm.name).then(() => openVnc(vm.name)),
  vnc: (vm) => openVnc(vm.name),
  stop: (vm) => stopVM(vm.name),
  kill: (vm) => killVM(vm.name),
  restart: (vm) => restartVM(vm.name),
  reset: (vm) => resetVM(vm.name),
  edit: (vm) => openEditVmDialog(vm.name),
  xml: (vm) => openEditXmlDialog(vm.name),
  delete: (vm) => openDeleteVmDialog(vm.name),
};

const getVmIconSrc = (vms) => {
  if (vms.customIcon) {
    return `/vm_custom/${vms.name}.png`;
  } else {
    return `/os_icons/${vms.icon}.png`;
  }
};

const getLoadWS = () => {
  const authToken = localStorage.getItem('authToken');
  if (!authToken) {
    error.value = 'No auth token found';
    return;
  }

  const wsUrl = __WS_BASE_URL__ || '';
  socket = io(wsUrl ? `${wsUrl}/vm` : '/vm', {
    path: '/api/v1/socket.io/',
    transports: ['websocket'],
    upgrade: false,
  });

  socket.on('connect', () => {
    isConnected.value = true;
    error.value = null;
    socket.emit('subscribe-vm-usage', { token: authToken });
  });

  socket.on('connect_error', (err) => {
    error.value = `Connection error: ${err.message}`;
    isConnected.value = false;
  });
  socket.on('disconnect', () => {
    isConnected.value = false;
  });

  socket.on('vm-usage-update', (data) => {
    vmUsage.value = data.vms;
  });
  socket.on('error', (err) => {
    error.value = `Socket error: ${err}`;
  });
};

const openVnc = async (vmName) => {
  try {
    const result = await call('/api/v1/vm/vnc/token', {
      method: 'POST',
      body: { vmName },
      errorLabel: t('vnc connection failed'),
    });

    if (!result) return;

    const { wsPath, token } = result;

    const vm = vms.value.find((v) => v.name === vmName);
    let iconUrl = '';
    if (vm?.customIcon) {
      iconUrl = `/vm_custom/${vmName}.png`;
    } else if (vm?.icon) {
      iconUrl = `/os_icons/${vm.icon}.png`;
    }

    const width = 1280;
    const height = 1024;
    const left = (screen.width - width) / 2;
    const top = (screen.height - height) / 2;
    const host = window.location.hostname;
    const port = window.location.port || (window.location.protocol === 'https:' ? '443' : '80');
    const path = wsPath.substring(1);

    let url = `/novnc/vnc.html?host=${host}&port=${port}&path=${encodeURIComponent(path)}&autoconnect=true&resize=scale&title=${encodeURIComponent(vmName)}`;
    if (iconUrl) {
      url += `&icon=${encodeURIComponent(iconUrl)}`;
    }

    window.open(url, `vnc-${vmName}`, `width=${width},height=${height},left=${left},top=${top},resizable=yes,scrollbars=no,toolbar=no,menubar=no,location=no,status=no`);
  } catch (err) {
  }
};

const stopVM = async (name) => {
  try {
    await call(`/api/v1/vm/machines/${name}/stop`, {
      method: 'POST',
      errorLabel: t('VM could not be stopped'),
      successLabel: t('VM shutdown initiated'),
    });
    getVMs();
  } catch (e) {
  }
};

const startVM = async (name) => {
  try {
    await call(`/api/v1/vm/machines/${name}/start`, {
      method: 'POST',
      errorLabel: t('VM could not be started'),
      successLabel: t('VM started successfully'),
    });
    getVMs();
  } catch (e) {
  }
};

const killVM = async (name) => {
  try {
    await call(`/api/v1/vm/machines/${name}/kill`, {
      method: 'POST',
      errorLabel: t('VM could not be killed'),
      successLabel: t('VM killed successfully'),
    });
    getVMs();
  } catch (e) {
  }
};

const resetVM = async (name) => {
  try {
    await call(`/api/v1/vm/machines/${name}/reset`, {
      method: 'POST',
      errorLabel: t('VM could not be reset'),
      successLabel: t('VM reset successfully'),
    });
    getVMs();
  } catch (e) {
  }
};

const restartVM = async (name) => {
  try {
    await call(`/api/v1/vm/machines/${name}/restart`, {
      method: 'POST',
      errorLabel: t('VM could not be restarted'),
      successLabel: t('VM restarted successfully'),
    });
    getVMs();
  } catch (e) {
  }
};

const openEditXmlDialog = async (name) => {
  try {
    const data = await call(`/api/v1/vm/machines/${name}/xml`, {
      errorLabel: t('Could not fetch XML'),
    });
    editXmlVmData.value.xml = data.xml;
    editXmlVmData.value.name = name;
    editXmlDialog.value = true;
  } catch (e) {
  }
};

const changeXml = async () => {
  try {
    await call(`/api/v1/vm/xml/validate`, {
      method: 'POST',
      body: { xml: editXmlVmData.value.xml },
      errorLabel: t('XML could not be validated'),
      successLabel: t('XML validated successfully'),
    });

    const payload = {
      name: editXmlVmData.value.name,
      xml: editXmlVmData.value.xml,
    };
    
    await call(`/api/v1/vm/machines/${editXmlVmData.value.name}/xml`, {
      method: 'PUT',
      body: payload,
      errorLabel: t('XML could not be changed'),
      successLabel: t('XML changed successfully'),
    });

    getVMs();
    editXmlDialog.value = false;
  } catch (e) {
  }
};

const openInfoDialog = async (name) => {
  infoDialogData.value = { name };
  infoDialogLoading.value = true;
  infoDialog.value = true;

  try {
    const data = await call(`/api/v1/vm/machines/${name}/config`, {
      errorLabel: t('Could not fetch VM config'),
    });
    infoDialogData.value = data;
  } catch (e) {
    infoDialog.value = false;
  } finally {
    infoDialogLoading.value = false;
  }
};

const openDeleteVmDialog = (name) => {
  deleteVmData.value = {
    name: name,
    removeDisks: false,
    removeNvram: false,
  };
  deleteVmDialog.value = true;
};

const deleteVM = async () => {
  try {
    const baseUrl = __API_BASE_URL__ || window.location.origin;
    const url = new URL(`/api/v1/vm/machines/${deleteVmData.value.name}`, baseUrl);
    if (deleteVmData.value.removeDisks) {
      url.searchParams.set('removeDisks', 'true');
    }
    if (deleteVmData.value.removeNvram) {
      url.searchParams.set('removeNvram', 'true');
    }

    await call(url.pathname + url.search, {
      method: 'DELETE',
      errorLabel: t('VM could not be deleted'),
      successLabel: t('VM deleted successfully'),
    });

    getVMs();
    deleteVmDialog.value = false;
  } catch (e) {
  }
};

const switchAutostart = async (vm) => {
  try {
    await call(`/api/v1/vm/machines/${vm.name}/autostart`, {
      method: 'PUT',
      body: { enabled: vm.autostart },
      errorLabel: t('could not switch autostart'),
      successLabel: t('autostart setting updated'),
    });
    getVMs();
  } catch (e) {
  }
};

const calculateVMSize = async (vm) => {
  try {
    vm.calculating_storage = true;
    const result = await call(`/api/v1/vm/machines/${vm.name}/calc`, {
      errorLabel: t('error calculating directory size'),
      successLabel: t('directory size calculated'),
    });
    vm.storage_size_human = result.total_size_human;
  } catch (e) {
  } finally {
    vm.calculating_storage = false;
  }
};

const getSystemInfo = async () => {
  try {
    const data = await call('/api/v1/system/load', {
      errorLabel: t('Could not fetch memory info'),
      showOverlay: false,
    });
    systemInfo.value = data;
    availableSystemMemory.value = Math.floor(data.memory.total / (1024 * 1024 * 1024));
    cpu.value = data.cpu;
  } catch (e) {
  }
};

const getPCIeDevices = async () => {
  try {
    const pcieDevicesRaw = await call('/api/v1/system/devices/pci', {
      errorLabel: t('Could not fetch PCIe devices'),
      showOverlay: false,
    });
    pcieDevices.value = pcieDevicesRaw.reduce((reduced, dev) => {
      const fullAddress = dev.slot.includes(':') && dev.slot.split(':')[0].length === 2 ? `0000:${dev.slot}` : dev.slot;
      reduced[fullAddress] = `${dev.class} ${dev.name} (${dev.vendor})`;
      return reduced;
    }, {});
  } catch (e) {
  }
};

const getUSBDevices = async () => {
  try {
    const usbDevicesRaw = await call('/api/v1/system/devices/usb', {
      errorLabel: t('Could not fetch USB devices'),
      showOverlay: false,
    });
    usbDevices.value = usbDevicesRaw.reduce((reduced, dev) => {
      const key = `${dev.vendor_id}:${dev.product_id}`;
      reduced[key] = dev.description;
      return reduced;
    }, {});
  } catch (e) {
  }
};

const getVmCapabilities = async () => {
  try {
    const data = await call('/api/v1/vm/capabilities', {
      errorLabel: t('Could not fetch VM capabilities'),
      showOverlay: false,
    });
    vmCapabilities.value = data;
  } catch (e) {
  }
};

const availableMachineTypeArchitectures = computed(() => {
  const categories = new Set();

  if (vmCapabilities.value?.machines) {
    vmCapabilities.value.machines.forEach((mt) => {
      if (mt.name.includes('i440fx')) {
        categories.add('i440fx');
      } else if (mt.name.includes('q35')) {
        categories.add('q35');
      }
    });
  }

  return Array.from(categories).sort();
});

const i440fxVersions = computed(() => {
  if (!vmCapabilities.value?.machines) return [];

  return vmCapabilities.value.machines
    .filter((mt) => mt.name.includes('i440fx')) // && !mt.description.includes('deprecated')
    .map((mt) => ({
      value: mt.name,
      title: mt.name === 'i440fx' ? `${mt.name} (default)` : mt.name,
      description: mt.description,
      isDefault: mt.description.includes('(default)'),
      isAlias: mt.description.includes('(alias'),
    }))
    .sort((a, b) => {
      if (a.isAlias) return -1;
      if (b.isAlias) return 1;
      if (a.isDefault) return -1;
      if (b.isDefault) return 1;
      const versionA = a.value.match(/(\d+)\.(\d+)/);
      const versionB = b.value.match(/(\d+)\.(\d+)/);
      if (versionA && versionB) {
        const majorDiff = parseInt(versionB[1]) - parseInt(versionA[1]);
        if (majorDiff !== 0) return majorDiff;
        return parseInt(versionB[2]) - parseInt(versionA[2]);
      }
      return b.value.localeCompare(a.value);
    });
});

const q35Versions = computed(() => {
  if (!vmCapabilities.value?.machines) return [];

  return vmCapabilities.value.machines
    .filter((mt) => mt.name.includes('q35')) // && !mt.description.includes('deprecated')
    .map((mt) => ({
      value: mt.name,
      title: mt.name === 'q35' ? `${mt.name} (default)` : mt.name,
      description: mt.description,
      isDefault: mt.description.includes('(default)'),
      isAlias: mt.description.includes('(alias'),
    }))
    .sort((a, b) => {
      if (a.isAlias) return -1;
      if (b.isAlias) return 1;
      if (a.isDefault) return -1;
      if (b.isDefault) return 1;
      const versionA = a.value.match(/(\d+)\.(\d+)/);
      const versionB = b.value.match(/(\d+)\.(\d+)/);
      if (versionA && versionB) {
        const majorDiff = parseInt(versionB[1]) - parseInt(versionA[1]);
        if (majorDiff !== 0) return majorDiff;
        return parseInt(versionB[2]) - parseInt(versionA[2]);
      }
      return b.value.localeCompare(a.value);
    });
});

const selectedMachineTypeVersions = computed(() => {
  if (newVm.value.machineTypeArchitecture === 'i440fx') {
    return i440fxVersions.value;
  } else if (newVm.value.machineTypeArchitecture === 'q35') {
    return q35Versions.value;
  }
  return [];
});

watch(
  () => newVm.value.machineTypeArchitecture,
  () => {
    const versions = selectedMachineTypeVersions.value;
    if (versions.length) {
      newVm.value.machineType = versions[0].value;
    }
  },
);

watch(
  () => editedVm.value.machineTypeArchitecture,
  () => {
    const versions = selectedMachineTypeVersions.value;
    if (versions.length) {
      editedVm.value.machineType = versions[0].value;
    }
  },
);

const virtioIsoOptions = computed(() => {
  if (!vmCapabilities.value?.virtioIsos) return [];
  return vmCapabilities.value.virtioIsos.map((iso) => ({
    title: `VirtIO ${iso.version}`,
    value: iso.path,
  }));
});

const openCreateVmDialog = async () => {
  if (!(cpu.value.cores || []).length) {
    await getSystemInfo();
  }

  newVm.value = {
    name: '',
    icon: '',
    memorySize: 2,
    machineTypeArchitecture: 'q35',
    machineType: 'q35',
    biosType: 'ovmf',
    selectedCores: firstCores(recommendedCoreCount()),
    disks: [],
    cdroms: [],
    networks: [],
    graphics: {
      type: 'vnc',
      port: null,
      listen: '0.0.0.0',
      keymap: 'en-us',
    },
    hostdevices: [],
    usbdevices: [],
  };

  createVmDialog.value = true;
};
const openEditVmDialog = async (name) => {
  try {
    const data = await call(`/api/v1/vm/machines/${name}/config`, {
      errorLabel: t('Could not fetch VM config'),
    });

    let memorySize = 1;
    if (data.memoryHuman) {
      const match = data.memoryHuman.match(/^(\d+)/);
      if (match) memorySize = parseInt(match[1]);
    }

    const platform = data.platform || 'q35';
    let machineTypeArchitecture = 'q35';
    if (platform.includes('i440fx')) machineTypeArchitecture = 'i440fx';

    editedVm.value = {
      name: data.name,
      icon: data.icon || '',
      memorySize,
      machineTypeArchitecture,
      machineType: platform,
      biosType: data.bios || 'ovmf',
      selectedCores: data.cpuPins?.length ? data.cpuPins : firstCores(data.cpus || 1),
      disks: (data.disks || []).map((d) => ({
        type: 'file',
        source: d.source || '',
        size: d.size || '',
        format: d.format || 'qcow2',
        bus: d.bus || 'virtio',
        boot_order: d.boot_order || 0,
      })),
      cdroms: (data.cdroms || []).map((c) => ({
        source: c.source || '',
        bus: c.bus || 'sata',
        boot_order: c.boot_order || 0,
      })),
      networks: (data.networks || []).map((n) => ({
        type: n.type || 'bridge',
        source: n.source || '',
        model: n.model || 'virtio',
        mac: n.mac || '',
      })),
      graphics: {
        type: data.graphics?.type || 'vnc',
        port: data.graphics?.port || null,
        listen: data.graphics?.listen || '0.0.0.0',
        keymap: data.graphics?.keymap || 'en-us',
      },
      hostdevices: (data.pciDevices || []).map((p) => ({ address: p.address })),
      usbdevices: (data.usbDevices || []).map((u) => ({ device: `${u.vendor}:${u.product}` })),
      virtioIso: null,
      hugepages: data.hugepages || false,
    };

    editVmDialog.value = true;
  } catch (e) {
  }
};

const recalculateBootOrder = () => {
  const allBootableDevices = [...newVm.value.disks.map((d) => ({ item: d, type: 'disk' })), ...newVm.value.cdroms.map((c) => ({ item: c, type: 'cdrom' }))];

  allBootableDevices
    .sort((a, b) => (a.item.boot_order || 999) - (b.item.boot_order || 999))
    .forEach((device, index) => {
      device.item.boot_order = index + 1;
    });
};

const coreSelectionOrder = () => {
  const cores = cpu.value.cores || [];
  const physicalCores = cores.filter((c) => c.isPhysical).sort((a, b) => a.number - b.number);
  if (!physicalCores.length) {
    return cores.map((c) => c.number).sort((a, b) => a - b);
  }
  return physicalCores.flatMap((core) => [
    core.number,
    ...cores
      .filter((c) => c.isHyperThreaded && c.physicalCoreNumber === core.number)
      .map((c) => c.number)
      .sort((a, b) => a - b),
  ]);
};

const firstCores = (count) => coreSelectionOrder().slice(0, count);

const recommendedCoreCount = () => {
  const cores = cpu.value.cores || [];
  const physicalCores = cores.filter((c) => c.isPhysical).length || cores.length;
  if (physicalCores >= 8) return 4;
  if (physicalCores >= 2) return 2;
  return 1;
};

const selectFirstNCores = (count) => {
  newVm.value.selectedCores = firstCores(count);
};

const selectFirstNCoresEdit = (count) => {
  editedVm.value.selectedCores = firstCores(count);
};

const addDisk = () => {
  const totalDevices = newVm.value.disks.length + newVm.value.cdroms.length;
  const diskIndex = newVm.value.disks.length;
  const format = 'qcow2';
  const vdiskDir = vmCapabilities.value.vdisk_directory || '/';
  const vmName = newVm.value.name || 'unnamed';
  const source = `${vdiskDir}/${vmName}/vdisk${diskIndex + 1}.${format}`;

  newVm.value.disks.push({
    type: 'file',
    source: source,
    size: '',
    format: format,
    boot_order: totalDevices + 1,
  });
};

const removeDisk = (index) => {
  newVm.value.disks.splice(index, 1);
  recalculateBootOrder();
};

const addCdrom = () => {
  const totalDevices = newVm.value.disks.length + newVm.value.cdroms.length;
  newVm.value.cdroms.push({
    bus: 'sata',
    source: '',
    size: '',
    format: 'raw',
    boot_order: totalDevices + 1,
  });
};

const removeCdrom = (index) => {
  newVm.value.cdroms.splice(index, 1);
  recalculateBootOrder();
};

const addNetwork = () => {
  newVm.value.networks.push({
    type: 'bridge',
    source: '',
    model: 'virtio',
    mac: '',
  });
};

const removeNetwork = (index) => {
  newVm.value.networks.splice(index, 1);
};

const addHostDevice = () => {
  newVm.value.hostdevices.push({
    address: '',
  });
};

const removeHostDevice = (index) => {
  newVm.value.hostdevices.splice(index, 1);
};

const openFsDialog = (cb, mntPoint = '/') => {
  fsDialogCallback.value = cb;
  fsDialogInitialPath.value = mntPoint;
};

const handleFsSelected = (item) => {
  if (typeof fsDialogCallback.value === 'function') {
    fsDialogCallback.value(item);
  }
  fsDialogCallback.value = null;
  fsDialogDisk.value = false;
  fsDialogCdRom.value = false;
};

const addUsbDevice = () => {
  newVm.value.usbdevices.push({
    device: '',
  });
};

const removeUsbDevice = (index) => {
  newVm.value.usbdevices.splice(index, 1);
};

const recalculateBootOrderEdit = () => {
  const allBootableDevices = [...editedVm.value.disks.map((d) => ({ item: d, type: 'disk' })), ...editedVm.value.cdroms.map((c) => ({ item: c, type: 'cdrom' }))];

  allBootableDevices
    .sort((a, b) => (a.item.boot_order || 999) - (b.item.boot_order || 999))
    .forEach((device, index) => {
      device.item.boot_order = index + 1;
    });
};

const addDiskEdit = () => {
  const totalDevices = editedVm.value.disks.length + editedVm.value.cdroms.length;
  const diskIndex = editedVm.value.disks.length;
  const format = 'qcow2';
  const vdiskDir = vmCapabilities.value.vdisk_directory || '/';
  const vmName = editedVm.value.name || 'unnamed';
  const source = `${vdiskDir}/${vmName}/vdisk${diskIndex + 1}.${format}`;

  editedVm.value.disks.push({
    type: 'file',
    source: source,
    size: '',
    format: format,
    boot_order: totalDevices + 1,
  });
};

const removeDiskEdit = (index) => {
  editedVm.value.disks.splice(index, 1);
  recalculateBootOrderEdit();
};

const addCdromEdit = () => {
  const totalDevices = editedVm.value.disks.length + editedVm.value.cdroms.length;
  editedVm.value.cdroms.push({
    bus: 'sata',
    source: '',
    size: '',
    format: 'raw',
    boot_order: totalDevices + 1,
  });
};

const removeCdromEdit = (index) => {
  editedVm.value.cdroms.splice(index, 1);
  recalculateBootOrderEdit();
};

const addNetworkEdit = () => {
  editedVm.value.networks.push({
    type: 'bridge',
    source: '',
    model: 'virtio',
    mac: '',
  });
};

const removeNetworkEdit = (index) => {
  editedVm.value.networks.splice(index, 1);
};

const addHostDeviceEdit = () => {
  editedVm.value.hostdevices.push({
    address: '',
  });
};

const removeHostDeviceEdit = (index) => {
  editedVm.value.hostdevices.splice(index, 1);
};

const addUsbDeviceEdit = () => {
  editedVm.value.usbdevices.push({
    device: '',
  });
};

const removeUsbDeviceEdit = (index) => {
  editedVm.value.usbdevices.splice(index, 1);
};

const createVM = async () => {
  if (!newVm.value.name) {
    showSnackbarError(t('name is required'));
    return;
  }

  if (!newVm.value.machineType) {
    showSnackbarError(t('machine type is required'));
    return;
  }

  if (!newVm.value.biosType) {
    showSnackbarError(t('BIOS type is required'));
    return;
  }

  if (!newVm.value.selectedCores.length) {
    showSnackbarError(t('At least one core is required'));
    return;
  }

  const payload = {
    name: newVm.value.name,
    icon: newVm.value.icon,
    memory: `${newVm.value.memorySize}G`,
    cpus: newVm.value.selectedCores.length,
    cpuPins: newVm.value.selectedCores,
    platform: newVm.value.machineType,
    bios: newVm.value.biosType,
    disks: newVm.value.disks.map((disk) => ({
      type: disk.bus,
      source: disk.source,
      size: disk.size,
      format: disk.format,
      boot_order: parseInt(disk.boot_order) || 0,
    })),
    cdroms: [
      ...newVm.value.cdroms.map((cdrom) => ({
        source: cdrom.source,
        bus: cdrom.bus,
        boot_order: parseInt(cdrom.boot_order) || 0,
      })),
      ...(newVm.value.virtioIso
        ? [
            {
              source: newVm.value.virtioIso,
              bus: 'sata',
              boot_order: 99,
            },
          ]
        : []),
    ],
    networks: newVm.value.networks,
    graphics: newVm.value.graphics,
    hostdevices: newVm.value.hostdevices,
    usbdevices: newVm.value.usbdevices.map((usb) => {
      const [vendor, product] = usb.device.split(':');
      return {
        vendor: `0x${vendor}`,
        product: `0x${product}`,
      };
    }),
  };

  try {
    await call('/api/v1/vm/machines', {
      method: 'POST',
      body: payload,
      errorLabel: t('VM could not be created'),
      successLabel: t('VM created successfully'),
    });
    createVmDialog.value = false;
    await getVMs();
  } catch (e) {
  }
};

const editVM = async () => {
  if (!editedVm.value.name) {
    showSnackbarError(t('name is required'));
    return;
  }

  if (!editedVm.value.machineType) {
    showSnackbarError(t('machine type is required'));
    return;
  }

  if (!editedVm.value.biosType) {
    showSnackbarError(t('BIOS type is required'));
    return;
  }

  if (!editedVm.value.selectedCores.length) {
    showSnackbarError(t('At least one core is required'));
    return;
  }

  const payload = {
    name: editedVm.value.name,
    icon: editedVm.value.icon,
    memory: `${editedVm.value.memorySize}G`,
    cpus: editedVm.value.selectedCores.length,
    cpuPins: editedVm.value.selectedCores,
    platform: editedVm.value.machineType,
    bios: editedVm.value.biosType,
    disks: editedVm.value.disks.map((disk) => ({
      type: disk.bus,
      source: disk.source,
      size: disk.size,
      format: disk.format,
      boot_order: parseInt(disk.boot_order) || 0,
    })),
    cdroms: [
      ...editedVm.value.cdroms.map((cdrom) => ({
        source: cdrom.source,
        bus: cdrom.bus,
        boot_order: parseInt(cdrom.boot_order) || 0,
      })),
      ...(editedVm.value.virtioIso
        ? [
            {
              source: editedVm.value.virtioIso,
              bus: 'sata',
              boot_order: 99,
            },
          ]
        : []),
    ],
    networks: editedVm.value.networks,
    graphics: editedVm.value.graphics,
    hostdevices: editedVm.value.hostdevices,
    hugepages: editedVm.value.hugepages,
    usbdevices: editedVm.value.usbdevices.map((usb) => {
      const [vendor, product] = usb.device.split(':');
      return {
        vendor: `0x${vendor}`,
        product: `0x${product}`,
      };
    }),
  };

  try {
    await call(`/api/v1/vm/machines/${editedVm.value.name}/config`, {
      method: 'PUT',
      body: payload,
      errorLabel: t('VM could not be edited'),
      successLabel: t('VM edited successfully'),
    });
    editVmDialog.value = false;
    await getVMs();
  } catch (e) {
  }
};

const getVMService = async () => {
  try {
    const data = await call('/api/v1/mos/settings/vm', {
      errorLabel: t('vm service could not be loaded'),
    });
    vmSettings.value = data;
  } catch (e) {
  }
};

const downloadVirtioIso = async () => {
  window.open('/mosSettings/vm', '_blank');
};
</script>

<style scoped>
.vm-table {
  --v-table-header-height: 36px;
}
.vm-table td,
.vm-table th {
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
.status-stopped,
.status-shutoff {
  background: rgba(var(--v-theme-on-surface), 0.4);
}
.status-paused,
.status-pmsuspended {
  background: rgb(var(--v-theme-info));
}

.cores-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 4px 6px;
  margin: 4px;
}

.core-row {
  display: flex;
  align-items: center;
  gap: 4px;
  min-width: 0;
}

.core-label {
  width: 56px;
  display: flex;
  align-items: center;
  flex: 0 0 auto;
}

.icon-picker {
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 4px;
  border-radius: 4px;
}

.icon-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 8px;
}

.icon-tile {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 8px;
  border-radius: 8px;
  cursor: pointer;
  transition: background-color 0.2s;
}

.icon-tile:hover {
  background-color: rgba(0, 0, 0, 0.08);
}

.icon-tile-selected {
  background-color: rgba(var(--v-theme-primary), 0.12);
  outline: 2px solid rgb(var(--v-theme-primary));
}

.icon-tile-label {
  margin-top: 4px;
  font-size: 0.7rem;
  text-align: center;
  line-height: 1.2;
  max-width: 80px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.thumb-bottom :deep(.v-slider-thumb__label-container) {
  top: calc(var(--v-slider-thumb-size) - 4px);
  transform: rotate(180deg);
}

.thumb-bottom :deep(.v-slider-thumb__label > div:first-child) {
  transform: rotate(180deg);
}
</style>
