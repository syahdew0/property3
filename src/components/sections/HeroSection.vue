<template>
  <section class="relative min-h-screen bg-gradient-to-br from-white via-slate-50 to-emerald-50/30 overflow-hidden">
    <!-- Decorative Background Elements -->
    <div class="absolute top-0 right-0 w-1/2 h-full bg-gradient-to-l from-emerald-100/50 to-transparent"></div>
    <div class="absolute top-20 right-20 w-96 h-96 bg-emerald-200/30 rounded-full blur-3xl"></div>
    <div class="absolute bottom-20 left-20 w-72 h-72 bg-teal-200/20 rounded-full blur-3xl"></div>
    
    <!-- Grid Pattern -->
    <div class="absolute inset-0 opacity-[0.03]" style="background-image: radial-gradient(circle, #059669 1px, transparent 1px); background-size: 40px 40px;"></div>
    
    <div class="relative section-container pt-24 lg:pt-32">
      <div class="grid lg:grid-cols-2 gap-8 lg:gap-16 items-center">
        
        <!-- Left Column - Image -->
        <div class="relative order-2 lg:order-1">
          <!-- Main Image -->
          <div class="relative z-10">
            <div class="relative rounded-[2rem] overflow-hidden shadow-2xl shadow-emerald-900/10">
              <img
                :src="sectionState.image"
                :alt="sectionState.imageTitle"
                class="w-full h-[450px] lg:h-[550px] object-cover"
              />
              <!-- Price Badge -->
              <div class="absolute top-6 left-6">
                <div class="px-4 py-2 bg-white/95 backdrop-blur-sm rounded-xl shadow-lg">
                  <span class="text-emerald-600 font-bold text-sm">{{ sectionState.imageBadges[0] || '500+' }} Properti</span>
                </div>
              </div>
              
              <!-- Bottom Info Card -->
              <div class="absolute bottom-0 left-0 right-0 p-6 bg-gradient-to-t from-slate-900/90 via-slate-900/60 to-transparent">
                <h3 class="text-white font-bold text-xl mb-2">{{ sectionState.imageTitle }}</h3>
                <div class="flex flex-wrap gap-3">
                  <span 
                    v-for="(info, idx) in sectionState.imageInfo" 
                    :key="idx" 
                    class="inline-flex items-center gap-1.5 px-3 py-1 bg-white/20 backdrop-blur-sm rounded-full text-white text-sm"
                  >
                    <i class="fas fa-check text-emerald-400 text-xs"></i>
                    {{ info }}
                  </span>
                </div>
              </div>
            </div>
          </div>
          
          <!-- Floating Stats Card -->
          <!-- <div class="absolute -bottom-6 -right-6 lg:bottom-12 lg:-right-12 z-20">
            <div class="bg-white rounded-2xl p-5 shadow-xl shadow-slate-900/10 border border-slate-100">
              <div class="flex items-center gap-4">
                <div class="w-14 h-14 rounded-xl bg-gradient-to-br from-emerald-500 to-teal-500 flex items-center justify-center">
                  <i class="fas fa-home text-white text-xl"></i>
                </div>
                <div>
                  <p class="text-2xl font-bold text-slate-900">{{ sectionState.attributes[0]?.value || '500+' }}</p>
                  <p class="text-slate-500 text-sm">{{ sectionState.attributes[0]?.label || 'Properti' }}</p>
                </div>
              </div>
            </div>
          </div> -->
          
          <!-- Decorative ring -->
          <div class="absolute -top-8 -left-8 w-32 h-32 border-4 border-emerald-200 rounded-full hidden lg:block"></div>
        </div>
        
        <!-- Right Column - Content -->
        <div class="order-1 lg:order-2 space-y-6 lg:space-y-8">
          <!-- Badge -->
          <div class="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-emerald-100 text-emerald-700 border border-emerald-200">
            <i class="fas fa-star text-xs"></i>
            <span class="text-sm font-semibold">{{ sectionState.badge }}</span>
          </div>
          
          <!-- Title -->
          <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 leading-[1.1]">
            {{ sectionState.title }}
            <span class="block mt-2 bg-gradient-to-r from-emerald-600 to-teal-500 bg-clip-text text-transparent">
              {{ sectionState.highlight }}
            </span>
          </h1>
          
          <!-- Subtitle -->
          <p class="text-lg sm:text-xl text-slate-600 max-w-lg leading-relaxed">
            {{ sectionState.subtitle }}
          </p>
          
          <!-- Buttons -->
          <div class="flex flex-col sm:flex-row gap-4 pt-2">
            <router-link
              :to="sectionState.primaryButton.link"
              class="inline-flex items-center justify-center gap-2 px-7 py-4 rounded-xl bg-gradient-to-r from-emerald-600 to-teal-500 text-white font-semibold text-lg shadow-lg shadow-emerald-500/30 hover:shadow-xl hover:shadow-emerald-500/40 hover:-translate-y-0.5 transition-all duration-200"
            >
              <i class="fas fa-search"></i>
              {{ sectionState.primaryButton.text }}
            </router-link>
            <router-link
              :to="sectionState.secondaryButton.link"
              class="inline-flex items-center justify-center gap-2 px-7 py-4 rounded-xl border-2 border-slate-300 text-slate-700 font-semibold text-lg hover:border-emerald-500 hover:text-emerald-600 hover:bg-emerald-50 transition-all duration-200"
            >
              <i class="fas fa-comments"></i>
              {{ sectionState.secondaryButton.text }}
            </router-link>
          </div>
          
          <!-- Stats Row -->
          <div class="flex flex-wrap gap-8 pt-6 border-t border-slate-200">
            <div
              v-for="(attr, index) in sectionState.attributes"
              :key="index"
              class="text-center"
            >
              <div class="text-3xl sm:text-4xl font-extrabold text-slate-900">{{ attr.value }}</div>
              <div class="text-slate-500 text-sm mt-1">{{ attr.label }}</div>
            </div>
          </div>
          
          <!-- Trust Badges -->
          <div class="flex items-center gap-4 pt-4">
            <div class="flex -space-x-3">
              <div class="w-10 h-10 rounded-full bg-emerald-100 border-2 border-white flex items-center justify-center">
                <i class="fas fa-user text-emerald-600 text-sm"></i>
              </div>
              <div class="w-10 h-10 rounded-full bg-teal-100 border-2 border-white flex items-center justify-center">
                <i class="fas fa-user text-teal-600 text-sm"></i>
              </div>
              <div class="w-10 h-10 rounded-full bg-cyan-100 border-2 border-white flex items-center justify-center">
                <i class="fas fa-user text-cyan-600 text-sm"></i>
              </div>
              <div class="w-10 h-10 rounded-full bg-slate-800 border-2 border-white flex items-center justify-center">
                <span class="text-white text-xs font-bold">+99</span>
              </div>
            </div>
            <div class="text-sm text-slate-600">
              <span class="font-semibold text-slate-900">1000+</span> klien puas
            </div>
          </div>
        </div>
      </div>
    </div>
    
    <!-- Bottom Wave -->
    <div class="absolute bottom-0 left-0 right-0">
      <svg viewBox="0 0 1440 120" fill="none" xmlns="http://www.w3.org/2000/svg" class="w-full h-auto">
        <path d="M0 120L60 110C120 100 240 80 360 70C480 60 600 60 720 65C840 70 960 80 1080 85C1200 90 1320 90 1380 90L1440 90V120H1380C1320 120 1200 120 1080 120C960 120 840 120 720 120C600 120 480 120 360 120C240 120 120 120 60 120H0Z" fill="white"/>
      </svg>
    </div>
  </section>
