<script setup lang="ts">
import SiteHeader from '@/components/SiteHeader.vue';
import { http } from '@/services/http.service';
import { onMounted, ref } from 'vue';

const categories = ref<any>([]);

const getData = async () => {
    const response = await http.get('/v1/categories');
    categories.value = response.data
};

onMounted(() => {
    getData();
})
</script>

<template>
  <SiteHeader/>
  <div class="max-w-screen-xl p-4 mx-auto">
    <h1 class="text-4xl mb-24">Categories</h1>
    <ul>
        <li v-for="category in categories" :key="category.id">
            {{ category.id }} {{ category.name }}
        </li>
    </ul>
  </div>
</template>