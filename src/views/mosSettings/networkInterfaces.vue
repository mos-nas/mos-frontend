<template>
  <v-container fluid class="d-flex justify-center">
    <v-container style="width: 100%; max-width: 1920px" class="pa-0">
      <v-container fluid class="pt-2 pr-0 pl-0 pb-2">
        <v-row>
          <v-col cols="auto" class="d-flex align-center justify-center" style="height: 40px">
            <v-icon @click="$router.back()" class="mr-2" style="vertical-align: middle">mdi-arrow-left</v-icon>
          </v-col>
          <div class="d-flex align-center ga-3 mb-4" style="height: 40px">
            <div style="width: 4px; height: 32px; border-radius: 2px; background: rgb(var(--v-theme-primary))"></div>
            <h2 class="font-weight-medium ma-0" style="font-weight: 600; line-height: 1.1">{{ $t('network interfaces') }}</h2>
          </div>
        </v-row>
      </v-container>
      <v-skeleton-loader v-if="networkLoading" type="card" :loading="networkLoading" class="mb-4" style="margin-bottom: 20px" />
      <v-container v-else fluid class="pa-0" style="margin-bottom: 80px">
        <v-card v-for="(iface, idx) in settingsNetwork.interfaces" :key="idx" class="mb-6 pa-0">
          <v-card-title class="d-flex align-center py-3 pb-1" style="position: relative">
            {{ $t('interface') }}: {{ iface.name || $t('new interface') }}
            <v-chip v-if="iface.link_state" class="ml-2" size="small" :color="iface.link_state === 'up' ? 'green' : 'red'">{{ $t(iface.link_state) }}</v-chip>
            <v-chip v-if="iface.status === 'orphan'" class="ml-2" size="small" color="red">{{ $t('orphan') }}</v-chip>
            <v-btn
              v-if="iface.status === 'orphan'"
              icon
              class="ma-0"
              :title="t('remove orphan')"
              :aria-label="t('remove orphan')"
              variant="text"
              color="red"
              @click="removeInterface(idx)"
              style="position: absolute; right: 8px; top: 8px; height: 32px; width: 32px"
            >
              <v-icon size="20">mdi-delete</v-icon>
            </v-btn>
          </v-card-title>
          <v-card-subtitle v-if="iface.adapter !== '' && iface.adapter != null && iface.adapter != undefined" class="pt-0 pb-2">{{ iface.adapter }}</v-card-subtitle>
          <v-divider class="mb-0"></v-divider>
          <v-card-text class="pt-2">
            <!-- ETHERNET -->
            <template v-if="iface.type === 'ethernet'">
              <v-switch
                v-if="iface.mac !== '' && iface.mac !== null && iface.mac !== undefined"
                :label="$t('enabled')"
                :model-value="iface.status === 'enabled'"
                @update:model-value="(val) => (iface.status = val ? 'enabled' : 'disabled')"
                :readonly="readonlyInterfaceEnabled()"
                inset
                density="compact"
                color="green"
              ></v-switch>
              <v-select
                :label="$t('type')"
                v-model="iface.type"
                :items="['ethernet', 'bridged', 'bonded']"
                item-title="type"
                item-value="type"
                variant="outlined"
                hide-details="auto"
                @update:model-value="changeInterfaceType(iface)"
              ></v-select>
              <v-divider class="my-4"></v-divider>
              <div class="d-flex align-center mb-2">
                <span class="text-title-medium font-weight-medium">{{ $t('ipv4') }}</span>
              </div>
              <v-row v-if="iface.ipv4.length > 0">
                <v-col cols="12">
                  <v-switch :label="$t('ipv4 dhcp')" v-model="iface.ipv4[0].dhcp" inset density="compact" color="green" hide-details="auto"></v-switch>
                </v-col>
                <template v-if="!iface.ipv4[0].dhcp">
                  <v-col cols="12">
                    <v-row>
                      <v-col cols="12" md="6">
                        <v-text-field :label="$t('ipv4 address')" v-model="iface.ipv4[0].address" variant="outlined" hide-details="auto"></v-text-field>
                      </v-col>
                      <v-col cols="12" md="3">
                        <v-text-field :label="$t('cidr')" v-model="iface.ipv4[0].cidr" variant="outlined" hide-details="auto" min="0" max="32" type="number"></v-text-field>
                      </v-col>
                      <v-col cols="12" md="3">
                        <v-text-field :label="$t('mtu')" v-model="iface.ipv4[0].mtu" variant="outlined" hide-details="auto" type="number"></v-text-field>
                      </v-col>
                    </v-row>
                  </v-col>
                  <v-col cols="12">
                    <v-row>
                      <v-col cols="12" md="6">
                        <v-text-field :label="$t('ipv4 gateway')" v-model="iface.ipv4[0].gateway" variant="outlined" hide-details="auto"></v-text-field>
                      </v-col>
                      <v-col cols="12" md="6">
                        <v-text-field :label="$t('ipv4 dns (comma separated)')" v-model="getIfaceIpDnsString(iface, 'ipv4').value" variant="outlined" hide-details="auto"></v-text-field>
                      </v-col>
                    </v-row>
                  </v-col>
                </template>
              </v-row>
              <div class="d-flex align-center mb-2 mt-4">
                <span class="text-title-medium font-weight-medium mr-4">{{ $t('ipv6') }}</span>
              </div>
              <v-switch
                :label="$t('enable ipv6')"
                color="green"
                inset
                density="compact"
                hide-details="auto"
                :model-value="iface.ipv6.length > 0"
                @update:model-value="changeIPv6Enabled(iface, $event)"
              ></v-switch>

              <v-row v-if="iface.ipv6.length > 0">
                <v-col cols="12">
                  <v-btn-toggle :model-value="iface.ipv6[0].mode" @update:model-value="(val) => setIpv6Mode(iface.ipv6[0], val)" mandatory density="compact" color="green">
                    <v-btn value="slaac">{{ $t('slaac') }}</v-btn>
                    <v-btn value="dhcp">{{ $t('dhcp') }}</v-btn>
                    <v-btn value="static">{{ $t('static') }}</v-btn>
                  </v-btn-toggle>
                  <div v-if="iface.ipv6[0] && iface.ipv6[0].mode === 'slaac'" class="text-caption text-medium-emphasis mt-1">
                    {{ $t('slaac assigns the address automatically based on the mac address') }}
                  </div>
                </v-col>
                <template v-if="iface.ipv6[0].mode === 'static'">
                  <v-col cols="12" md="6">
                    <v-text-field :label="$t('ipv6 address')" v-model="iface.ipv6[0].address" variant="outlined" hide-details="auto"></v-text-field>
                  </v-col>
                  <v-col cols="12" md="6">
                    <v-text-field :label="$t('ipv6 gateway')" v-model="iface.ipv6[0].gateway" variant="outlined" hide-details="auto"></v-text-field>
                  </v-col>
                  <v-col cols="12">
                    <v-text-field :label="$t('ipv6 dns (comma separated)')" v-model="getIfaceIpDnsString(iface, 'ipv6').value" variant="outlined" hide-details="auto"></v-text-field>
                  </v-col>
                </template>
              </v-row>
            </template>

            <!-- BRIDGED -->
            <template v-else-if="iface.type === 'bridged'">
              <v-switch
                v-if="iface.mac !== '' && iface.mac !== null && iface.mac !== undefined"
                :label="$t('enabled')"
                :model-value="iface.status === 'enabled'"
                @update:model-value="(val) => (iface.status = val ? 'enabled' : 'disabled')"
                :readonly="readonlyInterfaceEnabled()"
                inset
                density="compact"
                color="green"
              ></v-switch>
              <v-select
                :label="$t('type')"
                v-model="iface.type"
                :items="['ethernet', 'bridged', 'bonded']"
                item-title="type"
                item-value="type"
                variant="outlined"
                hide-details="auto"
                @update:model-value="changeInterfaceType(iface)"
              ></v-select>
              <v-divider class="my-4"></v-divider>
              <div class="d-flex align-center mb-4">
                <span class="text-title-medium font-weight-medium">{{ $t('bridge') }}</span>
              </div>
              <v-row>
                              <v-col cols="12">
                                <v-text-field :label="$t('bridge')" v-model="findBridgeForInterface(iface).name" variant="outlined" hide-details="auto"></v-text-field>
                              </v-col>
                            </v-row>
                            <v-divider class="my-4"></v-divider>
                            <div class="d-flex align-center mb-2">
                              <span class="text-title-medium font-weight-medium">{{ $t('ipv4') }}</span>
                            </div>
                            <v-row v-if="iface.ipv4 && iface.ipv4.length > 0">
                              <v-col cols="12">
                                <v-switch :label="$t('ipv4 dhcp')" v-model="iface.ipv4[0].dhcp" inset density="compact" color="green" hide-details="auto"></v-switch>
                              </v-col>
                              <template v-if="!iface.ipv4[0].dhcp">
                                <v-col cols="12">
                                  <v-row>
                                    <v-col cols="12" md="6">
                                      <v-text-field :label="$t('ipv4 address')" v-model="iface.ipv4[0].address" variant="outlined" hide-details="auto"></v-text-field>
                                    </v-col>
                                    <v-col cols="12" md="3">
                                      <v-text-field :label="$t('cidr')" v-model="iface.ipv4[0].cidr" variant="outlined" hide-details="auto" min="0" max="32" type="number"></v-text-field>
                                    </v-col>
                                    <v-col cols="12" md="3">
                                      <v-text-field :label="$t('mtu')" v-model="iface.ipv4[0].mtu" variant="outlined" hide-details="auto" type="number"></v-text-field>
                                    </v-col>
                                  </v-row>
                                </v-col>
                                <v-col cols="12">
                                  <v-row>
                                    <v-col cols="12" md="6">
                                      <v-text-field :label="$t('ipv4 gateway')" v-model="iface.ipv4[0].gateway" variant="outlined" hide-details="auto"></v-text-field>
                                    </v-col>
                                    <v-col cols="12" md="6">
                                      <v-text-field :label="$t('ipv4 dns (comma separated)')" v-model="getIfaceIpDnsString(iface, 'ipv4').value" variant="outlined" hide-details="auto"></v-text-field>
                                    </v-col>
                                  </v-row>
                                </v-col>
                              </template>
                            </v-row>
                            <div class="d-flex align-center mb-2 mt-4">
                              <span class="text-title-medium font-weight-medium mr-4">{{ $t('ipv6') }}</span>
                            </div>
                            <v-switch
                              :label="$t('enable ipv6')"
                              color="green"
                              inset
                              density="compact"
                              hide-details="auto"
                              :model-value="iface.ipv6 && iface.ipv6.length > 0"
                              @update:model-value="changeIPv6Enabled(iface, $event)"
                            ></v-switch>
                            <v-row v-if="iface.ipv6 && iface.ipv6.length > 0">
                              <v-col cols="12">
                                <v-btn-toggle :model-value="iface.ipv6[0].mode" @update:model-value="(val) => setIpv6Mode(iface.ipv6[0], val)" mandatory density="compact" color="green">
                                  <v-btn value="slaac">{{ $t('slaac') }}</v-btn>
                                  <v-btn value="dhcp">{{ $t('dhcp') }}</v-btn>
                                  <v-btn value="static">{{ $t('static') }}</v-btn>
                                </v-btn-toggle>
                                <div v-if="iface.ipv6[0] && iface.ipv6[0].mode === 'slaac'" class="text-caption text-medium-emphasis mt-1">
                                  {{ $t('slaac assigns the address automatically based on the mac address') }}
                                </div>
                              </v-col>
                              <template v-if="iface.ipv6[0].mode === 'static'">
                                <v-col cols="12" md="6">
                                  <v-text-field :label="$t('ipv6 address')" v-model="iface.ipv6[0].address" variant="outlined" hide-details="auto"></v-text-field>
                                </v-col>
                                <v-col cols="12" md="6">
                                  <v-text-field :label="$t('ipv6 gateway')" v-model="iface.ipv6[0].gateway" variant="outlined" hide-details="auto"></v-text-field>
                                </v-col>
                                <v-col cols="12">
                                  <v-text-field :label="$t('ipv6 dns (comma separated)')" v-model="getIfaceIpDnsString(iface, 'ipv6').value" variant="outlined" hide-details="auto"></v-text-field>
                                </v-col>
                              </template>
                            </v-row>
                          </template>

            <!-- BRIDGE -->
            <template v-else-if="iface.type === 'bridge'">
              <v-switch
                v-if="iface.mac !== '' && iface.mac !== null && iface.mac !== undefined"
                :label="$t('enabled')"
                :model-value="iface.status === 'enabled'"
                @update:model-value="(val) => (iface.status = val ? 'enabled' : 'disabled')"
                :readonly="readonlyInterfaceEnabled()"
                inset
                density="compact"
                color="green"
              ></v-switch>
              <v-switch :label="$t('vlan filtering')" v-model="iface.vlan_filtering" inset density="compact" color="green" hide-details="auto"></v-switch>
              <v-divider class="my-2"></v-divider>
              <div class="d-flex align-center mb-2">
                <span class="text-title-medium font-weight-medium">{{ $t('ipv4') }}</span>
              </div>
              <v-row v-if="iface.ipv4.length > 0">
                <v-col cols="12">
                  <v-switch :label="$t('ipv4 dhcp')" v-model="iface.ipv4[0].dhcp" inset density="compact" color="green" hide-details="auto"></v-switch>
                </v-col>
                <template v-if="!iface.ipv4[0].dhcp">
                  <v-col cols="12">
                    <v-row>
                      <v-col cols="12" md="6">
                        <v-text-field :label="$t('ipv4 address')" v-model="iface.ipv4[0].address" variant="outlined" hide-details="auto"></v-text-field>
                      </v-col>
                      <v-col cols="12" md="3">
                        <v-text-field :label="$t('cidr')" v-model="iface.ipv4[0].cidr" variant="outlined" hide-details="auto" min="0" max="32" type="number"></v-text-field>
                      </v-col>
                      <v-col cols="12" md="3">
                        <v-text-field :label="$t('mtu')" v-model="iface.ipv4[0].mtu" variant="outlined" hide-details="auto" type="number"></v-text-field>
                      </v-col>
                    </v-row>
                  </v-col>
                  <v-col cols="12">
                    <v-row>
                      <v-col cols="12" md="6">
                        <v-text-field :label="$t('ipv4 gateway')" v-model="iface.ipv4[0].gateway" variant="outlined" hide-details="auto"></v-text-field>
                      </v-col>
                      <v-col cols="12" md="6">
                        <v-text-field :label="$t('ipv4 dns (comma separated)')" v-model="getIfaceIpDnsString(iface, 'ipv4').value" variant="outlined" hide-details="auto"></v-text-field>
                      </v-col>
                    </v-row>
                  </v-col>
                </template>
              </v-row>

              <div class="d-flex align-center mb-2 mt-4">
                <span class="text-title-medium font-weight-medium mr-4">{{ $t('ipv6') }}</span>
              </div>
              <v-switch
                :label="$t('enable ipv6')"
                color="green"
                hide-details="auto"
                inset
                density="compact"
                :model-value="iface.ipv6.length > 0"
                @update:model-value="changeIPv6Enabled(iface, $event)"
              ></v-switch>
              <v-row v-if="iface.ipv6.length > 0">
                <v-col cols="12">
                  <v-btn-toggle
                    style="border: 1px solid #ccc"
                    :model-value="iface.ipv6[0].mode"
                    @update:model-value="(val) => setIpv6Mode(iface.ipv6[0], val)"
                    mandatory
                    density="compact"
                    color="green"
                  >
                    <v-btn value="slaac">{{ $t('slaac') }}</v-btn>
                    <v-btn value="dhcp">{{ $t('dhcp') }}</v-btn>
                    <v-btn value="static">{{ $t('static') }}</v-btn>
                  </v-btn-toggle>
                  <div v-if="iface.ipv6[0] && iface.ipv6[0].mode === 'slaac'" class="text-caption text-medium-emphasis mt-1">
                    {{ $t('slaac assigns the address automatically based on the mac address') }}
                  </div>
                </v-col>
                <template v-if="iface.ipv6[0].mode === 'static'">
                  <v-col cols="12" md="6">
                    <v-text-field :label="$t('ipv6 address')" v-model="iface.ipv6[0].address" variant="outlined" hide-details="auto"></v-text-field>
                  </v-col>
                  <v-col cols="12" md="6">
                    <v-text-field :label="$t('ipv6 gateway')" v-model="iface.ipv6[0].gateway" variant="outlined" hide-details="auto"></v-text-field>
                  </v-col>
                  <v-col cols="12">
                    <v-text-field :label="$t('ipv6 dns (comma separated)')" v-model="getIfaceIpDnsString(iface, 'ipv6').value" variant="outlined" hide-details="auto"></v-text-field>
                  </v-col>
                </template>
              </v-row>
            </template>

            <!-- BOND -->
            <template v-else-if="iface.type === 'bond'">
              <v-switch
                v-if="iface.mac !== '' && iface.mac !== null && iface.mac !== undefined"
                :label="$t('enabled')"
                :model-value="iface.status === 'enabled'"
                @update:model-value="(val) => (iface.status = val ? 'enabled' : 'disabled')"
                :readonly="readonlyInterfaceEnabled()"
                inset
                density="compact"
                color="green"
              ></v-switch>
              <v-divider class="my-2"></v-divider>
              <v-text-field :label="$t('mode')" model-value="802.3ad" variant="outlined" readonly></v-text-field>
              <v-select
                :label="$t('interfaces')"
                :model-value="iface.interfaces"
                :items="getAvailableBondedInterfacesForBond(iface)"
                multiple
                chips
                variant="outlined"
                hide-details="auto"
                @update:model-value="
                  (val) => {
                    iface.interfaces = val.length > 2 ? val.slice(0, 2) : val;
                  }
                "
              ></v-select>
              <v-divider class="my-4"></v-divider>
              <div class="d-flex align-center mb-2">
                <span class="text-title-medium font-weight-medium">{{ $t('ipv4') }}</span>
              </div>
              <v-row v-if="iface.ipv4.length > 0">
                <v-col cols="12">
                  <v-switch :label="$t('ipv4 dhcp')" v-model="iface.ipv4[0].dhcp" inset density="compact" color="green" hide-details="auto"></v-switch>
                </v-col>
                <template v-if="!iface.ipv4[0].dhcp">
                  <v-col cols="12">
                    <v-row>
                      <v-col cols="12" md="6">
                        <v-text-field :label="$t('ipv4 address')" v-model="iface.ipv4[0].address" variant="outlined" hide-details="auto"></v-text-field>
                      </v-col>
                      <v-col cols="12" md="3">
                        <v-text-field :label="$t('cidr')" v-model="iface.ipv4[0].cidr" variant="outlined" hide-details="auto" min="0" max="32" type="number"></v-text-field>
                      </v-col>
                      <v-col cols="12" md="3">
                        <v-text-field :label="$t('mtu')" v-model="iface.ipv4[0].mtu" variant="outlined" hide-details="auto" type="number"></v-text-field>
                      </v-col>
                    </v-row>
                  </v-col>
                  <v-col cols="12">
                    <v-row>
                      <v-col cols="12" md="6">
                        <v-text-field :label="$t('ipv4 gateway')" v-model="iface.ipv4[0].gateway" variant="outlined" hide-details="auto"></v-text-field>
                      </v-col>
                      <v-col cols="12" md="6">
                        <v-text-field :label="$t('ipv4 dns (comma separated)')" v-model="getIfaceIpDnsString(iface, 'ipv4').value" variant="outlined" hide-details="auto"></v-text-field>
                      </v-col>
                    </v-row>
                  </v-col>
                </template>
              </v-row>

              <div class="d-flex align-center mb-2 mt-4">
                <span class="text-title-medium font-weight-medium mr-4">{{ $t('ipv6') }}</span>
              </div>
              <v-switch
                :label="$t('enable ipv6')"
                color="green"
                hide-details="auto"
                inset
                density="compact"
                :model-value="iface.ipv6.length > 0"
                @update:model-value="changeIPv6Enabled(iface, $event)"
              ></v-switch>
              <v-row v-if="iface.ipv6.length > 0">
                <v-col cols="12">
                  <v-btn-toggle bordered :model-value="iface.ipv6[0].mode" @update:model-value="(val) => setIpv6Mode(iface.ipv6[0], val)" mandatory density="compact" color="green">
                    <v-btn value="slaac">{{ $t('slaac') }}</v-btn>
                    <v-btn value="dhcp">{{ $t('dhcp') }}</v-btn>
                    <v-btn value="static">{{ $t('static') }}</v-btn>
                  </v-btn-toggle>
                  <div v-if="iface.ipv6[0] && iface.ipv6[0].mode === 'slaac'" class="text-caption text-medium-emphasis mt-1">
                    {{ $t('slaac assigns the address automatically based on the mac address') }}
                  </div>
                </v-col>
                <template v-if="iface.ipv6[0].mode === 'static'">
                  <v-col cols="12" md="6">
                    <v-text-field :label="$t('ipv6 address')" v-model="iface.ipv6[0].address" variant="outlined" hide-details="auto"></v-text-field>
                  </v-col>
                  <v-col cols="12" md="6">
                    <v-text-field :label="$t('ipv6 gateway')" v-model="iface.ipv6[0].gateway" variant="outlined" hide-details="auto"></v-text-field>
                  </v-col>
                  <v-col cols="12">
                    <v-text-field :label="$t('ipv6 dns (comma separated)')" v-model="getIfaceIpDnsString(iface, 'ipv6').value" variant="outlined" hide-details="auto"></v-text-field>
                  </v-col>
                </template>
              </v-row>
            </template>

            <!-- BONDED -->
            <template v-else-if="iface.type === 'bonded'">
              <v-switch
                v-if="iface.mac !== '' && iface.mac !== null && iface.mac !== undefined"
                :label="$t('enabled')"
                :model-value="iface.status === 'enabled'"
                @update:model-value="(val) => (iface.status = val ? 'enabled' : 'disabled')"
                :readonly="readonlyInterfaceEnabled()"
                inset
                density="compact"
                color="green"
              ></v-switch>
              <v-select
                :label="$t('type')"
                v-model="iface.type"
                :items="['ethernet', 'bridged', 'bonded']"
                item-title="type"
                item-value="type"
                variant="outlined"
                hide-details="auto"
                @update:model-value="changeInterfaceType(iface)"
              ></v-select>
              <v-divider class="my-4"></v-divider>
              <div class="d-flex align-center mb-4">
                <span class="text-title-medium font-weight-medium">{{ $t('bond') }}</span>
              </div>
              <v-row>
                <v-col cols="12">
                  <v-text-field :label="$t('bond')" :model-value="findBondForInterface(iface).name" variant="outlined" hide-details="auto" readonly></v-text-field>
                </v-col>
              </v-row>
            </template>

            <!-- VLANs -->
            <v-divider class="my-4"></v-divider>
            <v-row>
              <v-col cols="12" class="d-flex align-center justify-space-between">
                <span class="text-title-medium font-weight-medium">{{ $t('vlan') }}</span>
                <v-btn variant="text" size="small" color="green" class="ma-1 pa-0 float-right" style="min-width: 0" @click="openVlanDialog(iface)" :title="$t('add vlan')" :aria-label="$t('add vlan')">
                  <v-icon size="18" class="mr-1">mdi-plus</v-icon>
                  {{ $t('add vlan') }}
                </v-btn>
              </v-col>
            </v-row>

            <v-table class="ma-0 pa-0" hide-default-footer>
              <thead>
                <tr>
                  <th class="text-start" style="width: 1px; white-space: nowrap"></th>
                  <th class="text-start">{{ $t('vlan id') }}</th>
                  <th class="text-start">{{ $t('mtu') }}</th>
                  <th class="text-start">{{ $t('ipv4') }}</th>
                  <th class="text-start">{{ $t('ipv6') }}</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="(vlan, vIdx) in iface.vlans || []" :key="vIdx">
                  <td style="width: 1px; white-space: nowrap; padding: 0">
                    <v-btn icon size="small" variant="text" color="red" @click="removeVlan(iface, vIdx)" :title="$t('remove')" :aria-label="$t('remove')">
                      <v-icon>mdi-delete</v-icon>
                    </v-btn>
                  </td>
                  <td>{{ vlan.vlan_id }}</td>
                  <td>{{ vlan.mtu || '' }}</td>
                  <td>
                    <div v-if="vlan.ipv4 && vlan.ipv4.length">
                      <div v-if="vlan.ipv4[0].dhcp">{{ $t('dhcp') }}</div>
                      <div v-else>{{ vlan.ipv4[0].address || '' }}</div>
                    </div>
                  </td>
                  <td>
                    <div v-if="vlan.ipv6 && vlan.ipv6.length">
                      <div v-if="vlan.ipv6[0].dhcp">{{ $t('dhcp') }}</div>
                      <div v-else-if="vlan.ipv6[0].address">{{ vlan.ipv6[0].address }}</div>
                      <div v-else>{{ $t('slaac') }}</div>
                    </div>
                  </td>
                </tr>
                <tr v-if="!(iface.vlans && iface.vlans.length)">
                  <td colspan="5" class="text-center">{{ $t('no vlans') }}</td>
                </tr>
              </tbody>
            </v-table>
          </v-card-text>
        </v-card>
      </v-container>
    </v-container>
  </v-container>

  <!-- Accept Changed Settings -->
  <v-dialog v-model="settingsNetworkCountdown.value" persistent width="600">
    <v-card class="pa-0" :title="$t('apply network settings')">
      <v-card-text>{{ $t('your network settings were changed, do you want to keep these settings') }}?</v-card-text>
      <v-card-actions>
        <v-btn color="onPrimary" text @click="revertChanges()">{{ $t('revert') }} ({{ settingsNetworkCountdown.remaining_seconds }})</v-btn>
        <v-btn color="onPrimary" @click="acceptChanges()">{{ $t('accept') }}</v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>

  <!-- Add VLAN Dialog -->
  <v-dialog v-model="addVlanDialog.value" persistent width="600">
    <v-card class="pa-0" :title="$t('add vlan')" prepend-icon="mdi-plus" style="max-height: 80vh; display: flex; flex-direction: column">
      <v-card-text style="overflow: auto" class="pt-2">
        <v-text-field v-model="addVlanDialog.vlan_id" :label="$t('vlan id')" variant="outlined"></v-text-field>
        <v-text-field v-model="addVlanDialog.mtu" :label="$t('mtu')" variant="outlined" hide-details="auto"></v-text-field>
        <v-divider class="my-4"></v-divider>
        <v-switch :label="$t('no ip assignment')" v-model="addVlanDialog.no_ip_assignment" inset density="compact" color="green"></v-switch>
        <div v-if="!addVlanDialog.no_ip_assignment">
          <div class="d-flex align-center mb-2">
            <span class="text-title-medium font-weight-medium">{{ $t('ipv4') }}</span>
          </div>
          <v-switch :label="$t('ipv4 dhcp')" v-model="addVlanDialog.ipv4.dhcp" inset density="compact" color="green"></v-switch>
          <template v-if="!addVlanDialog.ipv4.dhcp">
            <v-row>
              <v-col cols="12" md="6">
                <v-text-field :label="$t('ipv4 address')" v-model="addVlanDialog.ipv4.address" variant="outlined"></v-text-field>
              </v-col>
              <v-col cols="12" md="3">
                <v-text-field :label="$t('cidr')" v-model="addVlanDialog.ipv4.cidr" variant="outlined" min="0" max="32" type="number"></v-text-field>
              </v-col>
              <v-col cols="12" md="3">
                <v-text-field :label="$t('mtu')" v-model="addVlanDialog.ipv4.mtu" variant="outlined" type="number"></v-text-field>
              </v-col>
            </v-row>
            <v-row>
              <v-col cols="12" md="6">
                <v-text-field :label="$t('ipv4 gateway')" v-model="addVlanDialog.ipv4.gateway" variant="outlined"></v-text-field>
              </v-col>
              <v-col cols="12" md="6">
                <v-text-field :label="$t('ipv4 dns (comma separated)')" v-model="addVlanDialog.ipv4.dns" variant="outlined"></v-text-field>
              </v-col>
            </v-row>
          </template>
          <div class="d-flex align-center mb-2 mt-4">
            <span class="text-title-medium font-weight-medium mr-4">{{ $t('ipv6') }}</span>
          </div>
          <v-switch
            :label="$t('enable ipv6')"
            color="green"
            inset
            density="compact"
            :model-value="addVlanDialog.ipv6 !== null"
            @update:model-value="
              (val) => {
                if (val) {
                  addVlanDialog.ipv6 = { mode: 'slaac', dhcp: false, address: '', gateway: '', dns: '' };
                } else {
                  addVlanDialog.ipv6 = null;
                }
              }
            "
            hide-details="auto"
          ></v-switch>
          <template v-if="addVlanDialog.ipv6 !== null">
            <v-btn-toggle
              style="border: 1px solid #ccc"
              :model-value="addVlanDialog.ipv6.mode"
              @update:model-value="(val) => setDialogIpv6Mode(addVlanDialog.ipv6, val)"
              mandatory
              density="compact"
              color="green"
              class="mb-2"
            >
              <v-btn value="slaac">{{ $t('slaac') }}</v-btn>
              <v-btn value="dhcp">{{ $t('dhcp') }}</v-btn>
              <v-btn value="static">{{ $t('static') }}</v-btn>
            </v-btn-toggle>
            <div v-if="addVlanDialog.ipv6.mode === 'slaac'" class="text-caption text-medium-emphasis mb-2">{{ $t('slaac assigns the address automatically based on the mac address') }}</div>
            <template v-if="addVlanDialog.ipv6.mode === 'static'">
              <v-text-field :label="$t('ipv6 address')" v-model="addVlanDialog.ipv6.address" variant="outlined" class="pt-2"></v-text-field>
              <v-text-field :label="$t('ipv6 gateway')" v-model="addVlanDialog.ipv6.gateway" variant="outlined"></v-text-field>
              <v-text-field :label="$t('ipv6 dns (comma separated)')" v-model="addVlanDialog.ipv6.dns" variant="outlined" hide-details="auto"></v-text-field>
            </template>
          </template>
        </div>
      </v-card-text>
      <v-divider class="my-0"></v-divider>
      <v-card-actions style="flex-shrink: 0">
        <v-btn color="onPrimary" text @click="addVlanDialog.value = false">{{ $t('cancel') }}</v-btn>
        <v-btn color="onPrimary" @click="addVlanToInterfaces()">
          {{ $t('add') }}
        </v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>

  <!-- Warning before save -->
  <v-dialog v-model="saveNetworkSettingsDialog.value" persistent width="600">
    <v-card class="pa-0" :title="$t('save network settings')">
      <v-card-text class="pb-2">
        {{ $t('your network settings will be saved and your network will be restarted') }}.
        <br />
        {{ $t('it may be necessary to manually restart network services such as docker, vm, or lxc') }}.
        <br />
        <br />
        {{ $t('do you want to continue') }}?
      </v-card-text>
      <v-card-actions>
        <v-btn color="onPrimary" text @click="saveNetworkSettingsDialog.value = false">{{ $t('cancel') }}</v-btn>
        <v-btn
          color="onPrimary"
          @click="
            saveNetworkSettingsDialog.value = false;
            setNetworkSettings();
          "
        >
          {{ $t('accept') }}
        </v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>

  <!-- Floating Action Button -->
  <v-fab @click="saveNetworkSettingsDialog.value = true" color="primary" style="position: fixed; bottom: 32px; right: 32px; z-index: 1000" size="large" icon>
    <v-icon>mdi-content-save</v-icon>
  </v-fab>
