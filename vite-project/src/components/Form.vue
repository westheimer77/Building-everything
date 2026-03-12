<template>
  <form action="" class="form">
    <div class="form__heading">
      <h3 class="form__title">ЗАПОЛНИТЕ ФОРМУ</h3>
    </div>

    <div class="form__content">
      <div class="form__fields">
        <input id="form-name" type="text" class="form__input" placeholder="Ваше имя"
        required
        aria-required="true"
        aria-label="Ваше имя"
        >
        <input id="tel" type="tel" class="form__input" placeholder="Номер телефона"
        required
        aria-required="true"
        aria-label="Номер телефона">
      </div>
      <div class="form__application">
        <label for="form-application-text" class="form__application-label">Опишите Вашу  заявку</label>
        <textarea name="text__application" id="form-application-text" class="form__application-text"
        required
        aria-required="true"
        aria-label="Опишите вашу заявку"
        ></textarea>
        <Button text="Получить консультацию" customClass="btn-width" type="submit"></Button>
        <label class="form__application-approval">
          <input type="checkbox" name="conditions" class="form__checkbox-hidden">
          <span class="form__custom-checkbox"></span>
          Принимаю условия Политики конфиденциальности
        </label>
      </div>
    </div>
  </form>
</template>

<script setup>
import Button from '../components/Button.vue'
</script>

<style>
.form {
  width: 390px;
  height: 468px;
  padding: 24px 20px;
  border: 4px solid var(--call-color);
  border-radius: 10px;
  background-color: #1C1D1E;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding-right: 0;
}

.form__heading {
  width: 304px;
  display: flex;
}

.form__title {
  color: var(--primary-color);
  font-size: 22px;
  font-style: normal;
  font-weight: 400;
  line-height: normal;
  letter-spacing: 1.1px;
  margin-bottom: 23px;
}

.form__fields {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
}

.form__input {
  width: 285px;
  border: none;
  border-bottom: 2px solid var(--call-color);
  background-color: #1C1D1E;
  margin-bottom: 18px;
  color: #FFF;
  font-size: 14px;
  font-style: normal;
  font-weight: 500;
  line-height: normal;
  letter-spacing: 0.7px;
  height: 17.179px;
  padding: 5px;
  padding-left: 0;
}

.form__input::placeholder {
  color: #FFF;
  font-family: Montserrat;
  font-size: 14px;
  font-style: normal;
  font-weight: 500;
  line-height: normal;
  letter-spacing: 0.7px;
  height: 17.179px;
  
}

.form__application {
  display: flex;
  flex-direction: column;
}

.form__application-label {
  width: 183px;
  height: 12.126px;
  color: var(--primary-color);
  font-size: 14px;
  font-style: normal;
  font-weight: 500;
  line-height: normal;
  letter-spacing: 0.7px;
  margin-bottom: 16px;
}

.form__application-text {
  width: 285px;
  height: 146px;
  border-radius: 10px;
  border: 2px solid var(--call-color);
  background: rgba(204, 202, 202, 0.00);
  margin-bottom: 25px;
  padding: 10px;
  color: var(--primary-color);
  font-size: 14px;
  font-style: normal;
  font-weight: 500;
  line-height: normal;
  letter-spacing: 0.7px
}

.btn-width {
  width: 285px;
  height: 50.526px;
  margin-bottom: 11px;
}

.form__application-approval {
  color: var(--primary-color);
  font-size: 10px;
  font-style: normal;
  font-weight: 400;
  line-height: normal;
  letter-spacing: 0.5px;
  height: 12px;
  cursor: pointer;
}

.form__checkbox-hidden {
  position: absolute;
  opacity: 0;
  pointer-events: none;
}

.form__custom-checkbox {
  width: 16px;
  height: 16px;
  min-width: 16px;
  border-radius: 5px;
  border: 1px solid var(--call-color);
  background: #1C1D1E;
  display: inline-block;
  position: relative;
  transition: all 0.2s ease;
}

.form__checkbox-hidden:checked + .form__custom-checkbox {
  background: #1C1D1E;
  border-color: var(--call-color);
}

.form__checkbox-hidden:checked + .form__custom-checkbox::after {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  background: url('../assets/img/checkbox.svg') center/contain no-repeat;
  opacity: 1;
  transition: opacity 0.2s ease;
  width: 9px;
  height: 9px;
}


.form__application-approval:hover .form__custom-checkbox {
  border-color: #FF9A40;
}

@media(max-width: 400px) {
  .form {
    width: auto;
  }
}

</style>