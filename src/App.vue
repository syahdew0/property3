<template>
  <div id="app" class="min-h-screen flex flex-col">
    <NavbarApp :settings="siteInfo" />
    <main class="flex-1">
      <router-view />
    </main>
    <FooterPage :settings="siteInfo" />
  </div>
</template>

<script setup>
import { inject } from 'vue';
import NavbarApp from '@/components/NavbarApp.vue';
import FooterPage from '@/components/FooterPage.vue';

const siteInfo = inject('siteInfo', {});
</script>

<style>
#app {
  font-family: 'Inter', system-ui, -apple-system, sans-serif;
}
</style>
