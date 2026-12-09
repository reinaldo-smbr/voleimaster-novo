<template>
  <section class="clients-carso in-circle section-padding">
    <div class="container">
      <div class="row justify-content-center">
        <div class="col-lg-6 col-md-10">
          <div class="sec-head text-center mb-80">
            <h3>
              Conheça 
              <span class="opacity-7"> os nossos colaboradores</span>
            </h3>
          </div>
        </div>
      </div>
      <div
        class="swiper5"
        data-carousel="swiper"
        data-items="5"
        data-loop="true"
        data-space="40"
      >
        <Swiper
          v-bind="swiperOptions"
          id="content-carousel-container-unq-clients"
          class="swiper-container"
          data-swiper="container"
        >
          <SwiperSlide>
            <div class="item">
              <div class="img icon-img-100">
                <img src="/assets/imgs/brands/prefeitura_esportes.png" alt="" />
              </div>
            </div>
          </SwiperSlide>
          <SwiperSlide>
            <div class="item">
              <div class="img icon-img-100">
                <img src="/assets/imgs/brands/c2.svg" alt="" />
              </div>
            </div>
          </SwiperSlide>
          <SwiperSlide>
            <div class="item">
              <div class="img icon-img-100">
                <img src="/assets/imgs/brands/c3.svg" alt="" />
              </div>
            </div>
          </SwiperSlide>
          <SwiperSlide>
            <div class="item">
              <div class="img icon-img-100">
                <img src="/assets/imgs/brands/c4.svg" alt="" />
              </div>
            </div>
          </SwiperSlide>
          <SwiperSlide>
            <div class="item">
              <div class="img icon-img-100">
                <img src="/assets/imgs/brands/c5.svg" alt="" />
              </div>
            </div>
          </SwiperSlide>
        </Swiper>
      </div>
      <div class="sec-bottom mt-100">
        
      </div>
    </div>
  </section>
</template>
<script setup>
import { Swiper, SwiperSlide } from 'swiper/vue';
const swiperOptions = {
  speed: 600,
  slidesPerView: 2,
  loop: true,
  spaceBetween: 20,
  centeredSlides: false,

  breakpoints: {
    // when window width is >= 0px
    0: {
      loop: true,
      slidesPerView: 2,
      spaceBetween: 20,
      centeredSlides: false,
    },
    // when window width is >= 640px
    640: {
      loop: true,
      slidesPerView: 3,
      spaceBetween: 25,
      centeredSlides: false,
    },
    // when window width is >= 992px
    992: {
      loop: true,
      slidesPerView: 4,
      spaceBetween: 30,
      centeredSlides: false,
    },
    // when window width is >= 1200px
    1200: {
      loop: true,
      slidesPerView: 5,
      spaceBetween: 40,
      centeredSlides: false,
    },
  },
};
</script>
<style scoped>
.clients-carso.in-circle .item {
  width: 100%;
  max-width: 220px;
  height: auto;
  aspect-ratio: 1 / 1;
  line-height: normal;
  margin: 0 auto;
  padding: 16px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.clients-carso.in-circle .item .img {
  width: 100%;
  max-width: 100px;
}

.clients-carso.in-circle .item .img img {
  width: 100%;
  height: auto;
  display: block;
}
</style>
