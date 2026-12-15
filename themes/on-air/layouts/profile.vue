<script setup lang="ts">
import { resolveAssetUrl } from '@slidev/client'
import { computed } from 'vue'
import PageNumber from '../components/PageNumber.vue'

const props = defineProps<{
  image?: string
}>()

const imageUrl = computed(() => props.image && resolveAssetUrl(props.image))
</script>

<template>
  <div class="slidev-layout profile" :class="{ 'oa-with-image': imageUrl }">
    <slot />
    <img v-if="imageUrl" class="oa-profile-photo" :src="imageUrl" alt="">
    <PageNumber />
  </div>
</template>

<style>
.slidev-layout.profile.oa-with-image {
  padding-right: 496px;
}

.slidev-layout.profile .oa-profile-photo {
  position: absolute;
  top: 56px;
  right: 88px;
  width: 360px;
  height: 360px;
  border-radius: 36px;
  object-fit: cover;
}
</style>
