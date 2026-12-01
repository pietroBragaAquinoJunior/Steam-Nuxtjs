<template>
    <button class="hover:text-white hover:cursor-pointer text-[#919195] text-xs">{{ props.text }}</button>
</template>

<script lang="ts" setup>
const props = defineProps(['text'])
</script>
