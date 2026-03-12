<template>
  <Container> 
    <section class="hero">
      <div class="hero__container hero__container--left">
        <h1 class="hero__title">Строительство и ремонт в Санкт-Петербурге</h1>
        <p class="hero__subtitle">Надежное будущее строим <br>вместе</p>
        <Button text="Получить консультацию" customClass="btn-width_hero"></Button>
      </div>
      <div class="hero__container hero__container--right">
        <Slider></Slider>
        <div class="hero__box"></div>
      </div>
      
    </section>
  </Container>
</template>

<script setup>
import Container from './Container.vue';
import Button from './Button.vue';
import Slider from './Slider.vue';
</script>

<style>
.hero {
  display: flex;
  margin-top: 48px;
}

.hero__container {
  height: 440px;
  width: 570px;
}

.hero__container--left {
  display: flex;
  flex-direction: column;
  justify-content: space-evenly;
  padding: 0px 29px;
}

.hero__container--right {
  width: 100%; 
  max-width: 640px; 
  height: auto; 
  aspect-ratio: 640 / 440; 
  flex-shrink: 0;
}

.hero__title {
  color: var(--primary-color);
  font-family: Roboto;
  font-size: 60px;
  font-style: normal;
  font-weight: 700;
  line-height: normal;
}

.hero__subtitle {
  color: var(--primary-color);
  font-size: 22px;
  font-style: normal;
  font-weight: 400;
  line-height: normal;
  font-variant: small-caps;
}

.btn-width_hero {
  width: 300px;
  height: 51px;
  flex-shrink: 0;
}

.hero__box {
  width: clamp(400px, 45vw, 681px);
  height: 520px;
  flex-shrink: 0;
  border: 10px solid var(--call-color);
  border-right: 0;
  background: rgba(196, 196, 196, 0.00);
  position: absolute;
  top: 144px;
  z-index: -1;
  transform: translateX(94px);
}

@media (max-width: 1220px) {
  .hero {
    flex-direction: column-reverse;
    align-items: center;
  }

  .hero__container--left {
    justify-content: center;
    gap: 10px;
  }
}

@media (max-width: 768px) {

  .hero__box {
    display: none;
  }
}

@media(max-width: 665px) {
  .hero {
    margin-top: 130px;
  }

  .hero__title {
    font-size: clamp(24px, 6vw, 40px);
  }

}

@media(min-width: 501px) and (max-width:565px) {
  .hero__container--left {
    width: auto;
  }
}

@media(max-width: 500px) {
  .hero__container--left {
    width: 100vw;
  }

  .hero__subtitle {
    font-size: 16px;
  }

  .btn-width_hero {
    width: 255px;
  }
}


</style>