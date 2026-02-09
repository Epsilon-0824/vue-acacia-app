<script setup lang="ts">
import SiteHeader from '@/components/SiteHeader.vue';
import { reactive, ref } from 'vue';

  const title = reactive({message: 'Hello Vue'});
  const myAlt = 'NestJS';
  const myImg = 'https://placehold.co/150';
  const isLogin = ref(true);

  const handleClick  = () => {
    // alert('Hello Click Event');
    isLogin.value = !isLogin.value;
  }
</script>

<template>
  <SiteHeader/>
  <div class="max-w-screen-xl p-4 mx-auto">
    <h1>{{title.message.toUpperCase()}}</h1>
    <p v-if="isLogin">Welcome</p>
    <p>{{ new Date().toLocaleDateString() }}</p>
    <p><img :src="myImg" :alt="myAlt"></p>
    <button @click="handleClick">Click Me</button>
  </div>
</template>



