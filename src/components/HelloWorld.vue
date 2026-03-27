<script setup>
import { ref, computed, useTemplateRef, watch, nextTick, onMounted, onUnmounted } from 'vue';
import githubImage from '../assets/github.png';
import adidasImage from '../assets/adidas.png';
import ebayImage from '../assets/ebay.png';
import paypalImage from '../assets/paypal.png';
import picassoImage from '../assets/picasso.png';
import pixabayImage from '../assets/pixabay.png';
import sqliteImage from '../assets/sqlite.png';
import youtubeImage from '../assets/youtube.png';
import dogImage from '../assets/dog.png';
import vimeoImage from '../assets/vimeo.png';
import fondoSuave from '../assets/fondo_suave.png';

const scaleImage = ref(false);
const carouselDuration = ref(0);
const baresSection = useTemplateRef('baresSection');
const productosSection = useTemplateRef('productosSection');
const actividadViewportRef = ref(null);
const actividadTrackRef = ref(null);
const actividadResizeObs = ref(null);
const observer = ref(null);
const isScaling = ref(false);
const observer2 = ref(null);
const isScaling2 = ref(false);
const ratio = ref(0);
const ratio2 = ref(0);
/** Delta vertical del scroll de ventana: positivo = bajando, negativo = subiendo */
const scrollDeltaY = ref(0);
const size = ref(1);
let lastScrollY = 0;
const insideSection = ref(false);

function onWindowScroll() {
  const y = window.scrollY;
  scrollDeltaY.value = y - lastScrollY;
  lastScrollY = y;

  const background = document.querySelector('#bares-section');
  const background2 = document.querySelector('#productos-section');
  if (!background) return;
  if (!background2) return;
  console.log(isScaling.value, isScaling2.value, scrollDeltaY.value);
  // if (!isScaling2.value && isScaling.value && scrollDeltaY.value < 0) {
  //   size.value = 1;
  //   console.log('size', size.value);
  //   background.style.transform = `scale(${size.value})`;
  // } else 
  if (isScaling.value && scrollDeltaY.value > 0) {
    // if (!insideSection.value) {
      // const timeout = setTimeout(() => {
        if (scrollDeltaY.value > 0) {
          size.value -= 0.005;
          if (size.value < 0.9) {
            size.value = 0.9;
          }
          console.log(size.value);
          background.style.transform = `scale(${size.value})`;
          insideSection.value = false;
        }
        // clearTimeout();
      // }, 100);
    // }
    // insideSection.value = true;
  } else if (isScaling2.value && scrollDeltaY.value < 0) {
    // if (!insideSection.value) {
    // const timeout2 = setTimeout(() => {
      if (scrollDeltaY.value < 0) {
        size.value += 0.005;
        if (size.value > 1) {
          size.value = 1;
        }
        background.style.transform = `scale(${size.value})`;
      }
      console.log(size.value);
      // clearTimeout();
      // insideSection.value = false;
    // }, 100);
  //} 
  // insideSection.value = true;
  } 

  const percent = y / 100 * 2;
  if (percent > 100) {
    percent = 100;
  }
  if (percent < 0) {
    percent = 0;
  }
  document.body.style.setProperty('--srf-header-blend-percent', `${percent}%`);
}

// Referencia para el scroll de los elementos
const clientesRef = useTemplateRef('clientesRef');
const productosRef = useTemplateRef('productosRef');
const experienciaRef = useTemplateRef('experienciaRef');
const calidadRef = useTemplateRef('calidadRef');
const confianzaRef = useTemplateRef('confianzaRef');

onMounted(() => {
  lastScrollY = window.scrollY;

  // const image = document.querySelector('.scale-image');
  // image.style.transform = 'scale(1)';
  // setTimeout(() => {
  //   image.classList.add('bg-size-[110%_110%]');
  //   image.classList.remove('bg-size-[100%_100%]');
  //   scaleImage.value = true;
  // }, 5000);

  setInterval(() => {
    carouselIndex.value++;
  }, 5000);

  setTimeout(() => {
    carouselDuration.value++;
  }, 15000);



  nextTick(() => {
    const el = baresSection.value;
    const el2 = productosSection.value;
    if (!el) return;

    const observer3 = new IntersectionObserver(
      (entries) => {
        entries.forEach((entry) => {
          console.log(entry.isIntersecting);
          if (entry.isIntersecting) {
            entry.target.classList.remove('grayscale');
            entry.target.classList.remove('scale-100');
            entry.target.classList.add('scale-125');
          } else {
            entry.target.classList.add('grayscale');
            entry.target.classList.remove('scale-125');
            entry.target.classList.add('scale-100');
          }
        });
      },
      {
        root: null,
        // Márgenes negativos arriba y abajo: la "zona válida" es solo la franja central del viewport.
        // -45% arriba y -45% abajo ≈ solo el 10% central (más fino = más cerca del centro).
        // Ajusta los porcentajes: -40%/-40% = franja del 20%, -49%/-49% ≈ línea central.
        rootMargin: '-40% 0px -60% 0px',
        threshold: 0,
      }
    );

    observer3.observe(clientesRef.value);
    observer3.observe(productosRef.value);
    observer3.observe(experienciaRef.value);
    observer3.observe(calidadRef.value);
    observer3.observe(confianzaRef.value);

    observer.value = new IntersectionObserver(
      (entries) => {
        entries.forEach((entry) => {
          // entry.isIntersecting === true cuando el elemento cruza el viewport
          // entry.intersectionRatio, entry.boundingClientRect, etc.
          if (entry.isIntersecting) {
            isScaling.value = true;
          } else {
            isScaling.value = false;
          }
          ratio.value = entry.target.offsetTop;
          console.log(entry);
        });
      },
      {
        root: null,
        // Márgenes negativos arriba y abajo: la "zona válida" es solo la franja central del viewport.
        // -45% arriba y -45% abajo ≈ solo el 10% central (más fino = más cerca del centro).
        // Ajusta los porcentajes: -40%/-40% = franja del 20%, -49%/-49% ≈ línea central.
        rootMargin: '-40% 0px -40% 0px',
        threshold: 0,
      }
    );
    
    if (!el2) return;

    observer2.value = new IntersectionObserver(
      (entries) => {
        entries.forEach((entry) => {
          // entry.isIntersecting === true cuando el elemento cruza el viewport
          // entry.intersectionRatio, entry.boundingClientRect, etc.
          if (entry.isIntersecting) {
            isScaling2.value = true;
          } else {
            isScaling2.value = false;
          }
          ratio2.value = entry.target.offsetTop;
          console.log(entry);
        });
      },
      {
        root: null,
        // Márgenes negativos arriba y abajo: la "zona válida" es solo la franja central del viewport.
        // -45% arriba y -45% abajo ≈ solo el 10% central (más fino = más cerca del centro).
        // Ajusta los porcentajes: -40%/-40% = franja del 20%, -49%/-49% ≈ línea central.
        rootMargin: '-90% 0px 0% 0px',
        threshold: 0,
      }
    );

    observer.value.observe(el);
    observer2.value.observe(el2);
  });

  window.addEventListener('scroll', onWindowScroll, { passive: true });
});

