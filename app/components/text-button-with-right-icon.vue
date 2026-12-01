<template>
    <button class="hover:text-white hover:cursor-pointer text-[#919195] text-xs flex items-center justify-center gap-2">
        <p>{{ props.text }}</p>
        <Icon :name="props.iconText" class="text-[#919195] mb-[-5.5px] -mt-1.25" size="10px" />
    </button>
</template>

<script lang="ts" setup>
const props = defineProps(['text', 'iconText'])
</script>