</template>

<script setup>
import { onMounted, ref, computed, reactive, watch, onBeforeUnmount } from 'vue';
import { showSnackbarError } from '@/composables/snackbar';
import { useI18n } from 'vue-i18n';
import { useApi } from '@/composables/useApi';

const emit = defineEmits(['refresh-drawer', 'refresh-notifications-badge']);
const settingsNetwork = ref({ interfaces: [] });
let originalIpv4Addresses = {};
const saveNetworkSettingsDialog = reactive({ value: false });
const networkLoading = ref(true);
const { call } = useApi();
const { t } = useI18n();
const settingsNetworkCountdown = reactive({
  value: false,
  remaining_seconds: 0,
});
const addVlanDialog = reactive({
  value: false,
  iface: null,
  vlan_id: '',
  mtu: '',
  no_ip_assignment: true,
  ipv4: {
    dhcp: true,
    address: '',
    gateway: '',
    mtu: '',
    dns: '',
    cidr: '',
  },
  ipv6: null,
});

let countdownInterval = null;

watch(
  () => settingsNetworkCountdown.value,
  (val) => {
    if (!val && countdownInterval) {
      clearInterval(countdownInterval);
      countdownInterval = null;
    }
  },
);

onBeforeUnmount(() => {
  if (countdownInterval) {
    clearInterval(countdownInterval);
    countdownInterval = null;
  }
});

