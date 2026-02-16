<script setup lang="ts">
import { RouterLink, RouterView } from 'vue-router';
import { onMounted } from 'vue';
import { initFlowbite} from 'flowbite';
import ToastPlugin from 'vue-toast-notification';

onMounted(() => {
  initFlowbite();
})
</script>

<template>

  <RouterView />
</template>

<style scoped>

</style>
