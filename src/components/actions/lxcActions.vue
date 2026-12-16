<template>
  <v-menu>
    <template #activator="{ props: menuProps }">
      <slot name="activator" :props="menuProps" />
    </template>

    <v-list>
      <v-list-item v-if="checkWebui" :disabled="lxc.invalid_config" @click="emit('webui', lxc)">
        <template #prepend><v-icon>mdi-web</v-icon></template>
        <v-list-item-title>{{ $t('web ui') }}</v-list-item-title>
      </v-list-item>
      <v-list-item v-if="lxc.state === 'running'" :disabled="lxc.invalid_config" @click="emit('terminal', lxc)">
        <template #prepend><v-icon>mdi-console</v-icon></template>
        <v-list-item-title>{{ $t('terminal') }}</v-list-item-title>
      </v-list-item>
      <v-divider />
      <v-list-item v-if="lxc.state !== 'running'" :disabled="lxc.invalid_config" @click="emit('start', lxc)">
        <template #prepend><v-icon>mdi-play-circle</v-icon></template>
        <v-list-item-title>{{ $t('start') }}</v-list-item-title>
      </v-list-item>
      <v-list-item v-if="lxc.state === 'running'" :disabled="lxc.invalid_config" @click="emit('stop', lxc)">
        <template #prepend><v-icon>mdi-stop-circle</v-icon></template>
        <v-list-item-title>{{ $t('stop') }}</v-list-item-title>
      </v-list-item>
      <v-list-item v-if="lxc.state === 'running'" :disabled="lxc.invalid_config" @click="emit('kill', lxc)">
        <template #prepend><v-icon>mdi-close-octagon</v-icon></template>
        <v-list-item-title>{{ $t('kill') }}</v-list-item-title>
      </v-list-item>
      <v-list-item v-if="lxc.state === 'running'" :disabled="lxc.invalid_config" @click="emit('restart', lxc)">
        <template #prepend><v-icon>mdi-restart</v-icon></template>
        <v-list-item-title>{{ $t('restart') }}</v-list-item-title>
      </v-list-item>
      <v-list-item v-if="lxc.state === 'running'" :disabled="lxc.invalid_config" @click="emit('freeze', lxc)">
        <template #prepend><v-icon>mdi-snowflake</v-icon></template>
        <v-list-item-title>{{ $t('freeze') }}</v-list-item-title>
      </v-list-item>
      <v-list-item v-if="lxc.state === 'frozen'" :disabled="lxc.invalid_config" @click="emit('unfreeze', lxc)">
        <template #prepend><v-icon>mdi-snowflake-off</v-icon></template>
        <v-list-item-title>{{ $t('unfreeze') }}</v-list-item-title>
      </v-list-item>
      <v-list-item :disabled="lxc.invalid_config" @click="emit('delete', lxc)">
        <template #prepend><v-icon>mdi-delete</v-icon></template>
        <v-list-item-title>{{ $t('delete') }}</v-list-item-title>
      </v-list-item>
      <v-list-item v-if="lxc.state === 'stopped'" :disabled="lxc.invalid_config" @click="emit('mounts', lxc)">
        <template #prepend><v-icon>mdi-database</v-icon></template>
        <v-list-item-title>{{ $t('mounts') }}</v-list-item-title>
      </v-list-item>
      <v-list-item v-if="lxc.config && lxc.config != ''" @click="emit('config', lxc)">
        <template #prepend><v-icon>mdi-text-box-edit</v-icon></template>
        <v-list-item-title>{{ $t('edit config') }}</v-list-item-title>
      </v-list-item>
    </v-list>
  </v-menu>
</template>

<script setup>
import { computed } from 'vue';

const props = defineProps({
  lxc: { type: Object, required: true },
});

const emit = defineEmits(['webui', 'terminal', 'start', 'stop', 'restart', 'kill', 'freeze', 'unfreeze', 'mounts', 'config', 'delete']);

const checkWebui = computed(() => props.lxc.state === 'running' && !!props.lxc.webui);
</script>
