<template>
  <div class="login" :class="{ 'login--dark': isDark }">
    <aside class="panel">
      <v-img :src="mosWhite" alt="MOS Logo" width="110" class="panel__logo" contain />
      <div class="bays" aria-hidden="true">
        <div v-for="bay in bays" :key="bay.id" class="bay">
          <span class="bay__handle" />
          <span class="led" :class="bay.state" :style="{ animationDelay: bay.delay, animationDuration: bay.duration }" />
        </div>
      </div>
      <p class="panel__slogan">{{ t('mos slogan') }}</p>
    </aside>

    <main class="side">
      <div class="side__inner">
        <h1 class="eyebrow">{{ t('login') }}</h1>
        <div class="box">
          <v-form ref="formRef" v-model="isValid" @submit.prevent="onSubmit" @keydown.enter="onSubmit">
            <v-text-field v-model.trim="username" :label="t('username') || 'Username'" autocomplete="username" variant="underlined" class="mb-4" :rules="[rules.required]" />
            <v-text-field
              v-model="password"
              :label="t('password') || 'Password'"
              :type="showPassword ? 'text' : 'password'"
              :append-inner-icon="showPassword ? 'mdi-eye-off' : 'mdi-eye'"
              autocomplete="current-password"
              variant="underlined"
              :rules="[rules.required]"
              @click:append-inner="showPassword = !showPassword"
              class="mb-6"
            />
            <v-btn type="submit" block size="large" flat rounded="sm" color="primary" :loading="loading" :disabled="!isValid || loading">
              {{ t('login') }}
            </v-btn>
          </v-form>
        </div>
        <p class="side__meta">{{ t('mos portal') }} · {{ hostname }}</p>
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';
import { useI18n } from 'vue-i18n';
import { useTheme } from 'vuetify';
import { useRoute, useRouter } from 'vue-router';
import { showSnackbarError, showSnackbarSuccess } from '@/composables/snackbar';
import { useAuth } from '@/composables/useAuth';
import { useAppearance } from '@/composables/useAppearance';
import mosWhite from '/mos_white.png';

const { t } = useI18n();
const theme = useTheme();
const route = useRoute();
const router = useRouter();
const { mfaToken, startSession, resolveRedirect } = useAuth();
const { applyUser } = useAppearance();
const username = ref('');
const password = ref('');
const showPassword = ref(false);
const loading = ref(false);
const isValid = ref(false);
const formRef = ref(null);

const isDark = computed(() => theme.global.current.value.dark);

const hostname = window.location.hostname;

const ledStates = ['off', 'on', 'off', 'off', 'pulse', 'on', 'off', 'off', 'on', 'off', 'pulse', 'off', 'off', 'on', 'off', 'on'];
const bays = ledStates.map((state, i) => ({
  id: i,
  state,
  delay: `${((i * 7) % 11) * 0.45}s`,
  duration: `${2.4 + ((i * 5) % 7) * 0.35}s`,
}));

const rules = {
  required: (v) => !!v || v === 0 || t('required') || 'Required',
};

const onSubmit = async () => {
  const ok = await formRef.value?.validate();
  if (!ok) return;
  await login();
};

const login = async () => {
  try {
    loading.value = true;
    const res = await fetch('/api/v1/auth/login', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ username: username.value, password: password.value }),
    });

    if (!res.ok) {
      const error = await res.json();
      throw new Error(`${t('login failed')}|$| ${error.error || t('unknown error')}`);
    }

    const result = await res.json();

    //MFA required
    if (result.mfa_required) {
      mfaToken.value = result.mfa_token || '';
      await router.push({ name: 'mfa', query: route.query });
      return;
    }

    startSession(result, username.value);
    applyUser(result.user);

    showSnackbarSuccess?.(t('logged in successfully'));

    await router.push(resolveRedirect(route.query.redirect));
  } catch (e) {
    const [userMessage, apiErrorMessage] = (e.message || '').split('|$|');
    showSnackbarError?.(userMessage, apiErrorMessage);
  } finally {
    loading.value = false;
  }
};
</script>

<style scoped>
.login {
  --panel-bg: #123a2c;
  --side-bg: rgb(var(--v-theme-surface));
  min-height: 100vh;
  display: grid;
  grid-template-columns: minmax(340px, 1fr) minmax(0, 2fr);
}
.login--dark {
  --side-bg: color-mix(in srgb, rgb(var(--v-theme-surface)) 70%, black);
}

.panel {
  --panel-fg: 255, 255, 255;
  background: var(--panel-bg);
  color: rgb(var(--panel-fg));
  padding: 48px;
  display: flex;
  flex-direction: column;
  gap: 48px;
}
.panel__logo {
  flex: 0 0 auto;
  margin: 0;
}
.panel__slogan {
  margin-top: auto;
  font-size: clamp(32px, 4.5vw, 64px);
  font-weight: 700;
  line-height: 1.05;
  letter-spacing: -0.02em;
  max-width: 12ch;
}

.bays {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 10px;
  max-width: 560px;
  margin-top: auto;
}
.bay {
  position: relative;
  min-width: 0;
  overflow: hidden;
  aspect-ratio: 4 / 1;
  border: 1px solid rgba(var(--panel-fg), 0.28);
  border-radius: 3px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 12px;
}
.bay__handle {
  width: 38%;
  height: 2px;
  background: rgba(var(--panel-fg), 0.28);
  border-radius: 1px;
}
.led {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: rgba(var(--panel-fg), 0.18);
}
.led.on {
  background: #7be0a4;
}
.led.pulse {
  background: #7be0a4;
  animation: breathe ease-in-out infinite;
}

@keyframes breathe {
  0%,
  100% {
    opacity: 0.2;
  }
  50% {
    opacity: 1;
  }
}

.side {
  --side-pad: clamp(32px, 6vw, 96px);
  position: relative;
  background: var(--side-bg);
  display: flex;
  align-items: center;
  padding: 48px var(--side-pad);
}
.box {
  border: 1px solid rgba(var(--v-theme-on-surface), 0.16);
  border-radius: 6px;
  padding: 28px 28px 24px;
}
.side__inner {
  position: relative;
  width: 100%;
  max-width: 360px;
}
.eyebrow {
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  opacity: 0.7;
  margin-bottom: 32px;
}
.side__meta {
  margin-top: 40px;
  font-family: ui-monospace, 'SF Mono', Menlo, Consolas, monospace;
  font-size: 12px;
  opacity: 0.5;
}

@media (max-width: 799px) {
  .login {
    grid-template-columns: minmax(0, 1fr);
    grid-template-rows: auto 1fr;
  }
  .panel {
    padding: 28px 24px 32px;
    gap: 24px;
  }
  .panel__logo {
    width: 88px;
  }
  .panel__slogan {
    margin-top: 0;
    font-size: 28px;
    max-width: none;
  }
  .bays {
    grid-template-columns: repeat(8, minmax(0, 1fr));
    gap: 6px;
    margin-top: 0;
    max-width: none;
    order: 3;
  }
  .panel__slogan {
    order: 2;
  }
  .bay {
    aspect-ratio: 1 / 2;
    flex-direction: column;
    justify-content: space-between;
    padding: 8px 0;
  }
  .bay:nth-child(n + 9) {
    display: none;
  }
  .bay__handle {
    width: 2px;
    height: 38%;
  }
  .side {
    align-items: flex-start;
    padding: 32px 24px 40px;
  }

  .side__inner {
    max-width: 440px;
    margin: 0 auto;
  }
  .box {
    padding: 20px 20px 18px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .led.pulse {
    animation: none;
  }
}
</style>
