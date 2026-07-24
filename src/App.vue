<template>
  <div class="app">
    <header>
      <nav>
        <div class="container flexbox">
          <div class="logo">Logo</div>

          <div class="links">
            <a href="#">Home</a>
            <a href="#">About</a>
            <a href="#">Contact</a>
          </div>
        </div>
      </nav>
    </header>
    <main>
      <section>
        <Swiper
          :modules="modules"
          :loop="true"
          :pagination="{ clickable: true }"
          :navigation="true"
          class="mySwiper h-[600px]"
        >
          <SwiperSlide
            v-for="(car, index) in mashinalar"
            :key="'slide-' + car.title"
          >
            <img
              :src="`https://picsum.photos/1700/600?random=${index + 1}`"
              :alt="car.title"
              class="w-full h-full object-cover"/>
          </SwiperSlide>
        </Swiper>
      </section>

      <section class="bg-gray-200 py-10">
        <div class="container mx-auto px-4 text-center">
          <h1 class="mb-6 text-3xl font-bold text-green-500">
            DUMMY JSON PRODUCTS
          </h1>

          <div class="grid gap-6 md:grid-cols-3">
            <article
              v-for="mashina in mashinalar"
              :key="mashina.title"
              class="rounded-2xl bg-green-400 p-6 shadow-lg flex flex-col items-center">
              
              <img
                :src="mashina.img"
                :alt="mashina.title"
                class="h-48 object-contain mb-4"/>

              <h2 class="text-xl font-semibold text-white">
                {{ mashina.title }}
              </h2>

              <div class="flex justify-center gap-2 my-3">
                <button
                  v-for="rang in mashina.turi"
                  :key="rang.color" 
                  @click="mashina.img = rang.img"
                  class="w-6 h-6 rounded-full border cursor-pointer"
                  :style="{ backgroundColor: rang.color }"
                ></button>
              </div>

              <p class="mt-3 text-sm text-white">{{ mashina.description }}</p>
              <p class="mt-4 text-lg font-semibold text-white">
                Price: {{ mashina.price }} $
              </p>

              <Basebtn class="mt-4" />
            </article>
          </div>
        </div>
      </section>
    </main>

    <footer>
      <p>CopyRight &copy; by Litech IT Academy</p>
      <p class="text-white text-xl">All Rights Reserved 2026</p>
    </footer>
  </div>
</template>

<script setup>
import { ref } from "vue";

import Basebtn from "./compents/Basebtn.vue";
import { Swiper, SwiperSlide } from "swiper/vue";

import "swiper/css";
import "swiper/css/navigation";
import "swiper/css/pagination";
import { Navigation, Pagination } from "swiper/modules";

const modules = [Navigation, Pagination];

const mashinalar = ref([
  {
    title: "Onix",
    img: "/img/blue-onix.png", 
    price: 18000,
    description:
      "Chevrolet Onix avtomobili O'zbekistonda hozirgi kunda ishlab chiqariladi va tezkor avtomobillardan bo'lib xarid qilish mumkin.",
    turi: [
      { color: "red", img: "/img/red-onix.png" },
      { color: "blue", img: "/img/blue-onix.png" },
      { color: "gray", img: "/img/gray-onix.png" },
    ],
  },
  {
    title: "tracker",
    img: "/img/blue-traker.png",
    price: 23000,
    description:
      "Chevrolet tracker avtomobili O'zbekistonda hozirgi kunda ishlab chiqariladi va tezkor avtomobillardan bo'lib xarid qilish mumkin.",
    turi: [
      { color: "red", img: "/img/red-traker.png" },
      { color: "blue", img: "/img/blue-traker.png" },
      { color: "gray", img: "/img/gray-traker.png" },
    ],
  },
  {
    title: "tahoe",
    img: "/img/blue-tahoe.png",
    price: 33000,
    description:
      "Chevrolet tahoe avtomobili O'zbekistonda hozirgi kunda ishlab chiqariladi va tezkor avtomobillardan bo'lib xarid qilish mumkin.",
    turi: [
      { color: "red", img: "/img/red-tahoe.png" },
      { color: "blue", img: "/img/blue-tahoe.png" },
      { color: "gray", img: "/img/gray-tahoe.png" },
    ],
  },
]);
</script>

<style scoped></style>