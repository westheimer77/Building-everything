<template>
  <section class="services">
    <Container>
      <div class="services__header">
        <h2 class="services__title">НАШИ УСЛУГИ</h2>
        <Hr size="300px"></Hr>
      </div>
      <div class="services__content">
        <div class="services__cards">
          <article class="services__card"
          v-for="(chapter, index) in cards"
          :key="chapter.id"
          @click="choiceChapter(chapter.id)"
          :class="{'services__card--active': currentIndex === index}"
          :aria-current="currentIndex === index - 1 ? 'true' : 'false'"
          :aria-label="`Выбрать услугу: ${chapter.name}`"
          :style="{
            background: `linear-gradient(rgb(20 11 11 / 70%), rgba(0, 0, 0, 0.5)), url('${chapter.image}') lightgray 50% / cover no-repeat`
          }">
          <h3 class="services__card-title">{{ chapter.name }}</h3>
          <div class="services__card-img-wrapper"><img :src="chapter.icon" alt=""></div>
        </article>
        </div>
        <div class="services__main-card">
          <article class="services__card services__card--main"
          :style="{
            background: `linear-gradient(rgb(20 11 11 / 50%), rgba(0, 0, 0, 0.5)), url('${cards[currentIndex].image}') lightgray 50% / cover no-repeat`
          }">
            <h3>{{ cards[currentIndex].name }}</h3>
            <div 
            class="services__main-content"
            v-html="cards[currentIndex].text" >
            </div>
          </article>
        </div>
      </div>
      <div class="services__footer">
        <p class="services__footer-paragraph">Для многих ремонт — это что-то вроде стихийного бедствия, но чем тщательнее вы его спланируете, тем проще будет его пережить. А уютная, привлекательная и чистая квартира – это мечта любого человека. </p>
        <h3 class="services__footer-heading">Давайте воплотим Ваши мечты  в реальность!</h3>
      </div>

    </Container>
  </section>
</template>

<script setup>
import Container from '../components/Container.vue';
import finishingWorks from '../assets/img/Отделочные работы.webp';
import buildingHouses from '../assets/img/Строительство домов.webp';
import electrics from '../assets/img/Электрика.webp';
import plumbing from '../assets/img/Сантехника.webp';
import brush from '../assets/img/кисть.svg'
import lamp from '../assets/img/лампа.svg'
import house from '../assets/img/Vector.svg'
import pipes from '../assets/img/иконка сантех.svg'
import Hr from './Hr.vue';
import { ref } from 'vue';


const currentIndex = ref(0)

const cards = ref([
  {
    id: 1,
    name: 'Отделочные работы',
    text: `
      <p>Электромонтажные и сантехнические работы</p>
      <p>Демонтажные работы</p>
      <p>Штукатурные работы</p>
      <p>Малярные работы</p>
      <p>Монтаж ГКЛ</p>
      <p>Облицовка стен и потолков</p>
      <p>Укладка плитки</p>
      <p>Укладка всех видов напольных покрытий</p>
    `,
    image: finishingWorks,
    icon: brush
  },
  {
    id: 2,
    name: 'Строительство домов',
    text: `
      <p>Профессиональная укладка блоков ПГС</p>
      <p>Укладка кирпича</p>
      <p>Укладка пазогребневых плит</p>
      <p>Монтаж плит</p>
      <p>Монтаж перекрытий</p>
      <p>Монтаж балок и перемычек</p>
      <p>Изготовление монолитного пола</p>
      <p>Установка перегородок</p>
      <p>Установка вентиляционных каналов</p>
      <p>Кровельные работы любой сложности</p>
    `,
    image: buildingHouses,
    icon: house
  },
  {
    id: 3,
    name: 'Электрика',
    text: `
      <p>Замена розеток и выключателей</p>
      <p>Перенос розеток и выключателей</p>
      <p>Замена электропроводки</p>
      <p>Сборка электросчетчиков</p>
      <p>Установка электросчетчиков</p>
    `,
    image: electrics,
    icon: lamp
  },
  {
    id: 4,
    name: 'Сантехника',
    text: `
      <p>Замена труб в ванной и туалете</p>
      <p>Замена труб в ванной</p>
      <p>Замена труб на пластиковые</p>
      <p>Монтаж трубопроводов ПВХ</p>
      <p>Демонтаж радиатора отопления</p>
      <p>Перенос и установка счетчиков</p>
      <p>Монтаж и ремонт водопровода</p>
      <p>Монтаж отопления</p>
      <p>Монтаж канализации</p>
      <p>Замена и перенос полотенцесушителя</p>
      <p>Установка кранов на полотенцесушитель</p>
      <p>Установка инсталляций</p>
      <p>Установка всех видов сантех оборудования</p>
      <p>Замена батарей отопления</p>
    `,
    image: plumbing,
    icon: pipes
  }
])

