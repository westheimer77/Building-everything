<template>
  <div v-if="visible" class="modal__overlay" @click="$emit('close')">
    <Container>
      <div class="modal__container" role="dialog" aria-modal="true" @click.stop>
        <header class="modal__header">
          <h3 class="modal__title">{{ card?.name }}</h3>
          <Button customClass="modal__close"  text="X" @click="$emit('close')" aria-label="Закрыть">
          </Button>
        </header>
        <div class="modal__content">  
          <div class="modal__gallery">
            <img
              v-for="(image, index) in card?.images"
              :key="index"
              :src="image"
              :alt="`${card?.name} - фото ${index + 1}`"
              class="modal__img"
            />
          </div>
        </div>
      </div>
    </Container>
  </div>
</template>

<script setup>
import Container from './Container.vue';
import Button from './Button.vue'
import { ref, watch } from 'vue'

const props = defineProps({
  visible: Boolean,
  card: {
    type: Object,
    default: () => ({})
  }
})

const emit = defineEmits(['close'])
const currentIndex = ref(0)


watch(() => props.visible, (newVal) => {
  if (newVal) {
    currentIndex.value = 0
  }
})

</script>

<style scoped>
.modal__overlay {
  background: rgba(0, 0, 0, 0.5);
  position: fixed;
  top: 0; left: 0; right: 0; bottom: 0;
  display: flex; align-items: center; justify-content: center;
  z-index: 1000;
}

.modal__header {
  display: flex;
  justify-content: space-between;
  margin-bottom: 20px;
}


.modal__close {
  width: 50px;
  height: 50px;
}

.modal__title {
  color: var(--primary-color);
  font-size: 40px;
  font-style: normal;
  font-weight: 400;
  line-height: normal;
}

.modal__content {
  background: rgba(0, 0, 0, 0.5);
}

.modal__gallery {
  background: rgba(0, 0, 0, 0.5);
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
  justify-content: center;
}

.modal__img {
  /* width: 434px;
  height: 434px; */
  border-radius: 15px;
  
}
</style>