<script setup lang="ts">
import SteamLogo from '~/components/steam-logo.vue';
import BigScreenMenuNavbarButton from './big-screen-menu-navbar-button.vue';
import GreenButton from '~/components/buttons/green-button.vue';
import TextButton from '~/components/buttons/text-button.vue';
import TextButtonWithRightIcon from '~/components/buttons/text-button-with-right-icon.vue';
</script>

<template>
    BIG SCREEN
    <!-- FIRST MENU -->
    <div class="flex justify-center align-center bg-[#171d25]">
        <div class="w-300  flex justify-end align-center p-2 gap-2">
            <GreenButton text="Install Steam" />
            <TextButton text="sign in"></TextButton>
            <div>
                <p class="text-[#53555a] text-center mt-1.25">|</p>
            </div>
            <TextButtonWithRightIcon text="language" icon-text="picon:down"></TextButtonWithRightIcon>
        </div>
    </div>
    <!-- SECOND MENU -->
    <div class="flex justify-start items-center p-2 gap-2 bg-[#171d25] h-18.75">
        <div class="flex items-center justify-center">
            <SteamLogo/>
        </div>
        <div class="text-white pl-20 flex justify-around items-center gap-5">
            <div>
                <BigScreenMenuNavbarButton text="store" :is-active="true" />
            </div>
            <div>
                <BigScreenMenuNavbarButton text="community" />
            </div>
            <div>
                <BigScreenMenuNavbarButton text="about" />
            </div>
            <div>
                <BigScreenMenuNavbarButton text="support" />
            </div>
        </div>
    </div>
</template>
