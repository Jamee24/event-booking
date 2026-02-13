<template>
    <SectionCard>
        <template #header>
            {{ title }}
        </template>
        {{ when }}
        <template #footer>
            <div class="space-y-4">
                <p>{{ description }}</p>
                <div class="flex justify-end">
                    <Button @click="$emit('register')"><pre>Registered!</pre></Button>
                </div>
            </div>
        </template>
    </SectionCard>
</template>

<script setup>
    import Button from './Button.vue';
    import SectionCard from './SectionCard.vue';
    defineProps({
        title: String,
        when: String,
        description: String
    });
    defineEmits(['register']);
</script>