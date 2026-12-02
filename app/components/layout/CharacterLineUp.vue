<script setup lang="ts">
const { t } = useShopI18n()
const art = usePublicAsset('/art/characters-line-up.png')
</script>

<template>
  <div class="relative z-10 -mb-5 px-4 pt-8 sm:-mb-6 sm:px-6 sm:pt-10">
    <img
      class="mx-auto w-full max-w-4xl object-contain"
      :src="art"
      :alt="t('footer.lineUpAlt')"
      width="2427"
      height="572"
      decoding="async"
      loading="lazy"
    >
  </div>
</template>