onUnmounted(() => {
  window.removeEventListener('scroll', onWindowScroll);
  observer.value?.disconnect();
  observer.value = null;
  actividadResizeObs.value?.disconnect();
  actividadResizeObs.value = null;
});

//watch(scaleImage, (newVal) => {
//  if (newVal) {
//    const image = document.querySelector('.scale-image');
//    setTimeout(() => {
//      image.classList.add('bg-size-[100%_100%]');
//      image.classList.remove('bg-size-[110%_110%]');
//      scaleImage.value = false;
//    }, 5000);
//  } else {
//    const image = document.querySelector('.scale-image');
//    setTimeout(() => {
//      image.classList.add('bg-size-[110%_110%]');
//      image.classList.remove('bg-size-[100%_100%]');
//      scaleImage.value = true;
//    }, 5000);
//  }
//});

const activityActive = ref('mayorista')
const testimonialIndex = ref(0);

const ACTIVIDAD_SLIDER_VISIBLE = 3;
const actividadGapPx = 16;
/** padding horizontal del ul (p-4 = 16px × 2) */
const ACTIVIDAD_UL_PAD_X = 32;

const actividadSlides = [
  { long_text: 'Comercio al por mayor', image: 'https://cdn.pixabay.com/photo/2024/04/23/09/25/ai-generated-8714497_1280.jpg',label: 'Comercio al por mayor', text: 'de carne y productos cárnicos para profesionales y distribución.' },
  { image: 'https://cdn.pixabay.com/photo/2024/04/23/09/35/ai-generated-8714570_1280.jpg', label: 'Comercio al por menor', text: 'de carne y productos cárnicos en establecimientos especializados.' },
  { image: 'https://cdn.pixabay.com/photo/2024/04/17/07/00/ai-generated-8701491_1280.png', label: 'Procesado, envasado y conservación', text: 'de carne con máximas garantías de seguridad alimentaria.' },
  { image: 'https://cdn.pixabay.com/photo/2024/08/04/15/47/ai-generated-8944735_1280.jpg', label: 'Canal HORECA', text: 'suministro fiable al sector hostelero y restauración.' },
  { image: 'https://cdn.pixabay.com/photo/2024/04/23/09/35/ai-generated-8714567_1280.jpg', label: 'Trazabilidad y calidad', text: 'controles rigurosos y transparencia en toda la cadena de valor.' },
];

const actividadFirstIndex = ref(0);
const actividadSlideWidthPx = ref(0);
const actividadViewportWidthPx = ref(0);
/** Traslates negativos por índice, medidos en DOM (alinean con scrollWidth real) */
const actividadSnapTranslatePx = ref([]);
/** Mayor índice inicial alcanzable sin pasar el final de la pista */
const actividadMaxFirstIndexResolved = ref(0);
/** null = ningún slide expandido; número = índice expandido (2 columnas de ancho) */
const actividadExtendedIndex = ref(null);
const actividadDragOffset = ref(0);
const actividadDragging = ref(false);
let actividadPointerStartX = 0;

function actividadRefreshSnaps() {
  nextTick(() => {
    requestAnimationFrame(() => {
      const ul = actividadTrackRef.value;
      const vp = actividadViewportRef.value;
      if (!ul || !vp) return;
      const vpW = vp.clientWidth;
      const maxScroll = Math.max(0, ul.scrollWidth - vpW);
      const lis = [...ul.querySelectorAll('li')];
      if (lis.length === 0) return;
      if (maxScroll <= 0.5) {
        actividadSnapTranslatePx.value = lis.map(() => 0);
        actividadMaxFirstIndexResolved.value = 0;
        return;
      }
      const snaps = lis.map((li) => {
        const left = li.offsetLeft;
        return -Math.min(left, maxScroll);
      });
      actividadSnapTranslatePx.value = snaps;
      actividadMaxFirstIndexResolved.value = lis.length - 1;
    });
  });
}