</template>

<script setup>
import { ref, watch, onMounted } from 'vue';

// Storage key untuk cache
const HOME_PAGE = 'Home';
const HOME_STORAGE_KEY = `customPageData:${HOME_PAGE}`;

/* global defineProps */
const props = defineProps({
  pageData: {
    type: Object,
    default: () => ({}),
  },
});

// Base/default values
const baseSection = {
  badge: 'Platform Properti #1 Indonesia',
  title: 'Temukan Hunian',
  highlight: 'Impian Anda',
  subtitle: 'Jelajahi ribuan pilihan properti terbaik dengan harga terjangkau dan lokasi strategis.',
  primaryButton: { text: 'Cari Properti', link: '/listing' },
  secondaryButton: { text: 'Konsultasi Gratis', link: '/contact' },
  image: 'https://images.unsplash.com/photo-1600596542815-ffad4c1539a9?w=800&q=80',
  imageTitle: 'Modern Minimalist Villa',
  imageBadges: ['500+', '100%'],
  imageInfo: ['Premium Location', 'Best Price'],
  attributes: [
    { value: '500+', label: 'Properti' },
    { value: '1000+', label: 'Klien Puas' },
    { value: '50+', label: 'Developer' },
  ],
};

const sectionState = ref({ ...baseSection });

