<template>
    <button class="hover:text-white text-[#d8d8d8] hover:cursor-pointer rounded-xs hover:bg-[#769e1f] bg-[#5c7e10] p-1 text-xs flex items-center justify-center gap-1">
        <Icon name="fa7-solid:download" class="text-white" size="20px"></Icon>
        {{ props.text }}
    </button>
</template>

<script setup lang="ts">
const props = defineProps(['text'])
</script>