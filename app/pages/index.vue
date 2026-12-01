<script setup lang="ts">
import Search from '~/components/search.vue';
import { useWindowSize } from '@vueuse/core'
import GreenButton from '~/components/green-button.vue';
import TextButton from '~/components/text-button.vue';

const { width } = useWindowSize()

</script>

<template>
    <div v-if="width > 930" class="flex justify-center align-center bg-[#171d25]" >
        <div class="w-300  flex justify-end align-center p-2 gap-2">
            <GreenButton text="Install Steam" />
            <TextButton text="sign in"></TextButton>
            <div>
                <p class="text-[#53555a] text-center mt-1.25">|</p>
            </div>
            <TextButton text="language"></TextButton>
        </div>
    </div>
    <div>
        <div class="h-15 bg-[#171a21] flex items-center p-2 gap-5">
            <div>
                <Icon name="rivet-icons:menu" class="text-white mb-[-5.5px]" size="30px" />
            </div>
            <div class="flex items-center flex-1" v-if="width < 730">
                <Search />
            </div>
            <div class="flex items-center flex-1 justify-center" v-if="width >=730 && width < 930">
                <Icon name="mdi:steam" class="text-white mb-[-5.5px]" size="30px" />
                <p class="text-white font-bold pl-1 text-center">STEAM</p>
            </div>
             <div class="flex items-center flex-1 justify-center" v-if="width > 930">
                <p class="text-white">BIG</p>
            </div>
        </div>
        <div class="h-8 bg-[#1d2531]">

        </div>
    </div>
</template>