<template>
  <Container>
    <header class="header">
      <div class="header__logo">
        <img :src="logo" alt="Логотип" class="header__logo-img">
      </div>
      <nav class="header__nav">
        <ul class="header__nav-list">
          <li class="header__nav-item">
            <a href="#" class="header__nav-link">Каталог</a>
          </li>
          <li class="header__nav-item">
            <a href="#" class="header__nav-link">Услуги</a>
          </li>
          <li class="header__nav-item">
            <a href="#" class="header__nav-link">Цены</a>
          </li>
          <li class="header__nav-item">
            <a href="#" class="header__nav-link">Контакты</a>
          </li>
        </ul>

        <ul class="header__contacts">
          <li class="header__contacts-item">
            <a href="tel:+375251234567" class="header__contacts-link">+375 (25) 123-45-67</a>
          </li>
          <li class="header__contacts-item header__contacts-item--call">
            <a href="#" class="header__contacts-link header__contacts-link--call">Заказать звонок</a>
          </li>
        </ul>
      </nav>
  </header>
  </Container>

</template>

<script setup>
import Container from './Container.vue';
import logo from '../assets/img/logo.png';
</script>

<style scoped>
li {
  list-style-type: none;
}

.header {
  display: flex;
  justify-content: space-between;
  width: 100%;
  margin-top: 12px;
}

.header__logo {
  width: 186px;
  height: 124px;
  margin-right: 46px;
}

.header__nav {
  width: 100%;
  height: 124px;
  display: flex;
  align-items: center;
  justify-content: space-around;
}

.header__nav-list {
  width: 100%;
  height: 100%;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.header__nav-link,
.header__contacts-link {
  color: var(--primary-color);
  font-size: 16px;
  font-style: normal;
  font-weight: 500;
  line-height: normal;
  letter-spacing: 0.8px;
}

.header__nav-list {
  display: flex;
}

.header__contacts {
  display: flex;
  flex-direction: column;
  justify-content: center;
  width: 100%;
  height: 100%;
  align-items: flex-end;
}

.header__contacts-item--call {
  margin-top: 6px;
}

.header__contacts-link--call {
  color: var(--call-color);
  -webkit-text-stroke-width: 1px;
  -webkit-text-stroke-color: var(--call-color);
}

@media (max-width: 870px) {
  .header__nav-list {
    display: flex;
    flex-direction: column;
  }

  .header__logo {
    margin-right: 0;
  }
}

@media (max-width: 665px) {
  .header {
    flex-direction: column;
    align-items: center;
  }

  .header__nav {
    flex-direction: column;
    gap: 20px;
  }

  .header__contacts {
    align-items: center;
    gap: 10px;
  }

  .header__nav-list {
    gap: 10px;
  }
}

</style>