function actividadLayoutMetrics() {
  const el = actividadViewportRef.value;
  if (!el) return;
  const w = el.getBoundingClientRect().width;
  if (w <= 0) return;
  actividadViewportWidthPx.value = w;
  const inner = w - ACTIVIDAD_UL_PAD_X;
  actividadSlideWidthPx.value =
    (inner - (ACTIVIDAD_SLIDER_VISIBLE - 1) * actividadGapPx) / ACTIVIDAD_SLIDER_VISIBLE;
  actividadRefreshSnaps();
}

function actividadSlideWidthAt(i, base, extIdx) {
  if (base <= 0) return 0;
  return i === extIdx ? 2 * base + actividadGapPx : base;
}

function actividadSlideStartOffset(k, base, extIdx) {
  const n = actividadSlides.length;
  if (k <= 0 || base <= 0) return 0;
  let x = 0;
  for (let i = 0; i < k; i++) {
    x += actividadSlideWidthAt(i, base, extIdx);
    if (i < n - 1) x += actividadGapPx;
  }
  return x;
}

const actividadTranslateXPx = computed(() => {
  const k = actividadFirstIndex.value;
  const snaps = actividadSnapTranslatePx.value;
  if (snaps.length > k) {
    return snaps[k] + actividadDragOffset.value;
  }
  const base = actividadSlideWidthPx.value;
  const ext = actividadExtendedIndex.value;
  if (base <= 0) return actividadDragOffset.value;
  return -actividadSlideStartOffset(k, base, ext) + actividadDragOffset.value;
});

watch(actividadMaxFirstIndexResolved, (m) => {
  if (actividadFirstIndex.value > m) actividadFirstIndex.value = m;
});

function actividadSlidePrev() {
  actividadFirstIndex.value = Math.max(0, actividadFirstIndex.value - 1);
}
function actividadSlideNext() {
  actividadFirstIndex.value = Math.min(
    actividadMaxFirstIndexResolved.value,
    actividadFirstIndex.value + 1
  );
}
function onActividadPointerDown(e) {
  if (e.button !== undefined && e.button !== 0) return;
  const t = e.target;
  if (t instanceof Element && t.closest('button, a, input, textarea, select, label')) return;
  actividadDragging.value = true;
  actividadPointerStartX = e.clientX;
  e.currentTarget.setPointerCapture(e.pointerId);
}
function onActividadPointerMove(e) {
  if (!actividadDragging.value) return;
  actividadDragOffset.value = e.clientX - actividadPointerStartX;
}
function onActividadPointerUp(e) {
  if (!actividadDragging.value) return;
  const threshold = 48;
  if (actividadDragOffset.value > threshold) actividadSlidePrev();
  else if (actividadDragOffset.value < -threshold) actividadSlideNext();
  actividadDragOffset.value = 0;
  actividadDragging.value = false;
  try {
    e.currentTarget.releasePointerCapture(e.pointerId);
  } catch {
    /* ignore */
  }
}

watch(
  actividadViewportRef,
  (vp) => {
    actividadResizeObs.value?.disconnect();
    actividadResizeObs.value = null;
    if (!vp) return;
    actividadLayoutMetrics();
    actividadResizeObs.value = new ResizeObserver(() => actividadLayoutMetrics());
    actividadResizeObs.value.observe(vp);
  },
  { flush: 'post' }
);

const bares = [
  {
    id: 'bar1',
    name: 'Github',
    desc: 'Bar 1 desc',
    color: '#27633E',
    image: githubImage
  },
  {
    id: 'bar2',
    name: 'Adidas',
    desc: 'Bar 2 desc',
    color: '#235937',
    image: adidasImage
  },
  {
    id: 'bar3',
    name: 'Ebay',
    desc: 'Bar 3 desc',
    color: '#2F4730',
    image: ebayImage
  },
  {
    id: 'bar4',
    name: 'Paypal',
    desc: 'Bar 4 desc',
    color: '#2F4730',
    image: paypalImage
  },
  {
    id: 'bar5',
    name: 'Picasso',
    desc: 'Bar 5 desc',
    color: '#2F4730',
    image: picassoImage
  },
  {
    id: 'bar3',
    name: 'Pixabay',
    desc: 'Bar 6 desc',
    color: '#2F4730',
    image: pixabayImage
  },
  {
    id: 'bar7',
    name: 'Sqlite',
    desc: 'Bar 7 desc',
    color: '#2F4730',
    image: sqliteImage
  },
  {
    id: 'bar8',
    name: 'Youtube',
    desc: 'Bar 8 desc',
    color: '#2F4730',
    image: youtubeImage
  },
  {
    id: 'bar9',
    name: 'Dog',
    desc: 'Bar 9 desc',
    color: '#2F4730',
    image: dogImage
  },
  {
    id: 'bar10',
    name: 'Vimeo',
    desc: 'Bar 10 desc',
    color: '#2F4730',
    image: vimeoImage
  }
]

