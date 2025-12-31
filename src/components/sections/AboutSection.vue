<template>
  <section class="bg-slate-50 py-20 lg:py-24">
    <div class="section-container">
      <div class="grid lg:grid-cols-2 gap-12 lg:gap-16 items-center">
        <!-- Image -->
        <div class="relative order-2 lg:order-1">
          <div class="relative z-10 rounded-3xl overflow-hidden shadow-2xl">
            <img
              :src="sectionState.image"
              :alt="sectionState.title"
              class="w-full h-[400px] lg:h-[500px] object-cover"
            />
          </div>
          <!-- Decorative Elements -->
          <div class="absolute -bottom-6 -right-6 w-48 h-48 bg-secondary/20 rounded-3xl -z-10"></div>
          <div class="absolute -top-6 -left-6 w-32 h-32 bg-primary/10 rounded-3xl -z-10"></div>
          
          <!-- Experience Badge -->
          <!-- <div class="absolute -bottom-4 -right-4 lg:bottom-8 lg:-right-8 glass-card p-5 shadow-xl">
            <div class="text-center">
              <div class="text-4xl font-bold text-primary">10+</div>
              <div class="text-slate-600 text-sm mt-1">Tahun Pengalaman</div>
            </div>
          </div> -->
        </div>
        
        <!-- Content -->
        <div class="order-1 lg:order-2 space-y-6">
          <!-- Badge -->
          <div class="section-badge">
            <i class="fas fa-building"></i>
            {{ sectionState.badge }}
          </div>
          
          <!-- Title -->
          <h2 class="section-title">
            {{ sectionState.title }}
          </h2>
          
          <!-- Paragraph -->
          <p class="text-slate-600 text-lg leading-relaxed">
            {{ sectionState.paragraph }}
          </p>
          
          <!-- Attributes -->
          <div class="grid sm:grid-cols-2 gap-4 pt-4">
            <div
              v-for="(attr, index) in sectionState.attributes"
              :key="index"
              class="flex items-start gap-4 p-4 rounded-xl bg-white shadow-sm border border-slate-100"
            >
              <div class="w-12 h-12 flex-shrink-0 flex items-center justify-center rounded-xl bg-secondary/10 text-secondary">
                <i class="fas fa-check text-lg"></i>
              </div>
              <div>
                <h4 class="font-semibold text-slate-900">{{ attr.title }}</h4>
                <p class="text-slate-600 text-sm mt-1">{{ attr.content }}</p>
              </div>
            </div>
          </div>
          
          <!-- CTA -->
          <div class="pt-4">
            <router-link to="/contact" class="btn-primary">
              <i class="fas fa-arrow-right"></i>
              Hubungi Kami
            </router-link>
          </div>
        </div>
      </div>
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
  badge: 'Tentang Kami',
  title: 'Partner Terpercaya untuk Kebutuhan Properti Anda',
  paragraph: 'Kami adalah perusahaan properti yang berdedikasi untuk membantu Anda menemukan hunian impian. Dengan pengalaman lebih dari 10 tahun di industri ini, kami telah membantu ribuan keluarga mendapatkan rumah ideal mereka.',
  image: 'https://images.unsplash.com/photo-1600596542815-ffad4c1539a9?w=800&q=80',
  attributes: [
    { title: 'Terpercaya', content: 'Dipercaya oleh ribuan klien' },
    { title: 'Profesional', content: 'Tim ahli berpengalaman' },
    { title: 'Transparan', content: 'Proses yang jelas dan terbuka' },
    { title: 'Berkualitas', content: 'Properti pilihan terbaik' },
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
  const badgeObj = getItemByTag('about_badge9', source)[0] || {};
  const mainObj = getItemByTag('about_main9', source)[0] || {};
  const attrItems = getItemByTag('about_atribut9', source);

  sectionState.value = {
    badge: getField(badgeObj, 'title', 'content') || baseSection.badge,
    title: getField(mainObj, 'title', 'heading') || baseSection.title,
    paragraph: getField(mainObj, 'content', 'description') || baseSection.paragraph,
    image: getField(mainObj, 'image', 'img') || baseSection.image,
    attributes: attrItems.length > 0
      ? attrItems.map(item => ({
          title: item?.title || '',
          content: item?.content || '',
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
