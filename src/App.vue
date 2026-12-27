<script setup>
import { onMounted, ref } from 'vue';
import http from './api/http';

const health = ref(null);
const errorMsg = ref('');

onMounted(async () => {
  try {
    const response = await http.get('/health');
    health.value = response.data;
  } catch (err) {
    errorMsg.value = 'Gagal terhubung ke backend API.';
  }
});
</script>

<template>
  <div class="container py-5">
    <h1 class="h3 mb-3">Sistem Manajemen Aset &amp; Inventaris</h1>
    <div v-if="health" class="alert alert-success">
      Backend terhubung: <strong>{{ health.status }}</strong> (DB: {{ health.database }})
    </div>
    <div v-else-if="errorMsg" class="alert alert-danger">
      {{ errorMsg }}
    </div>
    <div v-else class="alert alert-secondary">
      Memeriksa koneksi API...
    </div>
  </div>
</template>