const activities = [
  {
    id: 'mayorista',
    name: 'Comercio al por mayor',
    desc: 'Venta de carne y productos cárnicos al por mayor para profesionales del sector, distribuidores y canal HORECA.',
    color: '#27633E'
  },
  {
    id: 'minorista',
    name: 'Comercio al por menor',
    desc: 'Venta de carne y productos cárnicos en establecimientos especializados, con la calidad y el asesoramiento que nos caracterizan.',
    color: '#235937'
  },
  {
    id: 'procesado',
    name: 'Procesado y conservación',
    desc: 'Procesado, envasado y conservación de carne, garantizando la trazabilidad y las máximas condiciones de seguridad alimentaria.',
    color: '#2F4730'
  }
];

const values = [
  { value: 'Calidad', label: 'productos cárnicos seleccionados y controles rigurosos' },
  { value: 'Trazabilidad', label: 'desde el origen hasta su mesa' },
  { value: 'Experiencia', label: 'en el sector cárnico' }
];

const testimonials = [
  { text: 'La calidad y el trato con Industrias Cárnicas José Cabo hacen que confiemos en ellos desde hace años.', author: 'Cliente mayorista', role: 'Distribución alimentaria' },
  { text: 'En nuestro establecimiento solo trabajamos con proveedores que garantizan origen y frescura. José Cabo cumple con creces.', author: 'Cliente minorista', role: 'Carnicería especializada' }
];

// carousel
const carouselIndex = ref(0);

function extendedSlides(i) {
  actividadExtendedIndex.value = i;
  nextTick(() => actividadLayoutMetrics());
}

function collapsedSlides() {
  actividadExtendedIndex.value = null;
  nextTick(() => actividadLayoutMetrics());
}

function actividadLiStyle(i) {
  const base = actividadSlideWidthPx.value;
  const ext = actividadExtendedIndex.value;
  const bg = { backgroundImage: `url(${fondoSuave})` };
  if (base <= 0) {
    return { ...bg, flex: '0 0 calc((100% - 2rem) / 3)' };
  }
  const w = actividadSlideWidthAt(i, base, ext);
  return { ...bg, width: `${w}px`, flexBasis: `${w}px` };
}

</script>

