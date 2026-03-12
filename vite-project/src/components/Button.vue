<template>
  <button class="btn" :class="customClass">{{ text }}</button>
</template>

<script setup>
  defineProps(['text', 'customClass'])
</script>

<style scoped>
.btn {
  border-radius: 10px;
  border: 3px solid var(--call-color);
  background: var(--btn-bg);
  color: var(--primary-color);
  font-family: var(--font);
  font-size: 16px;
  font-style: normal;
  font-weight: 600;
  line-height: normal;
  letter-spacing: 0.8px;
}
</style>