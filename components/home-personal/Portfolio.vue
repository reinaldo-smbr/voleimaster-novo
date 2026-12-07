<template>
  <section class="work-card section-padding pb-0">
    <div class="container">
      <div class="sec-head mb-80">
        <div class="d-flex align-items-center">
          <div>
            <span class="sub-title main-color mb-5">conheça os torneios da FVMR</span>
            <h3 class="fw-600 fz-50 text-u d-rotate wow">
              <span class="rotate-text">
                Calendário de  <span class="fw-200">Competições</span>
              </span>
            </h3>
          </div>
        </div>
      </div>
      <div class="cards">
        <div class="card-item sub-bg">
          <div class="row">
            <div class="col-lg-5">
              <div class="cont">
                <div>
                  <div class="mb-15">
                    <a  class="tag"> Quadra </a>
                  </div>
                  <h4>Campeonato Estadual Master 2027</h4>
                </div>
                <p class="p-white">
                    Vem aí a 2ª e última etapa do CCMVP e o palco não poderia ser outro: Copacabana! Dias 25 e 26 de abril, no Posto 3, a areia vai ferver com grandes jogos, muita energia positiva e a verdadeira festa do vôlei master do Rio de Janeiro!
                  </p>
                <div>
                  <p>
                    25 e 26 de Abril - Copacabana - Posto 3
                  </p>
                  <a href="/project-details" class="underline mt-15">
                    <span class="text main-color sub-title">
                      Acesse o Evento <i class="ti-arrow-top-right"></i>
                    </span>
                  </a>
                </div>
              </div>
            </div>
            <div class="col-lg-7">
              <div class="img">
                <img src="/assets/imgs/eventos/estadual_2027.webp" alt="" />
              </div>
            </div>
          </div>
          
        </div>
        <div class="card-item sub-bg">
          <div class="row">
            <div class="col-lg-5">
              <div class="cont">
                <div>
                  <div class="mb-15">
                    <a  class="tag"> Quadra </a>
                  </div>
                  <h4>Campeonato Estadual Master 2027</h4>
                </div>
                <p class="p-white">
                    Vem aí a 2ª e última etapa do CCMVP e o palco não poderia ser outro: Copacabana! Dias 25 e 26 de abril, no Posto 3, a areia vai ferver com grandes jogos, muita energia positiva e a verdadeira festa do vôlei master do Rio de Janeiro!
                  </p>
                <div>
                  <p>
                    25 e 26 de Abril - Copacabana - Posto 3
                  </p>
                  <a href="/project-details" class="underline mt-15">
                    <span class="text main-color sub-title">
                      Acesse o Evento <i class="ti-arrow-top-right"></i>
                    </span>
                  </a>
                </div>
              </div>
            </div>
            <div class="col-lg-7">
              <div class="img">
                <img src="/assets/imgs/eventos/supercopa.webp" alt="" />
              </div>
            </div>
          </div>
          
        </div>
        <div class="card-item sub-bg">
          <div class="row">
            <div class="col-lg-5">
              <div class="cont">
                <div>
                  <div class="mb-15">
                    <a  class="tag"> Areia </a>
                    <a  class="tag"> Quadra </a>
                  </div>
                  <h4>Brazil Open de Volei Master 2026</h4>
                </div> 
                  <p class="p-white">
                   4 dias de pura paixão pelo esporte, reunindo atletas de todo o Brasil e também de fora, mostrando que o vôlei master está mais forte do que nunca! </p>
                  <div>
                   <p>
                   20 a 24 de maio - Rio de Janeiro  ( Quadra e Areias)
                  </p>
                  <a href="/project-details" class="underline mt-15">
                    <button>
                    <span class="text main-color sub-title">
                      Acesse o Evento <i class="ti-arrow-top-right"></i>
                    </span>
                  </button>
                  </a>
                </div>
              </div>
            </div>
            <div class="col-lg-7">
              <div class="img">
                <img src="/assets/imgs/eventos/brasilopen.webp" alt="" />
              </div>
            </div>
          </div>
        </div>
        <div class="card-item sub-bg">
          <div class="row">
            <div class="col-lg-5">
              <div class="cont">
                <div>
                  <div class="mb-15">
                    <a class="tag"> Quadra </a>
                  </div>
                  <h4>Campeonato Estadual de Vôlei Master 2026</h4>
                </div>
                <p class="p-white">A competição reúne mais de 1000 atletas, de 30 a 70 anos, competindo nas quadras do Rio de Janeiro. Reconhecida pela International Masters Games Association (IMGA), é considerada o maior campeonato master em extensão do mundo.</p>
                <div>
                  <p>
                  12 de Julho até 01 de Novembro
                  </p>
                  <a href="/project-details" class="underline mt-15">
                    <span class="text main-color sub-title">
                      View Details <i class="ti-arrow-top-right"></i>
                    </span>
                  </a>
                </div>
              </div>
            </div>
            <div class="col-lg-7">
              <div class="img">
                <img src="/assets/imgs/eventos/carioca_26.webp" alt="" />
              </div>
            </div>
          </div>
        </div>
     </div>
    </div>
  </section>
</template>

<script setup>
import { onMounted, onUnmounted } from 'vue';
// function Playing() {
//   gsap.registerPlugin(ScrollTrigger);

//   const cards = document.querySelectorAll('.cards .card-item');
//   let stickDistance = 0;

//   const firstCardST = ScrollTrigger.create({
//     trigger: cards[0],
//     start: 'center center',
//   });

//   const lastCardST = ScrollTrigger.create({
//     trigger: cards[cards.length - 1],
//     start: 'bottom bottom',
//   });

//   cards.forEach((card, index) => {
//     const scale = 1 - (cards.length - index) * 0.025;
//     const scaleDown = gsap.to(card, {
//       scale: scale,
//       transformOrigin: '50% ' + (lastCardST.start + stickDistance),
//     });

//     ScrollTrigger.create({
//       trigger: card,
//       start: 'center center',
//       end: () => lastCardST.start + stickDistance,
//       pin: true,
//       pinSpacing: false,
//       ease: 'none',
//       animation: scaleDown,
//       toggleActions: 'restart none none reverse',
//     });
//   });
// }

// onMounted(() => {
//   Playing();
// });

// onUnmounted(() => {
//   ScrollTrigger.getAll().forEach((instance) => instance.kill());
// });
</script>