const getIfaceIpDnsString = (iface, type) => {
  return computed({
    get() {
      return iface[type][0].dns && iface[type][0].dns.length ? iface[type][0].dns.join(', ') : '';
    },
    set(val) {
      iface[type][0].dns = val
        .split(',')
        .map((s) => s.trim())
        .filter(Boolean);
    },
  });
};

onMounted(async () => {
  getNetworkSettings();
});

const getNetworkSettings = async () => {
  try {
    networkLoading.value = true;
    const data = await call('/api/v1/mos/settings/network/interfaces', {
      errorLabel: t('network settings could not be loaded'),
      showOverlay: false,
    });

    if (!data) return;

    settingsNetwork.value = data;
    originalIpv4Addresses = {};
    settingsNetwork.value.interfaces.forEach((iface) => {
      if (iface.ipv4 && iface.ipv4[0] && iface.ipv4[0].address) originalIpv4Addresses[iface.name] = iface.ipv4[0].address;
    });
    settingsNetwork.value.interfaces.forEach((iface) => {
      if (iface.type === 'bonded') {
        iface.ipv4 = [];
        iface.ipv6 = [];
      } else {
        if (!iface.ipv4 || iface.ipv4.length === 0) {
          iface.ipv4 = [{ dhcp: true, address: null, cidr: null, gateway: null, mtu: null, dns: [] }];
        }
        if (iface.ipv4[0] && iface.ipv4[0].cidr === undefined) {
          iface.ipv4[0].cidr = null;
        }
        if (iface.ipv4[0] && iface.ipv4[0].mtu === undefined) {
          iface.ipv4[0].mtu = null;
        }
        if (!iface.ipv6) {
          iface.ipv6 = [];
        }
      }

      if (iface.ipv6 && iface.ipv6.length > 0 && iface.ipv6[0].mode === undefined) {
        const entry = iface.ipv6[0];
        entry.mode = entry.dhcp ? 'dhcp' : entry.address ? 'static' : 'slaac';
      }

      if (!iface.vlans) iface.vlans = [];
      if (iface.type === 'bond' && !iface.interfaces) iface.interfaces = [];
      if (iface.type === 'bond') iface.mode = '802.3ad';

      iface.vlans.forEach((vlan) => {
        if (vlan.ipv4 && vlan.ipv4.length > 0 && vlan.ipv4[0] && vlan.ipv4[0].cidr === undefined) vlan.ipv4[0].cidr = null;
        if (vlan.ipv4 && vlan.ipv4.length > 0 && vlan.ipv4[0] && vlan.ipv4[0].mtu === undefined) vlan.ipv4[0].mtu = null;
      });
    });
    if (settingsNetwork.value.pending_changes) {
      opensettingsNetworkCountdownDialog(settingsNetwork.value);
    }
  } catch (e) {
  } finally {
    networkLoading.value = false;
  }
};