const choiceChapter = (index) => {
  currentIndex.value = index - 1 
}

</script>

<style scoped>
.services {
  margin-top: 72px;
}

.services__header {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 19px;
}

.services__title {
  color: var(--primary-color);
  font-size: 30px;
  font-style: normal;
  font-weight: 400;
  line-height: normal;
  text-transform: uppercase;
}

.services__content {
  display: flex;
  gap: 20px;
  justify-content: center;
  margin-top: 64px;
}

.services__cards {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.services__card {
  width: 386px;
  height: 177px;
  border: 4px solid #F17D11;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  position: relative;
}

.services__card--active  {
  background-blend-mode: multiply;
  opacity: 90%;
}

.services__card--active h3 {
  color: #FF7C00;
  font-weight: 600;
}

.services__card:hover {
  cursor: url('../assets/img/cursors/выбор.svg') 16 16, pointer;
}

.services__card-title {
  color: var(--primary-color);
  font-size: 22px;
  font-style: normal;
  font-weight: 400;
  line-height: normal;
  letter-spacing: 1.1px;
  width: 155.457px;
  height: 41.615px;
  flex-shrink: 0;
  text-align: center;
}

.services__card-img-wrapper {
  position: absolute;
  left: 5px;
  bottom: 5px;
}

.services__card--main {
  width: 590px;
  height: 753px;
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  padding-top: 43px;
}

.services__card--main h3 {
  width: 172px;
  text-align: center; 
  color: #F17D11;
  font-size: 24px;
  font-style: normal;
  font-weight: 400;
  line-height: normal;
  letter-spacing: 1.2px;
  margin-bottom: 48px;
}

.services__main-content {
  width: 454px;
  height: 541px;
  display: grid;
  align-content: space-between;
}

.services__card--main :deep(p) {
  color: #FFF;
  font-size: 18px;
  font-style: normal;
  font-weight: 400;
  line-height: normal;
  letter-spacing: 0.9px;
}



.services__footer-paragraph {
  color: var(--primary-color);
  text-align: justify;
  font-size: 22px;
  font-style: normal;
  font-weight: 400;
  line-height: normal;
  letter-spacing: 1.1px;
  margin-top: 75px;
}

.services__footer-heading {
  color: #FF7A00;
  -webkit-text-stroke-width: 1px;
  -webkit-text-stroke-color: #FF7A00;
  font-size: 30px;
  font-style: normal;
  font-weight: 400;
  line-height: normal;
  margin-top: 51px;
  text-align: center;
}

@media(max-width: 1090px) {
  .services__content {
    flex-direction: column;
    align-items: center;
  }
}

@media(max-width: 645px) {
  .services__content {
    width: auto;
  }

  .services__card--main {
    width: auto;
  }

  .services__main-content {
    width: auto;
    padding-left: 10px;
  }
}

@media(max-width: 400px) {
  .services__card {
    width: 300px;
  }
}
</style>