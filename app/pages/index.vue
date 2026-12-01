<script setup lang="ts">
import { useWindowSize } from '@vueuse/core'
import BigScreenTopMenu from '~/components/menus/big/big-screen-top-menu.vue';
import MediumScreenTopMenu from '~/components/menus/medium-screen-top-menu.vue';
import SmallScreenTopMenu from '~/components/menus/small-screen-top-menu.vue';
const { width } = useWindowSize()
</script>

<template>
    <BigScreenTopMenu v-if="width > 930" />
    <MediumScreenTopMenu v-if="width >= 730 && width < 930" />
    <SmallScreenTopMenu v-if="width < 730" />
</template>