const validateBondInterfaces = () => {
  const bonds = settingsNetwork.value.interfaces.filter((iface) => iface.type === 'bond');

  for (const bond of bonds) {
    const memberCount = Array.isArray(bond.interfaces) ? bond.interfaces.length : 0;

    if (memberCount === 2) continue;

    const available = getAvailableBondedInterfacesForBond(bond);
    const potentialTotal = memberCount + available.length;

    if (potentialTotal < 2) {
      showSnackbarError(t('not enough physical network interfaces for bonding'), t('bonding requires at least two physical network adapters, only one was found'));
    } else {
      showSnackbarError(t('bond requires exactly two interfaces'));
    }
    return false;
  }
  return true;
};

const normalizeMtuValue = (value) => {
  if (value === null || value === undefined) return null;
  if (typeof value === 'string' && value.trim() === '') return null;
  return value;
};

const normalizeNullableString = (value) => {
  if (value === null || value === undefined) return null;
  if (typeof value === 'string' && value.trim() === '') return null;
  return value;
};

const normalizeDnsList = (value) => {
  if (!Array.isArray(value)) return [];
  return value.map((item) => (typeof item === 'string' ? item.trim() : '')).filter(Boolean);
};

const hasDhcpFlag = (entry) => {
  return !!entry && typeof entry === 'object' && Object.prototype.hasOwnProperty.call(entry, 'dhcp');
};

