<template>
  <footer class="footer">
    <Container>
      <div class="footer__content">
        <div class="footer__left">
          <a href="tel: + 375-29-123-45-67" class="footer__link">
            <img class="footer__icon" :src="phone" alt="">
            + 375-29-123-45-67
          </a>
          <a href="mailto: stroyka@gmail.com" class="footer__link">
            <img class="footer__icon" :src="list" alt="">
            stroyka@gmail.com
          </a>
        </div>
        <div class="footer__center">
          <p class="footer__text" style="font-size: 20px;"> © Safehouse 2021</p>
        </div>
        <div class="footer__right">
          <p class="footer__text">ИП Костин А.Н.</p>
          <p class="footer__text">УНП      11111111111</p>
          <p class="footer__text">Юридический адрес</p>
        </div>
      </div>
    </Container>
  </footer>
</template>

<script setup>
import Container from '../components/Container.vue'
import phone from '../assets/img/carbon_phone.webp'
import list from '../assets/img/list.webp'
</script>

<style scoped>
.footer {
  height: 168px;
}

.footer__content {
  display: flex;
  flex-direction: row;
  justify-content: space-between;
  height: 168px;
  padding-bottom: 16px;
}

.footer__left {
  display: flex;
  flex-direction: column;
  gap: 15px;
  justify-content: center;
}

.footer__center {
  display: flex;
  align-items: flex-end;
}

.footer__right {
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: 19px;
}

.footer__text {
  color: var(--primary-color);
  font-size: 16px;
  font-style: normal;
  font-weight: 400;
  line-height: normal;
  letter-spacing: 0.8px;
}

.footer__link {
  color: var(--primary-color);
  font-size: 16px;
  font-style: normal;
  font-weight: 400;
  line-height: normal;
  letter-spacing: 0.8px;
}

.footer__icon {
  height: 30px;
  width: 30px;
  margin-right: 30px;

}

@media(max-width: 745px) {
  .footer {
    height: auto;
  }
  
  .footer__content {
    height: auto;
    flex-direction: column;
    justify-content: center;
    gap: 20px;
    align-items: center;
  }
}
</style>