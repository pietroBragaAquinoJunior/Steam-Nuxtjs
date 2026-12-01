<script lang="ts" setup>

const props = defineProps(['text','isActive'])
</script>

<template>
    <button v-if="props.isActive" class="uppercase text-[#459de0] font-bold hover:cursor-pointer underline">{{ text }}</button>
    <button v-else class="uppercase text-[#e6e5e5] font-semibold hover:cursor-pointer hover:text-white">{{ text }}</button>
</template>