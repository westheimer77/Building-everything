<template>  
  <hr class="hr" :style="{width: size}">
</template>

<script setup>  
defineProps(['size'])
</script>

<style scoped> 
  .hr {
    height: 3px; 
    background-color: var(--call-color); 
    border: none; 
    transform: none; 
  }
</style>