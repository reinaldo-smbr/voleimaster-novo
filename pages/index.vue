<template>
  <LoadingScreen />
  <Cursor />
  <ProgressScroll />
  <Lines />
  <Navbar />
  <div id="smooth-wrapper">
    <div id="smooth-content">
      <main class="main-bg o-hidden">
        <Header />
        <About />
        <Portfolio />
        <Feat />
        <Blog />
        <clients /> 
      </main>
      <Footer />
    </div>
  </div>
</template>
<script setup>
import Feat from '@/components/home-main/Feat';
import Lines from '@/components/common/Lines';
import ProgressScroll from '@/components/common/ProgressScroll';
import Cursor from '@/components/common/cusor';
import LoadingScreen from '@/components/common/loader';
import Footer from '@/components/common/Footer';
import Navbar from '@/components/common/Navbar';
import Header from '@/components/home-personal/Header';
import Clients from '@/components/common/Clients';
import Blog from '@/components/home-digital-agency/Blog';
import About from '@/components/home-personal/About';
import Portfolio from '@/components/home-personal/Portfolio';
import Skills from '@/components/home-personal/Skills';

useHead({
  bodyAttrs: {
    class: 'home-personal',
  },
  // script: [{ src: '/assets/js/smoother-script.js', defer: true }],
});

// onMounted(() => {
//   gsap.registerPlugin(ScrollTrigger, ScrollSmoother);
//   ScrollTrigger.normalizeScroll(true);
//   ScrollSmoother.create({
//     smooth: 2,
//     effects: true,
//   });
// });
</script>
