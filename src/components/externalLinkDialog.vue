<template>
  <v-dialog v-model="dialog" max-width="520" :aria-label="$t('you are leaving mos')">
    <v-card class="pa-0" :title="$t('you are leaving mos')" prepend-icon="mdi-open-in-new">
      <v-card-text>
        <div class="mb-3">{{ $t('this link leads outside your known networks, the website will see your ip address') }}</div>
        <div class="font-weight-bold">{{ host }}</div>
        <div class="text-body-2 text-medium-emphasis" style="overflow-wrap: anywhere">{{ url }}</div>
        <v-checkbox v-model="always" :label="$t('trust this website from now on', { host })" density="compact" hide-details class="mt-3" />
        <div v-if="trusted.length" class="mt-4">
          <div class="text-body-2 text-medium-emphasis mb-2">{{ $t('trusted websites in this browser') }}</div>
          <v-chip v-for="site in trusted" :key="site" size="small" class="mr-2 mb-2" closable :close-label="`${$t('remove')} ${site}`" @click:close="setTrusted(site, false)">
            {{ site }}
          </v-chip>
        </div>
      </v-card-text>
      <v-divider />
      <v-card-actions>
        <v-spacer />
        <v-btn color="onPrimary" @click="dialog = false">{{ $t('cancel') }}</v-btn>
        <v-btn color="onPrimary" @click="proceed()">{{ $t('open website') }}</v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>
</template>

<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue';

const STORAGE_KEY = 'trustedWebsites';

const load = () => {
  try {
    const sites = JSON.parse(localStorage.getItem(STORAGE_KEY));
    return Array.isArray(sites) ? sites.filter((site) => typeof site === 'string') : [];
  } catch {
    return [];
  }
};

const dialog = ref(false);
const url = ref('');
const host = ref('');
const always = ref(false);
const trusted = ref(load());

const setTrusted = (site, trust) => {
  const sites = load().filter((s) => s !== site);
  if (trust) sites.push(site);
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(sites.sort()));
  } catch (e) {
    console.error(e);
  }
  trusted.value = load();
};

const tailnet = window.location.hostname.match(/\.[^.]+\.ts\.net$/)?.[0];

const isKnown = (name) =>
  name === window.location.hostname ||
  (!name.includes('.') && !name.includes(':')) ||
  /(^|\.)(local|lan|internal|home\.arpa|fritz\.box)$/.test(name) ||
  (tailnet && name.endsWith(tailnet)) ||
  /^(127\.|10\.|192\.168\.|169\.254\.|172\.(1[6-9]|2\d|3[01])\.|100\.(6[4-9]|[7-9]\d|1[01]\d|12[0-7])\.)[\d.]+$/.test(name) ||
  /^\[(::1\]|f[cd]|fe[89ab])/.test(name);

const onClick = (event) => {
  if (event.defaultPrevented || event.button > 1) return;
  const link = event.composedPath().find((element) => element.tagName === 'A' && element.href);
  if (!link || !/^https?:$/.test(link.protocol) || isKnown(link.hostname)) return;
  trusted.value = load();
  if (trusted.value.includes(link.hostname)) return;
  event.preventDefault();
  event.stopPropagation();
  url.value = link.href;
  host.value = link.hostname;
  always.value = false;
  dialog.value = true;
};

const proceed = () => {
  if (always.value) setTrusted(host.value, true);
  window.open(url.value, '_blank', 'noopener,noreferrer');
  dialog.value = false;
};

onMounted(() => {
  document.addEventListener('click', onClick, true);
  document.addEventListener('auxclick', onClick, true);
});

onBeforeUnmount(() => {
  document.removeEventListener('click', onClick, true);
  document.removeEventListener('auxclick', onClick, true);
});
</script>