const normalizeIpv4ArrayForPayload = (ipv4Array) => {
  if (!Array.isArray(ipv4Array) || ipv4Array.length === 0) return [];

  const entry = ipv4Array[0];
  if (!hasDhcpFlag(entry)) return ipv4Array;

  if (entry.dhcp) {
    return [
      {
        dhcp: true,
        cidr: null,
        mtu: normalizeMtuValue(entry.mtu),
      },
    ];
  }

  return [
    {
      dhcp: false,
      address: normalizeNullableString(entry.address),
      cidr: normalizeNullableString(entry.cidr),
      gateway: normalizeNullableString(entry.gateway),
      mtu: normalizeMtuValue(entry.mtu),
      dns: normalizeDnsList(entry.dns),
    },
  ];
};

const normalizeIpv6ArrayForPayload = (ipv6Array) => {
  if (!Array.isArray(ipv6Array) || ipv6Array.length === 0) return [];

  const entry = ipv6Array[0];
  if (!hasDhcpFlag(entry)) return ipv6Array;

  const mode = entry.mode || (entry.dhcp ? 'dhcp' : entry.address ? 'static' : 'slaac');

  if (mode === 'dhcp') {
    return [
      {
        dhcp: true,
        address: null,
        gateway: null,
        dns: [],
      },
    ];
  }

  if (mode === 'slaac') {
    return [
      {
        dhcp: false,
        address: null,
        gateway: null,
        dns: [],
      },
    ];
  }

  return [
    {
      dhcp: false,
      address: normalizeNullableString(entry.address),
      gateway: normalizeNullableString(entry.gateway),
      dns: normalizeDnsList(entry.dns),
    },
  ];
};