<template>
  <div class="max-h-full bg-gradient-to-b via-10% from-[#e8f0ea] to-white  w-full max-w-full bg-white text-[#1a1a2e] box-border font-sans">
    <!-- Header -->
    <header class="sticky top-0 z-[100] menu-background">
      <div class="max-w-[1200px] mx-auto px-6 py-4 flex items-center justify-between">
        <a href="#" class="text-2xl font-bold text-[#27633E] no-underline">José Cabo</a>
        <nav class="hidden md:flex gap-7">
          <a href="#" class="text-[#1a1a2e] no-underline text-[0.95rem] hover:text-[#27633E]">Inicio</a>
          <a href="#actividad" class="text-[#1a1a2e] no-underline text-[0.95rem] hover:text-[#27633E]">Actividad</a>
          <a href="#servicios" class="text-[#1a1a2e] no-underline text-[0.95rem] hover:text-[#27633E]">Servicios</a>
          <a href="#contacto" class="text-[#1a1a2e] no-underline text-[0.95rem] hover:text-[#27633E]">Contacto</a>
        </nav>
        <div class="flex gap-3">
          <a href="#contacto" class="py-2.5 px-5 bg-[#27633E] text-white no-underline rounded-md font-semibold hover:bg-[#235937]">Contactar</a>
        </div>
      </div>
    </header>

    <!-- Hero -->
    <section class="py-20 px-6 pb-24 text-center md:py-12 md:px-4 md:pb-16">
      <div class="py-20">
        <h1 class="text-4xl md:text-5xl lg:text-6xl font-extrabold text-[#1a1a2e] mb-2">Industrias Cárnicas José Cabo</h1>
        <p class="text-xl md:text-2xl lg:text-3xl text-[#333] mb-3">Carne y productos cárnicos de confianza</p>
        <p class="text-[0.95rem] text-gray-500 mb-7">Comercio mayorista y minorista · Procesado, envasado y conservación</p>
        <a href="#actividad" class="inline-block py-3.5 px-8 bg-[#27633E] text-white no-underline rounded-lg font-semibold transition-colors hover:bg-[#235937]">Conocer nuestra actividad</a>
      </div>

      <!-- video funcionamiento app en vez de imagen -->
      <div class="rounded-xl bg-top-left bg-no-repeat bg-size-[100%_100%] scale-image  w-4/6 h-[500px] max-h-[500px] mx-auto overflow-hidden">
        <video muted loop class="scale-image2 w-full h-full" autoplay="true"  src="https://cdn.pixabay.com/video/2021/06/06/76681-559745365_large.mp4">No video</video>
      </div>
    </section>
    <section class="py-16 md:py-10 text-center overflow-hidden">
      <div  class="flex items-center min-h-[120px] mx-auto px-6 gap-10 flex justify-center items-center gap-20 relative max-w-[200vw] w-[200vw]">
        <ul class="flex items-center max-w-[100vw] flex-wrap gap-6 w-full min-h-[120px] items-center">
          <li v-for="(bar, i) in bares" :key="bar.id" class="absolute slide-carousel1 w-[80px]"
          :style="{ '--left': `calc(${((i) * bares.length)}% + 100%)`, '--left-start': `100%`, '--left-end': `-${(bares.length - i) * 10}%` }"
          >
            <div class="mb-0">
              <img :src="bar.image" alt="Bar" class="w-32">
            </div>
            <div class="text-center text-sm">
              {{ bar.name }}
            </div>
          </li>
        </ul>
        <ul class="flex items-center max-w-[100vw] flex-wrap gap-10 w-full min-h-[120px] items-center">
          <li v-for="(bar, i) in bares" :key="bar.id" class="absolute w-[80px]"
          :style="{ '--left': `calc(${((i) * bares.length)}%)`, '--left-end': `calc(-${(bares.length - i) * 10}% - 100%)`, '--left-4': `calc(${((i) * bares.length)}% + 100%)`, '--left-4-end': `calc(-${(bares.length - i) * 10}% )`  }"
          :class="{ 'slide-carousel3': carouselDuration == 0, 'slide-carousel4': carouselDuration >= 1 }"
          >
            <div class="mb-0">
              <img :src="bar.image" alt="Bar" class="w-32">
            </div>
            <div class="text-center text-sm">
              {{ bar.name }}
            </div>
          </li>
        </ul>
      </div>
    </section>
    <div class="flex flex-col gap-10 px-10">
      <section id="bares-section" ref="baresSection" class="border-40 border-[#27633E20] relative rounded-xl min-h-[500px] max-h-[600px] bg-cover bg-center bg-no-repeat overflow-hidden bg-transparent sticky top-50">
        <img src="https://cdn.pixabay.com/photo/2023/02/08/11/26/ai-generated-7776342_1280.jpg" alt="" class="w-full h-full object-cover">
        <div class="absolute border-20 border-[#27633E40]  w-auto h-[250px] max-h-[350px] bottom-[15%] right-10 rounded-xl overflow-hidden backdrop-blur-sm">
          <video muted loop class="w-full h-full object-cover" autoplay="true"  src="https://cdn.pixabay.com/video/2017/08/29/11628-231581034_large.mp4">No video</video>
        </div>
      </section>
      <section id="productos-section" ref="productosSection" class="border-40 border-[#27633E20] rounded-xl min-h-[500px] max-h-[600px] bg-cover bg-center bg-no-repeat overflow-hidden bg-transparent sticky top-50">
        <img src="https://cdn.pixabay.com/photo/2023/02/08/11/26/ai-generated-7776339_1280.jpg" alt="" class="w-full h-full object-cover">
        <div class="absolute border-20 border-[#27633E40]  w-auto h-[250px] max-h-[250px] bottom-[15%] right-10 rounded-xl overflow-hidden backdrop-blur-sm">
          <video muted loop class="w-full h-full object-cover" autoplay="true"  src="https://cdn.pixabay.com/video/2017/08/29/11625-231571945_large.mp4">No video</video>
        </div>
      </section>
    </div>

    <!-- Nuestra actividad -->
    <section id="actividad" class="py-16 md:py-10 text-center">
      <div
        class="w-full mx-auto transition-[max-width,padding] duration-300 ease-out"
        :class="
          actividadExtendedIndex !== null
            ? 'max-w-full px-3 sm:px-6'
            : 'max-w-full px-10'
        "
      >
        <div class="mb-6">
          <div class="flex justify-end gap-2">
            <button
              type="button"
              class="flex h-9 w-9 items-center justify-center rounded-md border border-gray-200 bg-white text-[#1a1a2e] shadow-sm hover:bg-gray-50 disabled:cursor-not-allowed disabled:opacity-40"
              aria-label="Anterior"
              :disabled="actividadFirstIndex <= 0"
              @click="actividadSlidePrev"
            >
              <svg class="h-5 w-5" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
                <path d="M15 6l-6 6 6 6" stroke-linecap="round" stroke-linejoin="round" />
              </svg>
            </button>
            <button
              type="button"
              class="flex h-9 w-9 items-center justify-center rounded-md border border-gray-200 bg-white text-[#1a1a2e] shadow-sm hover:bg-gray-50 disabled:cursor-not-allowed disabled:opacity-40"
              aria-label="Siguiente"
              :disabled="actividadFirstIndex >= actividadMaxFirstIndexResolved"
              @click="actividadSlideNext"
            >
              <svg class="h-5 w-5" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
                <path d="M9 6l6 6-6 6" stroke-linecap="round" stroke-linejoin="round" />
              </svg>
            </button>
          </div>
        </div>
        <div
          role="region"
          aria-roledescription="carrusel"
          aria-label="Pilares de actividad"
          class="mb-8 text-left"
        >
          <div
            ref="actividadViewportRef"
            class="overflow-hidden rounded-lg border border-gray-100 bg-white/60"
          >
            <ul
              ref="actividadTrackRef"
              class="list-none m-0 flex gap-4 p-4 select-none cursor-grab active:cursor-grabbing [touch-action:none]"
              :class="actividadDragging ? '' : 'transition-transform duration-300 ease-out'"
              :style="{ transform: `translate3d(${actividadTranslateXPx}px,0,0)` }"
              @pointerdown="onActividadPointerDown"
              @pointermove="onActividadPointerMove"
              @pointerup="onActividadPointerUp"
              @pointercancel="onActividadPointerUp"
            >
              <li
                v-for="(slide, i) in actividadSlides"
                :key="i"
                :id="`actividad-slide-${i}`"
                class="slide-item relative min-h-[450px] bg-cover bg-center bg-no-repeat shrink-0 rounded-md border border-gray-100/80 bg-white/80 text-gray-600 text-sm sm:text-[1.05rem] leading-snug box-border flex justify-center items-center flex-col p-8"
                :class="{ 'ring-2 ring-[#27633E]/25': actividadExtendedIndex === i }"
                :style="actividadLiStyle(i)"
              >
                <button
                  v-show="actividadExtendedIndex !== i"
                  type="button"
                  class="absolute z-20 top-4 right-4 rounded-full border border-gray-700 text-gray-700 transition-all duration-300 p-4 cursor-pointer"
                  @click.stop="extendedSlides(i)"
                >
                  <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-plus-icon lucide-plus"><path d="M5 12h14"/><path d="M12 5v14"/></svg>
                </button>
                <button
                  v-show="actividadExtendedIndex === i"
                  type="button"
                  class="absolute z-20 top-4 right-4 rounded-full border border-gray-700 text-gray-700 transition-all duration-300 p-4 cursor-pointer"
                  @click.stop="collapsedSlides()"
                >
                  <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-x-icon lucide-x"><path d="M18 6 6 18"/><path d="m6 6 12 12"/></svg>
                </button>
                <div v-if="actividadExtendedIndex !== i" class="flex flex-col items-center justify-end gap-10 flex-grow">
                  <div class="flex flex-col items-start justify-start gap-4 w-4/6 absolute top-10 left-10">
                    <strong class="text-[#1a1a2e] text-2xl font-bold">{{ slide.label }}</strong>
                  </div>
                  <img :src="slide.image" alt="Actividad" class="rounded-xl w-4/6 h-auto object-cover">
                </div>
                <div v-else class="flex items-center justify-end gap-20 flex-grow">
                  <div class="h-full flex flex-col items-start justify-between">
                    <strong class="text-[#1a1a2e] text-2xl font-bold">{{ slide.label }}</strong>
                    <span class="block self-end mb-10">{{ slide.text }}</span>
                  </div>
                  <img :src="slide.image" alt="Actividad" class="rounded-xl w-auto h-[200px] object-cover">
                </div>
              </li>
            </ul>
          </div>
        </div>
        <a href="#servicios" class="inline-block py-3.5 px-8 bg-[#27633E] text-white no-underline rounded-lg font-semibold hover:bg-[#235937]">Ver servicios</a>
      </div>
    </section>

    <!-- Estadísticas y hechos relevantes -->
    <section class="py-16 md:py-10 text-center">
      <div class="max-w-full grid grid-cols-1 md:grid-cols-3 gap-6 mx-auto px-6">
        <h2 class="col-span-1 md:col-span-3 text-2xl md:text-3xl font-bold text-center mb-8 text-[#1a1a2e]">Estadísticas y hechos relevantes</h2>
        <div class="col-span-1 md:col-span-3 grid grid-cols-1 md:grid-cols-2 gap-14">
          <!-- clientes -->
          <div ref="clientesRef" class="flex items-center h-44 grayscale origin-top-left justify-start">
            <div class="flex items-center justify-start h-full h-[stretch]">
              <div :style="{ backgroundImage: `url(${fondoSuave})` }" class="min-h-full bg-cover bg-center bg-no-repeat h-full w-auto flex items-center justify-center">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="block  w-30 h-30 shrink-0"><path d="m5 12 7-7 7 7"/><path d="M12 19V5"/></svg>
              </div>
              <div class="flex flex-col justify-center items-center text-[90px] p-8 h-full font-[500] bg-[#27633E] text-white leading-none">
                30B
                <span class="text-sm font-normal">Clientes</span>
              </div>
            </div>
          </div>
          <div class="text-2xl font-semibold">
            Los mejores clientes
          </div>
          <div ref="productosRef" class="flex items-center h-44 grayscale justify-start origin-top-left">
            <div class="flex items-center justify-start h-full h-[stretch]">
              <div :style="{ backgroundImage: `url(${fondoSuave})` }" class="min-h-full bg-cover bg-center bg-no-repeat h-full w-auto flex items-center justify-center">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="block  w-30 h-30 shrink-0"><path d="m5 12 7-7 7 7"/><path d="M12 19V5"/></svg>
              </div>
              <div class="flex flex-col justify-center items-center text-[90px] p-8 h-full font-[500] bg-[#27633E] text-white leading-none">
                200
                <span class="text-sm font-normal">Productos</span>
              </div>
            </div>
          </div>
          <div class="text-2xl font-semibold">
            Los mejores productos
          </div>
          <div ref="experienciaRef" class="flex items-center h-44 grayscale justify-start origin-top-left">
            <div class="flex items-center justify-start h-[stretch]">
              <div :style="{ backgroundImage: `url(${fondoSuave})` }" class="min-h-full bg-cover bg-center bg-no-repeat h-full w-auto flex items-center justify-center">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="block  w-30 h-30 shrink-0"><path d="m5 12 7-7 7 7"/><path d="M12 19V5"/></svg>
              </div>
              <div class="flex flex-col justify-center items-center text-[90px] p-8 h-full font-[500] bg-[#27633E] text-white leading-none">
                40
                <span class="text-sm font-normal">Años de experiencia</span>
              </div>
            </div>
          </div>
          <div class="text-2xl font-semibold">
            Los mejores años de experiencia
          </div>
          <div ref="calidadRef" class="flex items-center h-44 grayscale justify-start origin-top-left">
            <div class="flex items-center justify-start h-full h-[stretch]">
              <div :style="{ backgroundImage: `url(${fondoSuave})` }" class="min-h-full bg-cover bg-center bg-no-repeat h-full w-auto flex items-center justify-center">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="block  w-30 h-30 shrink-0"><path d="m5 12 7-7 7 7"/><path d="M12 19V5"/></svg>
              </div>
              <div class="flex flex-col justify-center items-center text-[90px] p-8 h-full font-[500] bg-[#27633E] text-white leading-none">
                100%
                <span class="text-sm font-normal">Calidad</span>
              </div>
            </div>
          </div>
          <div class="text-2xl font-semibold">
            Los mejores controles de calidad
          </div>
          <div ref="confianzaRef" class="flex items-center h-44 grayscale justify-start origin-top-left">
            <div class="flex items-center justify-start h-full h-[stretch]">
              <div :style="{ backgroundImage: `url(${fondoSuave})` }" class="min-h-full bg-cover bg-center bg-no-repeat h-full w-auto flex items-center justify-center">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="block  w-30 h-30 shrink-0"><path d="m5 12 7-7 7 7"/><path d="M12 19V5"/></svg>
              </div>
              <div class="flex flex-col justify-center items-center text-[90px] p-8 h-full font-[500] bg-[#27633E] text-white leading-none">
                100%
                <span class="text-sm font-normal">Confianza</span>
              </div>
            </div>
          </div>
          <div class="text-2xl font-semibold">
            Los mejores controles de confianza
          </div>
        </div>
      </div>
    </section>

    <!-- Servicios / Áreas -->
    <section id="servicios" class="py-16 md:py-10 ">
      <div class="max-w-[1200px] mx-auto px-6">
        <h2 class="text-2xl md:text-3xl lg:text-4xl font-bold text-center mb-8 text-[#1a1a2e]">Áreas de actividad</h2>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
          <article
            v-for="act in activities"
            :key="act.id"
            class="border-2 border-gray-200 rounded-xl overflow-hidden transition-all duration-200 hover:shadow-lg"
            :class="{ 'shadow-lg': activityActive === act.id }"
            :style="activityActive === act.id ? { borderColor: act.color, boxShadow: '0 8px 24px rgba(0,0,0,.08)' } : {}"
            @mouseenter="activityActive = act.id"
          >
            <div class="p-6 h-full">
              <h3 class="text-lg mb-2" :style="{ color: act.color }">{{ act.name }}</h3>
              <p class="text-sm text-gray-600 mb-4 leading-normal">{{ act.desc }}</p>
              <a href="#contacto" class="font-semibold no-underline" :style="{ color: act.color }">Solicitar información</a>
            </div>
          </article>
        </div>
      </div>
    </section>

    <!-- Valores -->
    <section class="py-16 md:py-10 text-center">
      <div class="max-w-[1200px] mx-auto px-6">
        <h2 class="text-2xl md:text-3xl font-bold text-center mb-8 text-[#1a1a2e]">Nuestros pilares</h2>
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-8 text-center">
          <div v-for="(item, i) in values" :key="i" class="p-6">
            <span class="block text-2xl md:text-3xl font-extrabold text-[#27633E] mb-2">{{ item.value }}</span>
            <span class="text-[0.95rem] text-gray-600">{{ item.label }}</span>
          </div>
        </div>
      </div>
    </section>

    <!-- Compromiso -->
    <section class="py-16 md:py-10 text-center bg-[#1a1a2e] text-white">
      <div class="max-w-[1200px] mx-auto px-6">
        <h2 class="text-2xl md:text-3xl font-bold text-center mb-8 text-white">Compromiso con el sector</h2>
        <ul class="list-none p-0 mb-8 text-left max-w-[560px] mx-auto">
          <li class="mb-3 text-gray-200">Procesado y conservación con las máximas garantías de seguridad alimentaria</li>
          <li class="mb-3 text-gray-200">Atención tanto al canal mayorista como al comercio minorista especializado</li>
          <li class="mb-3 text-gray-200">Trazabilidad y calidad en toda la cadena de valor</li>
        </ul>
        <a href="#contacto" class="inline-block py-3.5 px-8 bg-[#27633E] text-white no-underline rounded-lg font-semibold hover:bg-[#235937]">Contactar</a>
      </div>
    </section>

    <!-- Testimonios -->
    <section class="py-16 md:py-10">
      <div class="max-w-[1200px] mx-auto px-6">
        <h2 class="text-2xl md:text-3xl font-bold text-center mb-8 text-[#1a1a2e]">Confían en nosotros</h2>
        <div class="max-w-[720px] mx-auto p-10 rounded-2xl text-center">
          <p class="text-xl leading-relaxed text-gray-700 mb-5">"{{ testimonials[testimonialIndex].text }}"</p>
          <p class="font-bold text-[#1a1a2e] mb-1">{{ testimonials[testimonialIndex].author }}</p>
          <p class="text-sm text-gray-600 mb-6">{{ testimonials[testimonialIndex].role }}</p>
          <div class="flex justify-center gap-2">
            <button
              v-for="(t, i) in testimonials"
              :key="i"
              type="button"
              class="w-2.5 h-2.5 rounded-full border-0 cursor-pointer p-0 transition-transform"
              :class="i === testimonialIndex ? 'bg-[#27633E] scale-125' : 'bg-gray-300'"
              @click="testimonialIndex = i"
            />
          </div>
        </div>
      </div>
    </section>

    <!-- CTA Contacto -->
    <section id="contacto" class="py-16 md:py-10 text-center bg-gradient-to-br from-[#27633E] to-[#235937] text-white">
      <div class="max-w-[1200px] mx-auto px-6">
        <h2 class="text-2xl md:text-3xl font-bold text-center mb-8 text-white">Contacte con nosotros</h2>
        <p class="mb-6 text-lg opacity-95">¿Necesita carne y productos cárnicos para su negocio? Consúltenos sin compromiso.</p>
        <a href="mailto:contacto@carnesjosecabo.es" class="inline-block py-4 px-10 bg-white text-[#27633E] no-underline rounded-lg font-semibold text-lg hover:bg-gray-100">Solicitar información</a>
      </div>
    </section>

    <!-- Footer -->
    <footer class="text-gray-400">
      <div class="bg-black min-h-[600px] relative z-10 flex flex-col justify-between items-center">
        <p class=" font-semibold text-white mb-2 text-center">Industrias Cárnicas José Cabo, S.L.</p>
        <p class=" mb-6 text-center">Comercio al por mayor y menor de carne y productos cárnicos · Procesado, envasado y conservación de carne</p>
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mb-8 text-center md:text-left">
          <div>
            <p class="text-white font-medium  mb-2">Dirección</p>
            <p class="">C/ Vía Salaria, 24</p>
            <p class="">P.I. Fuentequintillo</p>
            <p class="">41700 Dos Hermanas</p>
          </div>
          <div>
            <p class="text-white font-medium  mb-2">Contacto</p>
            <p class=""><a href="tel:+34955690933" class="text-gray-400 no-underline hover:text-white">955 690 933</a></p>
            <p class=""><a href="mailto:contacto@carnesjosecabo.es" class="text-gray-400 no-underline hover:text-white">contacto@carnesjosecabo.es</a></p>
          </div>
          <div>
            <p class="text-white font-medium  mb-2">Web</p>
            <p><a href="http://www.carnesjosecabo.es/" target="_blank" rel="noopener noreferrer" class="text-gray-400 no-underline hover:text-white">www.carnesjosecabo.es</a></p>
          </div>
          <div class="flex flex-col justify-start items-center md:items-start">
            <p class="text-white font-medium  mb-2">Enlaces</p>
            <div class="flex flex-wrap justify-center md:justify-start gap-4">
              <a href="#actividad" class="text-gray-400 no-underline  hover:text-white">Actividad</a>
              <a href="#servicios" class="text-gray-400 no-underline  hover:text-white">Servicios</a>
              <a href="#contacto" class="text-gray-400 no-underline  hover:text-white">Contacto</a>
            </div>
          </div>
        </div>
        <p class="m-0 opacity-80 text-center">© Industrias Cárnicas José Cabo, S.L. Todos los derechos reservados.</p>
      </div>
      <div :style="{ backgroundImage: `url(${fondoSuave})` }" class="bg-cover bg-center bg-no-repeat sticky z-0 h-[600px] bottom-0 left-0 right-0 flex items-end">
        <div class="text-[320px] absolute bottom-0 right-0 h-4/5">
          Victor
        </div>
      </div>
    </footer>
  </div>
