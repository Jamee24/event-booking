<template>
  <SectionCard>
    <div class="flex justify-between">
      <div class="flex space-x-2">
        <p>{{ title }}</p>
        <p><component :is="icon" :class="{ 'animate-spin': pending }" /></p>
      </div>
      <Button variant="danger" @click="$emit('cancelled')">Cancel</Button>
    </div>
  </SectionCard>
</template>

<script setup>
import SectionCard from './SectionCard.vue'
import Button from './Button.vue'
import { LoaderCircle, Check } from 'lucide-vue-next'
import { computed } from 'vue'

const props = defineProps({
  title: String,
  status: String,
})

const pending = computed(() => props.status === 'pending')
const icon = computed(() => (pending.value ? LoaderCircle : Check))

defineEmits(['cancelled'])
</script>
