<template>
  <div class="slider" role="region" aria-live="polite">
    <div class="slider__wrapper">
      <div class="slider__slides">
        <transition 
          name="fade"
          mode="out-in">
          <img :key="currentIndex" :src="slides[currentIndex].image" :alt="slides[currentIndex].alt">
        </transition>
      </div>
    </div>
    <div class="slider__arrows">
      <button class="slider__arrow slider__arrow--prev" aria-label="Предыдущий слайд" @click="prevSlide">
        <img :src="prev" alt="Предыдущий слайд">
      </button>
      <button class="slider__arrow slider__arrow--next" aria-label="Следующий слайд" @click="nextSlide">
        <img :src="next" alt="Следующий слайд">
      </button>
    </div>
    <div class="slider__pagination">
      <button 
      v-for="(slide, index) in slides"
      :key="slide.id"
      :class="{ 'slider__pagination-dot--active': currentIndex === index }"
      class="slider__pagination-dot"
      @click="goToSlide(index)"
      :aria-current="currentIndex === index ? 'true' : 'false'"
      :aria-label="`Перейти к слайду ${index + 1}`"
      ></button>
      
    </div>
  </div>
</template>



<script setup>
import slide1 from '../assets/img/slides/Rectangle-32.webp'
import slide2 from '../assets/img/slides/slide2.webp'
import slide3 from '../assets/img/slides/slide3.webp'
import slide4 from '../assets/img/slides/slide4.webp'
import slide5 from '../assets/img/slides/slide5.webp'
import prev from '../assets/img/prev.svg'
import next from '../assets/img/next.svg'
import { ref, onUnmounted } from 'vue'
import { debounce } from 'lodash-es'

const slides = ref([
  { id: 1, image: slide1, alt: 'Слайд 1' },
  { id: 2, image: slide2, alt: 'Слайд 2' },
  { id: 3, image: slide3, alt: 'Слайд 3' },
  { id: 4, image: slide4, alt: 'Слайд 4' },
  { id: 5, image: slide5, alt: 'Слайд 5' }
])

const currentIndex = ref(0);
let intervalId = null;

// Автопрокрутка слайдера
const autoPlay = () => {
  if (currentIndex.value >= slides.value.length - 1) {
    currentIndex.value = 0;
  } else {
    currentIndex.value++ 
  }
}

// Ставим интервал и чистим старый
intervalId = setInterval(autoPlay, 5000)
onUnmounted(() => {
  if (intervalId) clearInterval(intervalId)
})

// Запускаем слайдер по новой 
const startInterval = () => {
  intervalId = setInterval(autoPlay, 5000);
};

// Кнопка вперед
const nextSlide = () => {
  if (slides.value.length === 0) return; // Проверка на пустой массив
  clearInterval(intervalId);
  autoPlay();
  startInterval();
}

// Кнопка назад
const prevSlide = () => {
  clearInterval(intervalId);
  currentIndex.value = currentIndex.value <= 0 ? slides.value.length - 1 : currentIndex.value - 1
  startInterval();
}

const goToSlide = debounce((id) => {
  if (id < 0 || id >= slides.value.length) return;
  clearInterval(intervalId);
  currentIndex.value = id;
  startInterval();
}, 300 )

</script>

<style>
  .slider {
    width: 100%;
    height: 100%;
    position: relative;
    overflow: hidden;
  }

  .slider__slides img {
    width: 100%;
    height: 100%;
  }

  .slider__wrapper {
    position: absolute;
    /* height: 100%; */
  }

  .slider__arrows {
    display: flex;
    justify-content: space-between;
    position: relative;
    top: 40%;
    padding: 0 13px;
  }

  .slider__arrow {
    background-color: rgba(255, 255, 255, 0); 
    border: none; 
    outline: none;
  }

  .slider__pagination {
    width: 96.562px;
    height: 13.014px;
    display: flex;
    justify-content: space-between;
    margin: 0 auto;
    position: relative;
    top: 75%;
  }

  .slider__pagination-dot {
    height: 13px;
    width: 13px;
    border-radius: 50%;
    background-color: var(--primary-color);
    border: none;
  }

  .slider__pagination-dot--active {
    background-color: var(--call-color);
  }

.fade-enter-active {
  transition: all 0.5s cubic-bezier(0.4, 0, 0.2, 1);
  will-change: transform, opacity; /* Оптимизация */
}

.fade-enter-from {
  transform: translateX(30px) scale(0.95);
  opacity: 0;
  filter: blur(1px);
}

.fade-leave-to {
  transform: translateX(-30px) scale(1.05);
  opacity: 0;
  filter: blur(1px);
}


@media(max-width: 500px) {
  .slider__pagination {
    top: 55%;
  }
}
</style>

