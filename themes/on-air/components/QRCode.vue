<script setup lang="ts">
import * as QRCode from 'qrcode'
import { ref, watchEffect } from 'vue'

const props = defineProps<{
  text: string
}>()

const svg = ref('')

// An SVG stays sharp on a projector and in exported PDFs, where a scaled-up canvas would blur
watchEffect(async () => {
  svg.value = await QRCode.toString(props.text, { type: 'svg', margin: 2 })
})
</script>

<template>
  <div class="oa-qrcode" v-html="svg" />
</template>
