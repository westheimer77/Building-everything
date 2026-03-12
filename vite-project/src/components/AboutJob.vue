<template>
  <section class="aboutJob">
    <Container>
      <div class="aboutJob__header">
        <Hr size="203px"></Hr>
        <h2 class="aboutJob__header-title">КАК МЫ РАБОТАЕМ</h2>
        <Hr size="203px"></Hr>
      </div >
      <ol class="aboutJob__content">
        <li class="aboutJob__content-item"><p>Бесплатный выезд мастера на объект для оценки работы</p> </li>
        <li class="aboutJob__content-item"><p>Обсуждение работы с заказчиком&emsp;&emsp;</p> </li>
        <li class="aboutJob__content-item"><p>Оформление и подписание договора</p></li>
        <li class="aboutJob__content-item"><p>Выполнение работ в соответствии с пожеланиями заказчика</p></li>
        <li class="aboutJob__content-item"><p>Прием работы заказчиком  и окончательный расчет</p></li>
      </ol>

      
    </Container>
  </section>
</template>

<script setup>
import Container from './Container.vue';
import Hr from './Hr.vue';
</script>

<style scoped>
  .aboutJob {
    background-image: url('../assets/img/bg_about.webp');
    height: 504px;
    margin-top: 136px;
    background-color: rgba(0, 0, 0, 0.85); 
    background-blend-mode: multiply; 
    background-size: cover;
  }

  .aboutJob__header {
    display: flex;
    justify-content: space-between;
    align-items: flex-end;
    padding: 59px 8px 0 29px;
  }

  .aboutJob__header-title {
    color: var(--primary-color);
    font-size: 30px;
    font-style: normal;
    font-weight: 400;
    line-height: normal;
    text-transform: uppercase;
  }

  .aboutJob__content {
    list-style: none; 
    padding-left: 0;
    counter-reset: my-counter;
    display: grid;
    justify-items: center;
    grid-template-columns: 1fr 1fr;
    grid-template-areas:
      "a b"
      "c d"
      "e e";
    gap: 60px;
    margin-top: 59px;
    margin-left: 98px; 
  }

  .aboutJob__content-item {
    color: var(--primary-color);
    font-size: 18px;
    font-style: normal;
    font-weight: 400;
    line-height: normal;
    letter-spacing: 0.9px;
    position: relative;
    padding-left: 105px; 
    margin-bottom: 20px;
    counter-increment: my-counter; 
    
  }

  .aboutJob__content-item p {
    color: var(--primary-color);
    font-size: 18px;
    font-style: normal;
    font-weight: 400;
    line-height: normal;
    letter-spacing: 0.9px;
    width: 373px;
  }

  .aboutJob__content-item::before {
    content: "0" counter(my-counter); 
    position: absolute;
    left: 0;
    color: rgba(255, 122, 0, 0.50);
    font-size: 60px;
    font-weight: 400;
    letter-spacing: 3px;
    line-height: 1;
    width: 89px;
    height: 107px;
  }

  .aboutJob__content-item:nth-child(1) { grid-area: a; }
  .aboutJob__content-item:nth-child(2) { grid-area: c; }
  .aboutJob__content-item:nth-child(3) { grid-area: b; }
  .aboutJob__content-item:nth-child(4) { grid-area: d; }
  .aboutJob__content-item:nth-child(5) { grid-area: e; }


  @media(max-width: 1250px) {
    .aboutJob__content {
      margin-left: 0px;
    }
  }

  @media(max-width: 1150px) {
    .aboutJob__content {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 0;
    }
  }

  @media(max-width: 850px) {
    .aboutJob__header {
      justify-content: center;
    }

    .aboutJob__header hr {
      display: none;
    }

  }

  @media(max-width: 550px) {
    .aboutJob__content-item p {
      width: auto;
    }

    .aboutJob {
      height: auto;
    }
  }
</style>