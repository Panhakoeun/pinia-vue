<template>
  <div class="section">
    <div :class="theme.darkMode ? 'dark' : 'light'">
      <h2>
        {{ theme.darkMode ? ' Dark Mode' : ' Light Mode' }}
      </h2>

      <br />

      <button @click="theme.toggleTheme()">Switch Theme</button>
    </div>
  </div>
</template>

<script setup>
import { useThemeStore } from '../stores/themeStore'

const theme = useThemeStore()
</script>

<style>
.light {
  background: white;
  color: black;
  padding: 20px;
}

.dark {
  background: black;
  color: white;
  padding: 20px;
}
</style>
