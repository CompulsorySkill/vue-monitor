<script lang="ts">
import { defineComponent } from 'vue'

export default defineComponent({
  name: 'DockSampleComponent',
  inject: ['vu3ProvideInjectEvidenceTestMessage'],
  props: {
    params: {
      type: Object,
      required: true,
    },
  },
  data() {
    return {
      title: '',
      message: this.vu3ProvideInjectEvidenceTestMessage ?? 'not found',
    }
  },
  mounted() {
    const disposable = this.params.api.onDidTitleChange(() => {
      this.title = this.params.api.title
    })
    this.title = this.params.api.title

    return () => {
      disposable.dispose()
    }
  },
})
</script>

<template>
  <h3>Hello Dockview</h3>
  <div>{{ title }}</div>
  <div>{{ message }}</div>
</template>
