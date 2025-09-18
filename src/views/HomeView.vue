<template>
  <main>
    <section class="banner">
      <div class="container">
        <div class="banner-item">
          <h2 class="banner-item--title">
            Онлайн-сервис <br />доставки еды на дом
          </h2>
          <p class="banner-item--subtitle">
            Блюда из любимого ресторана привезет курьер в перчатках, маске и с
            антисептиком
          </p>
        </div>
      </div>
    </section>

    <section class="products">
      <div class="container">
        <div class="products-header">
          <h3 class="products-header--title">Рестораны</h3>
          <input
            type="text"
            class="products-header--search"
            placeholder="Поиск блюд и ресторанов"
          />
        </div>
      </div>

      <div class="products-wrapper" id="rests-container">
        <!-- Карточка 1 -->
        <router-link
          
          class="products-card"
          v-for="rest in restArray"
          :key="rest.id"
          :to="`/rest?id=${rest.id}`"
        >
          <div class="products-card__img">
            <img :src="getUrl(rest.image)" alt="rest-1" />
          </div>

          <div class="products-card__description">
            <!-- Первая строка: название + бейдж -->
            <div class="products-card__description-row">
              <h4 class="products-card__description--title">{{rest.title}}</h4>
              <div class="products-card__description--badge">{{rest.time}}</div>
            </div>

            <!-- Вторая строка: рейтинг / цена / группа -->
            <div
              class="products-card__description-row products-card__description-row--info"
            >
              <div class="products-card__description-info">
                <div class="products-card__description-info--rating">
                  <img src="../assets/images/icons/star.svg" alt="star" />{{rest.rating}}
                </div>
                <div class="products-card__description-info--price">
                  От {{rest.price}} ₽
                </div>
                <div class="products-card__description-info--group">{{rest.type}}</div>
              </div>
            </div>
          </div>
        </router-link>
      </div>
    </section>
  </main>
</template>

<script setup>
const getUrl = (name) => {
    return new URL(`../assets/images/rests/${name}`, import.meta.url)
    // return `../assets/images/rests/rest-1.jpg`
}

import { ref } from "vue";

// массив ресторанов — доступен прямо в шаблоне
const restArray = ref([
  {
    id: 0,
    title: "Пицца плюс",
    time: 50,
    rating: 4.5,
    price: 900,
    type: "Пицца",
    image: "rest-1.jpg",
  },
  {
    id: 1,
    title: "Тануки",
    time: 50,
    rating: 4.5,
    price: 900,
    type: "Пицца",
    image: "rest-2.jpg",
  },
  {
    id: 2,
    title: "FoodBand",
    time: 50,
    rating: 4.5,
    price: 900,
    type: "Пицца",
    image: "rest-3.jpg",
  },
  {
    id: 3,
    title: "Жадина-пицца",
    time: 50,
    rating: 4.5,
    price: 900,
    type: "Пицца",
    image: "rest-4.jpg",
  },
  {
    id: 4,
    title: "Точка еды",
    time: 50,
    rating: 4.5,
    price: 900,
    type: "Пицца",
    image: "rest-5.jpg",
  },
  {
    id: 5,
    title: "PizzaBurger",
    time: 50,
    rating: 4.5,
    price: 900,
    type: "Пицца",
    image: "rest-6.jpg",
  },
]);
</script>
