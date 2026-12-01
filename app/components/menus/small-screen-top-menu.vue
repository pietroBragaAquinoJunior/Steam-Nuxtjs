<script setup lang="ts">
import Search from '~/components/search.vue';
import { useWindowSize } from '@vueuse/core'
</script>

<template>
    SMALL SCREEN
    <div>
        <div class="h-15 bg-[#171a21] flex items-center p-2 gap-5">
            <div>
                <Icon name="rivet-icons:menu" class="text-white mb-[-5.5px]" size="30px" />
            </div>
            <div class="flex items-center flex-1" >
                <Search />
            </div>
        </div>
        <div class="h-8 bg-[#1d2531]">

        </div>
    </div>
</template>