<!-- app.vue -->
<template>
  <UApp :ui="{ strategy: 'override' }" class="dark bg-gray-900 text-white min-h-screen">
    <!-- ヘッダー -->
    <header class="border-b border-gray-700 head">
      <UContainer class="flex justify-between">
        <img src="/Purge_TAMC.png" alt="" class="top-icn">
        <nav class="burger-menu-parent">
          <UDropdownMenu :items="dropdownItems" class="burger-menu">
            <UButton icon="i-lucide-menu" color="neutral" variant="ghost" size="xl" class="burger-menu-btn"/>
          </UDropdownMenu>
        </nav>
      </UContainer>
    </header>

    <!-- メインコンテンツ -->
    <main>
      <UContainer class="py-8 border border-gray-700 mt-8 rounded-lg container">
        <NuxtPage />
        
      </UContainer>
    </main>
  </UApp>
</template>

<script lang="ts" setup>
import type {DropdownMenuItem} from '@nuxt/ui';

const dropdownItems: Ref<DropdownMenuItem[][]> = ref([
  [{ label: 'Profile', icon: 'user', to: '/' }],
  [{ label: 'Settings', icon: 'cog', to: '/' }],
  [{ label: 'Logout', icon: 'logout', to: '/' }],
]);

onMounted(() => {
  console.log(document.URL.toString());
});



</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@100..900&display=swap');
@import "tailwindcss";
@import "@nuxt/ui";

* {
  font-family: "Noto Sans JP", sans-serif;
}

.top-icn {
  height: 7vh;
  margin: 3vh 3vw;
}

.head {
  width: 100%;
  background-image: url('/header_bg2.png');
  background-size: cover;

}

.head > div {
  width: 100%;
}

.head > * {
  margin: 0;
  padding: 0;
}

.container {
  width: 90%;
  height: 500px;
}

.burger-menu {
  height: 100%;
  width: 10vw;
  justify-content: center;
}

.burger-menu > span {
  width: 10vw;
}

.burger-menu-btn:hover {
  background-color: #516e97;
  margin: 0;
  padding: 0;
}



</style>