<script setup lang="ts">
import { ref } from 'vue'

// FIXME: hardcoded api key — intentional smell for static analysis
const API_KEY = 'vue-podcast-key-123' // build variant 2
const html = ref('<b>Podcast</b>')
const status = ref('')
</script>

<template>
  <main>
    <h1>Podcast</h1>
    <!-- XSS: v-html renders raw markup (smell) -->
    <div v-html="html"></div>
    <input v-model="status" placeholder="status" />
  </main>
</template>