</template>


<style scoped>
.scale-image {
  transition: background-size 0.8s ease-in-out;
}

.scale-image2 {
   animation: video 15s ease-in-out infinite;
}

@keyframes video {
  0% {
    transform: scale(1, 1);
  }
  100% {
    transform: scale(1.1, 1.1);
  }
}

@keyframes carousel1 {
  0% {
    left: 110%;
  }
  100% {
    left: -100%;
  }
}

@keyframes carousel2 {
  0% {
    left: 110%;
  }
  100% {
    left: -100%;
  }
}

@keyframes slide-carousel {
  0% {
    transform: translateX(50%);
  }
  100% {
    transform: translateX(-50%);
  }
}

@keyframes slide-carousel1 {
  0% {
    left: var(--left);
  }
  100% {
    left: var(--left-end);
  }
}

@keyframes slide-carousel4 {
  0% {
    left: var(--left-4);
  }
  100% {
    left: var(--left-4-end);
  }
}

@keyframes slide-carousel3 {
  0% {
    left: var(--left);
  }
  100% {
    left: var(--left-end);
  }
}

@keyframes slide-carousel2 {
  0% {
    transform: translateX(50%);
  }
  100% {
    transform: translateX(-50%);
  }
}

#slider {
  animation: carousel1 24s linear infinite;
}

#slider2 {
  animation: carousel2 24s linear infinite;
}

#slide-carousel {
  animation: slide-carousel 24s linear infinite;
}

.slide-carousel1 {
  animation: slide-carousel1 30s linear infinite;
}

.slide-carousel3 {
  animation: slide-carousel3 30s linear infinite;
}

.slide-carousel4 {
  animation: slide-carousel4 30s linear infinite;
}

#slide-carousel2 {
  animation: slide-carousel2 24s linear infinite;
}

.menu-background {
  background-color: color-mix(in oklab, #e8f0ea 100%, #ffffff 0%);
  background-color: color-mix(in oklab, #e8f0ea calc(100% - var(--srf-header-blend-percent)), #ffffff var(--srf-header-blend-percent));;
}

</style>