const findRedirectAddress = (payload) => {
  const host = window.location.hostname;
  const hostIfaceName = Object.keys(originalIpv4Addresses).find((name) => originalIpv4Addresses[name] === host);
  const staticIfaces = payload.filter((iface) => {
    const entry = iface.ipv4 && iface.ipv4[0];
    return entry && entry.dhcp === false && entry.address && String(entry.address).trim() !== '';
  });
  const stillSame = staticIfaces.some((iface) => iface.name === hostIfaceName && String(iface.ipv4[0].address).trim() === host);
  if (stillSame) return null;
  const hostIface = staticIfaces.find((iface) => iface.name === hostIfaceName);
  const changed = staticIfaces.filter((iface) => originalIpv4Addresses[iface.name] !== String(iface.ipv4[0].address).trim());
  const target = hostIface || changed[0];
  if (!target) return null;
  const address = String(target.ipv4[0].address).trim();
  return address !== host ? address : null;
};

const setNetworkSettings = async () => {
  try {
    if (!validateBondInterfaces()) return;
    const payload = settingsNetwork.value.interfaces.map((iface) => {
      const baseIface =
        iface.type === 'bond'
          ? {
              ...iface,
              mode: '802.3ad',
            }
          : iface.type === 'bonded'
            ? {
                ...iface,
                ipv4: [],
                ipv6: [],
              }
            : {
                ...iface,
              };

      baseIface.mtu = normalizeMtuValue(baseIface.mtu);
      baseIface.ipv4 = normalizeIpv4ArrayForPayload(baseIface.ipv4);
      baseIface.ipv6 = normalizeIpv6ArrayForPayload(baseIface.ipv6);

      if (Array.isArray(baseIface.vlans)) {
        baseIface.vlans = baseIface.vlans.map((vlan) => ({
          ...vlan,
          mtu: normalizeMtuValue(vlan.mtu),
          ipv4: normalizeIpv4ArrayForPayload(vlan.ipv4),
          ipv6: normalizeIpv6ArrayForPayload(vlan.ipv6),
        }));
      }

      return baseIface;
    });

    const redirectAddress = findRedirectAddress(payload);

    const request = call('/api/v1/mos/settings/network/interfaces', {
      method: 'POST',
      body: payload,
      errorLabel: t('network settings could not be changed'),
      successLabel: redirectAddress ? undefined : t('network settings changed successfully'),
      showError: !redirectAddress,
    });

    if (redirectAddress) {
      const redirect = () => {
        const port = window.location.port ? ':' + window.location.port : '';
        window.location.href = `${window.location.protocol}//${redirectAddress}${port}${window.location.pathname}`;
      };
      const timeout = new Promise((resolve) => setTimeout(() => resolve('timeout'), 4000));
      try {
        await Promise.race([request, timeout]);
        redirect();
      } catch (e) {
        if (e instanceof TypeError) {
          redirect();
        } else {
          const [userMessage, apiErrorMessage] = String(e && e.message ? e.message : e).split('|$|');
          showSnackbarError(userMessage, apiErrorMessage);
        }
      }
      return;
    }

    await request;
    await getNetworkSettings();
  } catch (e) {}
};

