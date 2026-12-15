<script setup lang="ts">
import * as QRCode from 'qrcode'
import { ref, watchEffect } from 'vue'

const props = withDefaults(defineProps<{
  text: string
  caption?: string
  captionSide?: 'top' | 'bottom' | 'left' | 'right'
}>(), {
  captionSide: 'bottom',
})

const svg = ref('')

// An SVG stays sharp on a projector and in exported PDFs, where a scaled-up canvas would blur
watchEffect(async () => {
  svg.value = await QRCode.toString(props.text, { type: 'svg', margin: 2 })
})
</script>

<template>
  <figure class="oa-qrcode" :class="`oa-qrcode-caption-${captionSide}`">
    <div class="oa-qrcode-code" v-html="svg" />
    <figcaption v-if="caption">{{ caption }}</figcaption>
  </figure>
</template>
