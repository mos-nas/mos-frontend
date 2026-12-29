<template>
  <!-- Folded when there are more than a few, so the fields below stay in reach -->
  <v-expansion-panels v-if="suggestions.length" v-model="open" class="mb-6">
    <v-expansion-panel value="suggested">
      <v-expansion-panel-title>{{ $t('suggested sensors') }} ({{ suggestions.length }})</v-expansion-panel-title>
      <v-expansion-panel-text>
        <div class="text-body-2 mb-2">{{ $t('suggested sensors hint') }}</div>
        <template v-for="group in groups" :key="group.type">
          <div class="text-subtitle-2 mt-3">{{ $t(group.type) }}</div>
          <v-row v-for="item in group.items" :key="item.source" dense align="center">
            <v-col cols="auto">
              <v-checkbox-btn v-model="item.selected" :aria-label="item.name" />
            </v-col>
            <!-- in a narrow dialog the value goes to the next line, so the name stays readable -->
            <v-col style="min-width: 150px">
              <v-text-field v-model="item.name" :aria-label="`${$t('name')}: ${item.source}`" density="compact" variant="outlined" hide-details />
            </v-col>
            <v-col cols="auto" class="ms-auto text-right" style="min-width: 90px">{{ item.value }} {{ item.unit }}</v-col>
            <v-col cols="12" sm="4" class="text-caption text-medium-emphasis">{{ item.chip }} · {{ item.feature }}</v-col>
          </v-row>
        </template>
        <div class="d-flex justify-end mt-3">
          <v-btn :disabled="!selected.length" :loading="adding" variant="tonal" color="onPrimary" @click="addSelected">
            {{ $t('add selected sensors', { count: selected.length }) }}
          </v-btn>
        </div>
      </v-expansion-panel-text>
    </v-expansion-panel>
  </v-expansion-panels>
</template>

<script setup>
import { computed, onMounted, ref, watch } from 'vue';
import { useI18n } from 'vue-i18n';
import { showSnackbarError, showSnackbarSuccess } from '@/composables/snackbar';

// Part of the Create Sensor dialog: mounted, and so loaded, each time the dialog opens
const emit = defineEmits(['added', 'listed', 'ticked']);
const { t } = useI18n();

const suggestions = ref([]);
const adding = ref(false);
const open = ref(undefined);

const selected = computed(() => suggestions.value.filter((s) => s.selected));
const groups = computed(() =>
  ['fan', 'temperature']
    .map((type) => ({ type, items: suggestions.value.filter((s) => s.type === type) }))
    .filter((group) => group.items.length),
);

async function load() {
  try {
    const res = await fetch('/api/v1/mos/sensors/detected', {
      headers: { Authorization: 'Bearer ' + localStorage.getItem('authToken') },
    });
    // An API without this route: the dialog stays as it is
    if (res.status === 404) return;
    if (!res.ok) throw new Error((await res.json().catch(() => ({}))).error || t('unknown error'));

    const data = await res.json();
    if (!suggestions.value.length && data.suggestions.length <= 3) open.value = 'suggested';
    const before = new Map(suggestions.value.map((s) => [s.source, s]));
    suggestions.value = data.suggestions.map((s) => ({
      ...s,
      name: before.get(s.source)?.name ?? s.name,
      selected: before.get(s.source)?.selected ?? false,
    }));
  } catch (e) {
    showSnackbarError(t('suggested sensors could not be loaded'), e.message);
  }
}

async function addSelected() {
  if (selected.value.some((s) => !s.name.trim())) {
    showSnackbarError(t('name is required'));
    return;
  }

  adding.value = true;
  try {
    const res = await fetch('/api/v1/mos/sensors', {
      method: 'POST',
      headers: {
        Authorization: 'Bearer ' + localStorage.getItem('authToken'),
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(selected.value.map(({ name, type, subtype, unit, source }) => ({ name: name.trim(), type, subtype, unit, source, enabled: true }))),
    });

    // 201 all created, 207 some, 400 none
    const result = await res.json().catch(() => ({}));
    if (!res.ok || result.errors?.length) {
      showSnackbarError(t('sensor could not be created'), result.errors?.[0]?.error || result.error || t('unknown error'));
    } else {
      showSnackbarSuccess(t('sensor created successfully'));
    }
    if (result.created?.length) {
      const all = result.created.length === selected.value.length;
      emit('added', all);
      if (!all) await load();
    }
  } catch (e) {
    showSnackbarError(t('sensor could not be created'), e.message);
  } finally {
    adding.value = false;
  }
}

watch(() => suggestions.value.length, (count) => emit('listed', count), { immediate: true });
watch(() => selected.value.length, (count) => emit('ticked', count), { immediate: true });
onMounted(load);
</script>
