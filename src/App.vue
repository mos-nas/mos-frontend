<template>
  <v-app id="app">
    <div v-if="!ready" class="loading-screen">
      <div class="loading-container">
        <div class="logo-wrapper">
          <img :src="currentLogo" alt="MOS Logo" class="mos-logo" />
        </div>
        <p class="loading-text">{{ loadingStatus }}</p>
      </div>
    </div>
    <component :is="layout" v-else />

    <v-overlay :model-value="overlay" persistent class="align-center justify-center">
      <v-progress-circular color="onPrimary" size="64" indeterminate></v-progress-circular>
    </v-overlay>
    <external-link-dialog />
  </v-app>

  <Toaster id="top-toaster" position="top-center" :richColors="true" :theme="toasterTheme" :expand="true" :visibleToasts="3" :offset="16" />
  <Toaster id="bottom-toaster" position="bottom-center" :richColors="true" :theme="toasterTheme" :expand="true" :visibleToasts="3" :offset="16" />
</template>

<script setup>
import { ref, computed, watch, provide, onMounted } from 'vue';
import { RouterView, useRoute, useRouter } from 'vue-router';
import { useTheme as useVuetifyTheme } from 'vuetify';
import { useI18n } from 'vue-i18n';
import { Toaster } from 'vue-sonner';
import AppShell from './layouts/AppShell.vue';
import ExternalLinkDialog from './components/externalLinkDialog.vue';
import { useAuth } from './composables/useAuth';
import { useAppearance } from './composables/useAppearance';
import { useServerInfo } from './composables/useServerInfo';
import mosIcon from '/mos_icon.svg?url';
import mosIconWhite from '/mos_icon_white.svg?url';

const route = useRoute();
const router = useRouter();
const theme = useVuetifyTheme();
const { t, locale } = useI18n();
const { isLoggedIn } = useAuth();
const { hostname } = useServerInfo();
const { applyStoredAppearance, applySystemDefaults } = useAppearance();

const ready = ref(false);
const overlay = ref(false);
const loadingStatus = ref('');

const isDark = computed(() => theme.global.current.value.dark);
const currentLogo = computed(() => (isDark.value ? mosIconWhite : mosIcon));
const toasterTheme = computed(() => (isDark.value ? 'dark' : 'light'));

const startLoadingMessages = () => {
  const messages = [t('initializing system'), t('loading modules'), t('preparing interface'), t('almost there')];

  const randomIndex = Math.floor(Math.random() * messages.length);
  loadingStatus.value = messages[randomIndex];
};

provide('overlay', overlay);

// keep <html lang> in sync with the active locale (a11y / screen readers / font shaping)
watch(
  locale,
  (value) => {
    if (typeof document !== 'undefined' && value) {
      document.documentElement.lang = value;
    }
  },
  { immediate: true }
);

onMounted(() => {
  startLoadingMessages();
});

router
  .isReady()
  .catch(() => {})
  .finally(() => {
    ready.value = true;
  });

const layout = computed(() => (route.meta.layout === 'blank' ? RouterView : AppShell));

if (isLoggedIn.value) {
  applyStoredAppearance();
} else {
  applySystemDefaults();
}

watch(isLoggedIn, (loggedIn) => {
  if (!loggedIn) {
    applySystemDefaults();
  }
});

window.matchMedia?.('(prefers-color-scheme: dark)').addEventListener('change', () => {
  if (!isLoggedIn.value) {
    applySystemDefaults();
  }
});

watch(
  () => [hostname.value, route.path],
  () => {
    const title = route.meta?.title || '';
    document.title = hostname.value ? `${title} - ${hostname.value}` : title;
  },
);
</script>

<style>
html {
  scrollbar-gutter: stable;
}

.loading-screen {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, rgb(var(--v-theme-background)) 0%, rgb(var(--v-theme-surface)) 100%);
  z-index: 9999;
}

.loading-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0rem;
}

.mos-logo {
  display: block;
  width: 150px;
  height: 150px;
  opacity: 0.9;
}

.loading-text {
  font-size: 0.95rem;
  color: rgb(var(--v-theme-on-background));
  opacity: 0.8;
  font-weight: 500;
  letter-spacing: 0.5px;
  animation: pulse 2s ease-in-out infinite;
  min-height: 1.5em;
  margin-top: -1rem;
}

@keyframes pulse {
  0%,
  100% {
    opacity: 0.6;
  }
  50% {
    opacity: 1;
  }
}

.v-btn--variant-flat.bg-primary,
.v-btn--variant-elevated.bg-primary {
  background: rgb(var(--v-theme-primary)) !important;
  color: rgb(var(--v-theme-on-primary)) !important;
  -webkit-text-fill-color: rgb(var(--v-theme-on-primary)) !important;
}

.v-btn--variant-flat.bg-secondary,
.v-btn--variant-elevated.bg-secondary {
  background: rgb(var(--v-theme-secondary)) !important;
  color: rgb(var(--v-theme-on-secondary)) !important;
  -webkit-text-fill-color: rgb(var(--v-theme-on-secondary)) !important;
}

.v-btn--variant-flat.bg-error,
.v-btn--variant-elevated.bg-error {
  background: rgb(var(--v-theme-error)) !important;
  color: rgb(var(--v-theme-on-error)) !important;
  -webkit-text-fill-color: rgb(var(--v-theme-on-error)) !important;
}

.text-caption {
  font-size: 0.9rem !important;
  line-height: 1.4 !important;
}
.text-body-2 {
  font-size: 0.9rem !important;
  line-height: 1.4 !important;
}
</style>