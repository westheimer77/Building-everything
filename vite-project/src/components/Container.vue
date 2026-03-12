<template>
  <div class="container">
    <slot></slot>
  </div>
</template>

<style>
.container {
  width: 100%;
  max-width: 1440px; 
  margin: 0 auto;
  padding: 0 120px; 
  box-sizing: border-box; 
}

@media (max-width: 1070px) {
  .container {
    padding: 0 20px;
  }

  @media (max-width: 768px) {
    .container {
      container-type: inline-size;
    }
  }
}
</style>