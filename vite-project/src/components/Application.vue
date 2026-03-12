<template>
  <section class="application">
    <div class="aplication__background">
      <Container>
        <div class="application__content">
          <div class="application__form">
            <Form></Form>
          </div>
          <figure class="application__media">
            <img :src="appl" alt="" class="application__img">
          </figure>
        </div>
      </Container>
    </div>
  </section>
</template>

<script setup>
import Container from './Container.vue';
import Form from './Form.vue';
import appl from '../assets/img/appl.webp'

</script>

<style>
.application {
  margin-top: 111px;
}

.aplication__background {
  background: url('../assets/img/Rectangle-47.webp')  50% / cover no-repeat;
  width: 100%;
  height: 603px;
}

.application__content {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 44px;
}

.application__form {
  width: 390px;
  height: 468px;
}

.application__media {
  width: 608px;
  height: 603px;
  position: relative;
  bottom: 70px;
}

.application__img {
  width: 608px;
  height: 672px;
  flex-shrink: 0;
}

@media(min-width: 1024px) and (max-width: 1050px) {
  .application__content {
    gap: 20px;
  }
}

@media(max-width: 1024px) {
  .application__media {
    display: none;
  }

  .aplication__background {
    display: flex;
    align-items: center;
  }

  .application__content {
    gap: 0px;
  }
}

@media(max-width: 345px) {
  .application__form {
    width: 320px;
  }
}
</style>