const acceptChanges = async () => {
  settingsNetworkCountdown.value = false;
  try {
    await call('/api/v1/mos/settings/network/apply', {
      method: 'POST',
      errorLabel: t('network settings could not be accepted'),
      successLabel: t('network settings accepted successfully'),
    });
    await getNetworkSettings();
  } catch (e) {}
};

const revertChanges = async () => {
  settingsNetworkCountdown.value = false;
  try {
    await call('/api/v1/mos/settings/network/revert', {
      method: 'POST',
      errorLabel: t('network settings could not be reverted'),
      successLabel: t('network settings reverted successfully'),
    });
    await getNetworkSettings();
  } catch (e) {}
};

const changeInterfaceType = (iface) => {
  if (iface.type === 'ethernet') {
    const bridgeIdx = settingsNetwork.value.interfaces.findIndex((i) => i.type === 'bridge' && i.interfaces.includes(iface.name));
    if (bridgeIdx !== -1) {
      settingsNetwork.value.interfaces.splice(bridgeIdx, 1);
    }
    settingsNetwork.value.interfaces.forEach((i, idx) => {
      if (i.type === 'bond' && Array.isArray(i.interfaces) && i.interfaces.includes(iface.name)) {
        i.interfaces = i.interfaces.filter((name) => name !== iface.name);
        if (i.interfaces.length === 0) {
          settingsNetwork.value.interfaces.splice(idx, 1);
        }
      }
    });
    if (!iface.ipv4 || iface.ipv4.length === 0) {
      iface.ipv4 = [{ dhcp: true, address: null, cidr: null, gateway: null, mtu: null, dns: [] }];
    }
    if (!iface.ipv6) {
      iface.ipv6 = [];
    }
  } else if (iface.type === 'bridged') {
    settingsNetwork.value.interfaces.forEach((i, idx) => {
      if (i.type === 'bond' && Array.isArray(i.interfaces) && i.interfaces.includes(iface.name)) {
        i.interfaces = i.interfaces.filter((name) => name !== iface.name);
        if (i.interfaces.length === 0) {
          settingsNetwork.value.interfaces.splice(idx, 1);
        }
      }
    });
    const hasBridge = settingsNetwork.value.interfaces.some((i) => i.type === 'bridge');
    const bridgeName = 'br' + iface.name.slice(3);
    if (!hasBridge) {
      settingsNetwork.value.interfaces.push({
        name: bridgeName,
        type: 'bridge',
        mode: null,
        ipv4: [
          {
            dhcp: true,
            address: null,
            cidr: null,
            gateway: null,
            mtu: null,
            dns: [],
          },
        ],
        ipv6: [],
        vlan_filtering: false,
        interfaces: [iface.name],
      });
    }
  } else if (iface.type === 'bonded') {
    const bridgeIdx = settingsNetwork.value.interfaces.findIndex((i) => i.type === 'bridge' && i.interfaces.includes(iface.name));
    if (bridgeIdx !== -1) {
      settingsNetwork.value.interfaces.splice(bridgeIdx, 1);
    }
    iface.ipv4 = [];
    iface.ipv6 = [];
    let existingBond = settingsNetwork.value.interfaces.find((i) => i.type === 'bond' && Array.isArray(i.interfaces) && i.interfaces.length < 2 && !i.interfaces.includes(iface.name));
    if (existingBond) {
      existingBond.interfaces.push(iface.name);
    } else {
      const bondNumber = Math.max(-1, ...settingsNetwork.value.interfaces.filter((i) => i.type === 'bond').map((i) => parseInt(i.name.replace('bond', '')) || 0)) + 1;
      settingsNetwork.value.interfaces.push({
        name: 'bond' + bondNumber,
        label: null,
        type: 'bond',
        mode: '802.3ad',
        interfaces: [iface.name],
        ipv4: [
          {
            dhcp: true,
            address: null,
            cidr: null,
            gateway: null,
            mtu: null,
            dns: [],
          },
        ],
        ipv6: [],
        vlans: [],
        mtu: null,
        hw_addr: null,
        status: 'enabled',
      });
    }
  } else if (iface.type === 'bond') {
    iface.mode = '802.3ad';
  }
};

