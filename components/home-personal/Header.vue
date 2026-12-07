<template>
  <div
    class="header header-personal valign bg-img"
    data-background="/assets/imgs/header/estadual_2027_2.png"
    data-overlay-dark="4"
  >
    <div class="container ontop">
      <div class="row">
        <div class="col-lg-7 color-white">
          <p>lkjlkjflkd</p>
          <div class="caption">
            <h1 class="mb-15">
             Campeonato Estadual Volei Master 2027
            </h1>
            <p class="fw-700 mb-10">
             <img src="" alt="">
            </p>
            <h3>Participe de tamporada de 2027</h3>
            <div class="row">
              <div class="col-lg-9">
                <div class="text mt-30">
                  <p>
                    Increva sua Equipe
                  </p>
                </div>
                <div class="d-flex align-items-center mt-60">
                  <a
                    href="/contato"
                    class="butn butn-md butn-bord radius-30"
                  >
                    <span class="text">Inscreva-se</span>
                  </a>
                  
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
      <div class="info d-flex align-items-center justify-content-end mt-100">
        <div class="item">
          <h6 class="sub-title mb-10">Email :</h6>
          <span class="p-color">Webfolio.Info@gmail.com</span>
        </div>
        <div class="item">
          <h6 class="sub-title mb-10">Phone :</h6>
          <span class="p-color">+2 456 (343) 24 45</span>
        </div>
        <div class="item">
          <h6 class="sub-title mb-10">Address :</h6>
          <span class="p-color">5919 Trussville Pkwy, Birmingham</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import loadBackgroudImages from '@/common/loadBackgroudImages';
onMounted(() => {
  loadBackgroudImages();
});
</script>
