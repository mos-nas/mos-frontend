<template>
  <v-menu>
    <template #activator="{ props: menuProps }">
      <slot name="activator" :props="menuProps" />
    </template>

    <v-list>
      <v-list-item v-if="vm.state !== 'running'" @click="emit('start', vm)">
        <template #prepend><v-icon>mdi-play-circle</v-icon></template>
        <v-list-item-title>{{ $t('start') }}</v-list-item-title>
      </v-list-item>
      <v-list-item v-if="vm.state !== 'running'" @click="emit('start-vnc', vm)">
        <template #prepend><v-icon>mdi-play-circle</v-icon></template>
        <v-list-item-title>{{ $t('start & vnc') }}</v-list-item-title>
      </v-list-item>
      <v-list-item v-if="vm.state === 'running' && vm.vncPort" @click="emit('vnc', vm)">
        <template #prepend><v-icon>mdi-monitor</v-icon></template>
        <v-list-item-title>{{ $t('vnc console') }}</v-list-item-title>
      </v-list-item>
      <v-divider v-if="vm.state === 'running' && vm.vncPort" />
      <v-list-item v-if="vm.state === 'running'" @click="emit('stop', vm)">
        <template #prepend><v-icon>mdi-stop-circle</v-icon></template>
        <v-list-item-title>{{ $t('stop') }}</v-list-item-title>
      </v-list-item>
      <v-list-item v-if="vm.state === 'running'" @click="emit('kill', vm)">
        <template #prepend><v-icon>mdi-close-octagon</v-icon></template>
        <v-list-item-title>{{ $t('kill') }}</v-list-item-title>
      </v-list-item>
      <v-list-item v-if="vm.state === 'running'" @click="emit('restart', vm)">
        <template #prepend><v-icon>mdi-restart</v-icon></template>
        <v-list-item-title>{{ $t('restart') }}</v-list-item-title>
      </v-list-item>
      <v-list-item v-if="vm.state === 'running'" @click="emit('reset', vm)">
        <template #prepend><v-icon>mdi-cached</v-icon></template>
        <v-list-item-title>{{ $t('reset') }}</v-list-item-title>
      </v-list-item>
      <v-divider v-if="vm.state !== 'running'" />
      <v-list-item v-if="vm.state !== 'running'" @click="emit('edit', vm)">
        <template #prepend><v-icon>mdi-pencil</v-icon></template>
        <v-list-item-title>{{ $t('edit vm') }}</v-list-item-title>
      </v-list-item>
      <v-list-item v-if="vm.state !== 'running'" @click="emit('xml', vm)">
        <template #prepend><v-icon>mdi-text-box-edit</v-icon></template>
        <v-list-item-title>{{ $t('edit xml') }}</v-list-item-title>
      </v-list-item>
      <v-list-item v-if="vm.state !== 'running'" @click="emit('delete', vm)">
        <template #prepend><v-icon>mdi-delete-forever</v-icon></template>
        <v-list-item-title>{{ $t('delete') }}</v-list-item-title>
      </v-list-item>
    </v-list>
  </v-menu>
</template>

<script setup>
defineProps({
  vm: { type: Object, required: true },
});

const emit = defineEmits(['start', 'start-vnc', 'vnc', 'stop', 'kill', 'restart', 'reset', 'edit', 'xml', 'delete']);
</script>
