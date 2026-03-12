<template>
  <section class="gallery">
    <Container>
      <div class="gallery__content">
        <div class="gallery__header">
          <Hr size="203px"></Hr>
          <h2 class="gallery__title">ГАЛЕРЕЯ РАБОТ</h2>
          <Hr size="203px"></Hr>
        </div>
        <div class="gallery__media">
          <article 
          class="gallery__card" 
          v-for="card in cards"
          :key="card.id"
          @click="openModal(card)"
          >
            <div class="gallery__card-media"
            :style='{ background: `url(${card.bg}) lightgray 0px -163.925px / 100% 147.343% no-repeat` }'>
              <div class="gallery__card-header">
                <h4 class="gallery__card-heading">{{ card.name }}</h4>
              </div>
            </div>
            <div class="gallery__card-frame"></div>
          </article>
        </div>
      </div>
      <GalleryModal 
      :visible="isModalVisible"
      :card="selectedCard"
      @close="closeModal"
      >
      </GalleryModal>
    </Container>
  </section>
</template>

<script setup>
import Container from './Container.vue'
import GalleryModal from './GalleryModal.vue'
import Hr from './Hr.vue'
import tile from '../assets/img/tile.webp'
import plumbing from '../assets/img/plumbing.webp'
import trim from '../assets/img/trim.webp'
import roof from '../assets/img/roof.webp'
import electrics from '../assets/img/electrics.webp'
import masonry from '../assets/img/masonry.webp'
import {ref} from 'vue'

const isModalVisible = ref(false)
const selectedCard = ref(null)

const openModal = (card) => {
  selectedCard.value = card
  isModalVisible.value = true
}

const closeModal = () => {
  isModalVisible.value = false
  selectedCard.value = null
}

const cards = ref([
  {
    id: 1,
    name: 'ПЛИТКА',
    bg: tile,
    images: [tile, masonry, tile, tile , tile, tile, tile]
  },
  {
    id: 2,
    name: 'КЛАДКА',
    bg: masonry,
    images: [trim, masonry]
  },
  {
    id: 3,
    name: 'ОТДЕЛКА',
    bg: trim,
    images: [roof, tile]
  },
  {
    id: 4,
    name: 'КРОВЛЯ',
    bg: roof,
    images: [roof, trim]
  },
  {
    id: 5,
    name: 'САНТЕХНИКА',
    bg: plumbing,
    images: [plumbing, trim]
  },
  {
    id: 6,
    name: 'ЭЛЕКТРИКА',
    bg: electrics,
    images: [electrics, roof]
  }
])
</script>

<style>
.gallery {
  margin-top: 83px;
  margin-bottom: 50px;
}

.gallery__content {
  height: 946px;
}

.gallery__header {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
}

.gallery__title {
  color: var(--primary-color);
  font-size: 30px;
  font-style: normal;
  font-weight: 400;
  line-height: normal;
  text-transform: uppercase;
}

.gallery__media {
  margin-top: 99px;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

.gallery__card {
  width: 387px;
  height: 384px;
  position: relative;
}

.gallery__card-media {
  width: 360px;
  height: 360px;
  border-radius: 10px;
  display: flex;
  align-items: flex-end;
}


.gallery__card-header {
  width: 360px;
  height: 70px;
  border-radius: 0 0 10px 10px;
  background: rgba(0, 0, 0, 0.50);
  display: flex;
  justify-content: center;
  align-items: center;
}

.gallery__card-heading {
  color: var(--primary-color);
  font-size: 24px;
  font-style: normal;
  font-weight: 700;
  line-height: normal;
  letter-spacing: 1.2px;
}

.gallery__card-frame {
  width: 350px;
  height: 350px;
  border-radius: 10px;
  border: 3px solid var(--call-color);
  background: rgba(196, 196, 196, 0.00);
  position: absolute;
  z-index: -1;
  bottom: 0;
  right: 0;
}


@media(max-width: 1331px) {
  .gallery__media {
    grid-template-columns: repeat(2, 1fr);
    justify-items: center;
  }

  .gallery__content {
    height: auto;
  }
}

@media(max-width: 850px) {
  .gallery__media {
    grid-template-columns: repeat(1, 1fr);
  }

  .hr {
    display: none;
  }

  .gallery__header {
    justify-content: center;
  }
}

@media(max-width: 415px) {
  .gallery__card {
    width: 300px;
  }

  .gallery__card-frame {
    width: 306px;
  }

  .gallery__card-media {
    width: 300px;
  }
}
</style>