const removeInterface = (idx) => {
  settingsNetwork.value.interfaces.splice(idx, 1);
};

const changeIPv6Enabled = (iface, enabled) => {
  if (enabled) {
    if (!iface.ipv6) iface.ipv6 = [];
    if (iface.ipv6.length === 0) {
      iface.ipv6.push({
        mode: 'slaac',
        dhcp: false,
        address: null,
        gateway: null,
        dns: [],
      });
    }
  } else {
    iface.ipv6 = [];
  }
};

const setIpv6Mode = (entry, mode) => {
  entry.mode = mode;
  entry.dhcp = mode === 'dhcp';
  if (mode !== 'static') {
    entry.address = null;
    entry.gateway = null;
    entry.dns = [];
  }
};

const setDialogIpv6Mode = (entry, mode) => {
  entry.mode = mode;
  entry.dhcp = mode === 'dhcp';
  if (mode !== 'static') {
    entry.address = '';
    entry.gateway = '';
    entry.dns = '';
  }
};

const opensettingsNetworkCountdownDialog = (networkSettings) => {
  settingsNetworkCountdown.value = true;
  settingsNetworkCountdown.remaining_seconds = networkSettings.remaining_seconds;
  if (countdownInterval) {
    clearInterval(countdownInterval);
    countdownInterval = null;
  }
  countdownInterval = setInterval(() => {
    if (settingsNetworkCountdown.remaining_seconds > 0) {
      settingsNetworkCountdown.remaining_seconds -= 1;
    } else {
      clearInterval(countdownInterval);
      countdownInterval = null;
      settingsNetworkCountdown.value = false;
      getNetworkSettings();
    }
  }, 1000);
};

const findBridgeForInterface = (iface) => {
  return settingsNetwork.value.interfaces.find((i) => i.type === 'bridge' && i.interfaces.includes(iface.name)) || { name: '' };
};

const getAvailableBondedInterfacesForBond = (bond) => {
  const physicalInterfaces = settingsNetwork.value.interfaces.filter((i) => i.type === 'ethernet' && i.mac && i.mac !== '' && i.mac !== null && i.mac !== undefined).map((i) => i.name);
  const assignedInOtherBonds = settingsNetwork.value.interfaces.filter((i) => i.type === 'bond' && i.name !== bond.name && Array.isArray(i.interfaces)).flatMap((i) => i.interfaces);
  const assignedInBridges = settingsNetwork.value.interfaces.filter((i) => i.type === 'bridge' && Array.isArray(i.interfaces)).flatMap((i) => i.interfaces);
  return physicalInterfaces.filter((name) => !assignedInOtherBonds.includes(name) && !assignedInBridges.includes(name));
};

const findBondForInterface = (iface) => {
  return settingsNetwork.value.interfaces.find((i) => i.type === 'bond' && Array.isArray(i.interfaces) && i.interfaces.includes(iface.name)) || { name: '' };
};

const readonlyInterfaceEnabled = () => {
  let ifaces = settingsNetwork.value.interfaces.filter((i) => i.mac && i.mac !== '' && i.mac !== null && i.mac !== undefined);
  if (ifaces.length <= 1) return true;
  return false;
};

const openVlanDialog = (iface) => {
  addVlanDialog.iface = iface;
  addVlanDialog.vlan_id = '';
  addVlanDialog.mtu = '';
  addVlanDialog.no_ip_assignment = true;
  addVlanDialog.ipv4 = {
    dhcp: true,
    address: '',
    cidr: '',
    gateway: '',
    mtu: '',
    dns: '',
  };
  addVlanDialog.ipv6 = null;
  addVlanDialog.value = true;
};

const removeVlan = (iface, vIdx) => {
  iface.vlans.splice(vIdx, 1);
};

const addVlanToInterfaces = () => {
  if (addVlanDialog.vlan_id === '' || addVlanDialog.vlan_id === null || addVlanDialog.vlan_id === undefined) {
    showSnackbarError(t('vlan id is required'));
    return;
  }

  if (!addVlanDialog.iface.vlans) addVlanDialog.iface.vlans = [];
  const newVlan = {
    vlan_id: addVlanDialog.vlan_id,
    mtu: addVlanDialog.mtu,
  };
  if (!addVlanDialog.no_ip_assignment) {
    newVlan.ipv4 = [
      {
        dhcp: addVlanDialog.ipv4.dhcp,
        address: addVlanDialog.ipv4.address,
        cidr: addVlanDialog.ipv4.cidr,
        gateway: addVlanDialog.ipv4.gateway,
        mtu: addVlanDialog.ipv4.mtu,
        dns: addVlanDialog.ipv4.dns
          ? addVlanDialog.ipv4.dns
              .split(',')
              .map((s) => s.trim())
              .filter(Boolean)
          : [],
      },
    ];
    if (addVlanDialog.ipv6) {
      const mode = addVlanDialog.ipv6.mode || 'slaac';
      if (mode === 'static') {
        newVlan.ipv6 = [
          {
            dhcp: false,
            address: addVlanDialog.ipv6.address || null,
            gateway: addVlanDialog.ipv6.gateway || null,
            dns: addVlanDialog.ipv6.dns
              ? addVlanDialog.ipv6.dns
                  .split(',')
                  .map((s) => s.trim())
                  .filter(Boolean)
              : [],
          },
        ];
      } else {
        newVlan.ipv6 = [
          {
            dhcp: mode === 'dhcp',
            address: null,
            gateway: null,
            dns: [],
          },
        ];
      }
    }
  } else {
    newVlan.ipv4 = [{}];
    newVlan.ipv6 = [{}];
  }
  addVlanDialog.iface.vlans.push(newVlan);
  addVlanDialog.value = false;
};
</script>
