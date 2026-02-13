<template>
  <SectionCard>
    <div class="space-y-4 items-center flex flex-col">
      <div class="text-red-500"><slot></slot></div>
      <Button @click="retry" v-if="retry">Retry now.</Button>
    </div>
  </SectionCard>
</template>

<script setup>
import Button from './Button.vue'
import SectionCard from './SectionCard.vue'

defineProps({
  retry: {
    type: Function,
    required: false,
  },
})
</script>
