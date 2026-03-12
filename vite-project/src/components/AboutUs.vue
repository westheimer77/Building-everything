<template>
  <section class="aboutUs">
    <Container>
      <div class="aboutUs__content">
        <div class="aboutUs__info">
          <h3 class="aboutUs__title">О НАС</h3>
          <ul class="aboutUs__list">
            <li class="aboutUs__item">
              Качественное проведение работ
            </li>
            <li class="aboutUs__item">
              Обсуждение работы на каждом этапе
            </li>
            <li class="aboutUs__item">
              Профессиональный инструмент
            </li>
            <li class="aboutUs__item">
              Начинаем работу без аванса
            </li>
            <li class="aboutUs__item">
              Доступные цены
            </li>
          </ul>
        </div>
        <div class="aboutUs__media">
          <div class="aboutUs__wrapper">
            <p class="aboutUs__description">более</p>
            <transition
            name="fade"
            mode="out-in">
              <p class="aboutUs__advantage" :key="currentItem.num">{{ currentItem.num }}</p>
            </transition>
            <transition
            name="fade"
            mode="out-in">
              <p class="aboutUs__description" :key="currentItem.desc">{{ currentItem.desc }}</p>
            </transition>
          </div>
        </div>
      </div>
    </Container>
  </section>
</template>

<script setup>
import Container from '../components/Container.vue'
import { ref, onUnmounted, computed, onMounted } from 'vue'

const info = ref(
  [{
    id: 1,
    num: 15,
    desc: 'лет успешной работы'
  },
  {
    id: 2,
    num: 1000,
    desc: 'м2 готовых объектов'
  },
  {
    id: 3,
    num: 500,
    desc: 'довольных клиентов'
  }

  ]
)

const currentIndex = ref(0);
let intervalId = null;


const autoPlay = () => {
  if (currentIndex.value >= info.value.length - 1) {
    currentIndex.value = 0;
  } else {
    currentIndex.value++ 
  }
}


onMounted(() => {
  intervalId = setInterval(autoPlay, 3000)
})

onUnmounted(() => {
  if (intervalId) clearInterval(intervalId)
})

const currentItem = computed(() => info.value[currentIndex.value]);
</script>

<style>
.aboutUs {
  margin-top: 128px;
  width: 100%;
  height: 520px;
  background-image: url('../assets/img/aboutus.webp') ;
  background-color: rgba(0, 0, 0, 0.85); 
  background-blend-mode: multiply; 
}

.aboutUs__content {
  height: 520px;
  display: flex;
  align-items: center;
  gap: 225px;
}

.aboutUs__info {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 48px;
}

.aboutUs__title {
  color: var(--call-color);
  font-size: 70px;
  font-style: normal;
  font-weight: 400;
  line-height: normal;
  letter-spacing: 3.5px;
}

.aboutUs__list {
  list-style-type: none;
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.aboutUs__item {
  border-bottom: 2px solid var(--call-color);
  width: 488px;
  color: var(--primary-color);
  font-size: 20px;
  font-style: normal;
  font-weight: 500;
  line-height: normal;
  letter-spacing: 1px;
  padding-bottom: 12px;
}

.aboutUs__media {
  width: 320px;
  height: 320px;
  border-radius: 320px;
  border: 3px solid var(--call-color);
  background: rgba(196, 196, 196, 0.00);
}

.aboutUs__wrapper {
  height: 100%;
  width: 100%;
  display: flex;
  flex-direction: column;
  justify-content: space-evenly;
  align-items: center;
  padding-bottom: 30px;
}

.aboutUs__description {
  color: var(--primary-color);
  font-size: 18px;
  font-style: normal;
  font-weight: 400;
  line-height: normal;
  letter-spacing: 0.9px;
  }

.aboutUs__advantage {
  color: var(--call-color);
  font-size: 100px;
  font-style: normal;
  font-weight: 700;
  line-height: normal;
  letter-spacing: 5px;
}


@media(max-width: 1270px) {
  .aboutUs__content {
    flex-direction: column;
    height: auto;
  }

  .aboutUs {
    height: auto;
  }
}

@media(max-width: 500px) {
  .aboutUs__item {
    width: auto;
  }
}
</style>