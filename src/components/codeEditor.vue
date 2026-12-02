<template>
  <div ref="editorContainer" class="code-editor-wrapper" :style="{ height }"></div>
</template>

<script setup>
import { ref, watch, onMounted, onUnmounted } from 'vue';
import { useTheme } from 'vuetify';
import { EditorView, basicSetup } from 'codemirror';
import { EditorState } from '@codemirror/state';
import { oneDark } from '@codemirror/theme-one-dark';

const props = defineProps({
  modelValue: { type: String, default: '' },
  height: { type: String, default: '250px' },
});
const emit = defineEmits(['update:modelValue']);

const theme = useTheme();
const editorContainer = ref(null);
let editorView = null;

const createEditor = () => {
  if (!editorContainer.value) return;
  const extensions = [
    basicSetup,
    EditorView.updateListener.of((update) => {
      if (update.docChanged) emit('update:modelValue', update.state.doc.toString());
    }),
    EditorView.lineWrapping,
  ];
  if (theme.global.current.value.dark) extensions.push(oneDark);

  editorView = new EditorView({
    state: EditorState.create({ doc: props.modelValue || '', extensions }),
    parent: editorContainer.value,
  });
};

const destroyEditor = () => {
  editorView?.destroy();
  editorView = null;
};

watch(
  () => props.modelValue,
  (val) => {
    if (!editorView) return;
    const current = editorView.state.doc.toString();
    if ((val ?? '') !== current) {
      editorView.dispatch({ changes: { from: 0, to: current.length, insert: val ?? '' } });
    }
  }
);

watch(
  () => theme.global.current.value.dark,
  () => {
    destroyEditor();
    createEditor();
  }
);

onMounted(createEditor);
onUnmounted(destroyEditor);
</script>

<style scoped>
.code-editor-wrapper {
  width: 100%;
  border: 1px solid rgba(var(--v-border-color), var(--v-border-opacity));
  border-radius: 4px;
  overflow: auto;
  background: rgb(var(--v-theme-surface));
  margin-bottom: 12px;
}

.code-editor-wrapper :deep(.cm-editor) {
  height: 100%;
  overflow: auto !important;
}

.code-editor-wrapper :deep(.cm-scroller) {
  font-family: Consolas, Monaco, 'Courier New', monospace;
  font-size: 14px;
  line-height: 1.6;
}
</style>