// Helper: get cached home data from localStorage
const getCachedHomeData = () => {
  if (typeof window === 'undefined') return null;
  try {
    const raw = localStorage.getItem(HOME_STORAGE_KEY);
    return raw ? JSON.parse(raw) : null;
  } catch (error) {
    console.warn('Failed to read cached home data', error);
    return null;
  }
};

// Helper: parse JSON string or return object
const parse = (data) => {
  if (!data) return null;
  if (typeof data === 'string') {
    try {
      return JSON.parse(data);
    } catch (err) {
      return null;
    }
  }
  return data;
};

// Helper: get item by tag from all data
const getItemByTag = (tag, allData) => {
  const section = allData?.[tag];
  if (!section) return [];
  const parseItem = (item) => parse(item) || {};
  return Array.isArray(section) ? section.map(parseItem) : [parseItem(section)];
};

// Apply content from props or cache
const applyContentFromProps = () => {
  const cached = getCachedHomeData();
  const source =
    (props.pageData && Object.keys(props.pageData || {}).length && props.pageData) ||
    cached ||
    {};

  const getField = (obj, key1, key2) => (obj ? obj[key1] || obj[key2] || '' : '');

  // Get data from tags
  const badgeObj = getItemByTag('home_badge9', source)[0] || {};
  const mainObj = getItemByTag('home_main9', source)[0] || {};
  const primaryBtnObj = getItemByTag('home_buttonDaftar9', source)[0] || {};
  const secondaryBtnObj = getItemByTag('home_buttonKonsul9', source)[0] || {};
  const imageTitleObj = getItemByTag('home_image_title9', source)[0] || {};
  const attrItems = getItemByTag('home_atribut9', source);
  const imageBadgeItems = getItemByTag('home_badge_image9', source);
  const imageInfoItems = getItemByTag('home_image_info9', source);

  sectionState.value = {
    badge: getField(badgeObj, 'title', 'content') || baseSection.badge,
    title: getField(mainObj, 'title', 'heading') || baseSection.title,
    highlight: getField(imageTitleObj, 'title', 'content') || baseSection.highlight,
    subtitle: getField(mainObj, 'content', 'subtitle') || baseSection.subtitle,
    primaryButton: {
      text: getField(primaryBtnObj, 'title', 'text') || baseSection.primaryButton.text,
      link: getField(primaryBtnObj, 'link', 'Link') || baseSection.primaryButton.link,
    },
    secondaryButton: {
      text: getField(secondaryBtnObj, 'title', 'text') || baseSection.secondaryButton.text,
      link: getField(secondaryBtnObj, 'link', 'Link') || baseSection.secondaryButton.link,
    },
    image: getField(imageTitleObj, 'image', 'img') || baseSection.image,
    imageTitle: getField(imageTitleObj, 'title', 'heading') || baseSection.imageTitle,
    imageBadges: imageBadgeItems.length > 0
      ? imageBadgeItems.map(item => item?.title || item?.content || '')
      : baseSection.imageBadges,
    imageInfo: imageInfoItems.length > 0
      ? imageInfoItems.map(item => item?.title || item?.content || '')
      : baseSection.imageInfo,
    attributes: attrItems.length > 0
      ? attrItems.map(item => ({
          value: item?.title || '',
          label: item?.content || '',
        }))
      : baseSection.attributes,
  };
};

// Watch for pageData changes
watch(
  () => props.pageData,
  () => applyContentFromProps(),
  { deep: true, immediate: true }
);

onMounted(() => {
  applyContentFromProps();
});
</script>
