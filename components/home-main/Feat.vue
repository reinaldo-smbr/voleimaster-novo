<template>
  <section class="feat section-padding">
    <div class="container ontop">
      <div class="row">
        <div class="col-lg-5">
          <div class="cont md-mb50">
            <h6 class="sub-title main-color mb-15">Comitê Brasileiro do Esporte Master</h6>
            <h3 class="mb-30">
              A Federação de Volei Master do Rio de Janeiro é filiada ao CBEM 
            </h3>
            <p>
              Somos associados ao CBEM e fortalecemos a representatividade, engajamento e cooperação em nosso setor
            </p>
            <a
              href="/page-about"
              class="butn-crev d-flex align-items-center mt-40"
            >
            </a>
          </div>
        </div>
        <div class="col-lg-6 offset-lg-1">
          <div class="item mb-30">
            <div class="row">
              <div >
                <img src="/assets/imgs/brands/logo-cbem-branco.webp"" alt=""></div>
              
            </div>
          </div>
        </div>
      </div>
    </div>
    <div class="circle-blur">
      <img src="/assets/imgs/patterns/blur1.png" alt="" />
    </div>
  </section>
</template>
<script setup>
import loadBackgroudImages from '@/common/loadBackgroudImages';
onMounted(() => {
  loadBackgroudImages();
});
</script>
