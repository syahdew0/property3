<template>
  <section class="bg-slate-50 py-20 lg:py-24">
    <div class="section-container">
      <!-- Header -->
      <div class="text-center max-w-3xl mx-auto mb-12">
        <div class="section-badge mb-4">
          <i class="fas fa-concierge-bell"></i>
          {{ sectionState.badge }}
        </div>
        <h2 class="section-title mb-4">{{ sectionState.title }}</h2>
        <p class="section-subtitle mx-auto">{{ sectionState.subtitle }}</p>
      </div>
      
      <!-- Services Grid -->
      <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6 lg:gap-8">
        <div
          v-for="(service, index) in sectionState.items"
          :key="index"
          class="group bg-white rounded-2xl p-6 lg:p-8 shadow-sm border border-slate-100 hover:shadow-xl hover:-translate-y-2 transition-all duration-300"
        >
          <!-- Icon -->
          <div class="w-16 h-16 rounded-2xl bg-gradient-to-br from-secondary/20 to-secondary/5 flex items-center justify-center mb-6 group-hover:scale-110 transition-transform duration-300">
            <i :class="[service.icon || 'fas fa-home', 'text-2xl text-secondary']"></i>
          </div>
          
          <!-- Content -->
          <h3 class="text-xl font-bold text-slate-900 mb-3 group-hover:text-primary transition-colors">
            {{ service.title }}
          </h3>
          <p class="text-slate-600 leading-relaxed">
            {{ service.content }}
          </p>
          
          <!-- Link -->
          <div class="mt-6 pt-4 border-t border-slate-100">
            <a href="#" class="inline-flex items-center gap-2 text-secondary font-medium hover:gap-3 transition-all">
              Pelajari Lebih Lanjut
              <i class="fas fa-arrow-right transition-transform group-hover:translate-x-1"></i>
            </a>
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
  badge: 'Layanan Kami',
  title: 'Solusi Lengkap untuk Kebutuhan Properti',
  subtitle: 'Kami menyediakan berbagai layanan profesional untuk membantu Anda dalam setiap aspek transaksi properti.',
  items: [
    {
      icon: 'fas fa-home',
      title: 'Jual Beli Properti',
      content: 'Layanan jual beli properti dengan proses yang mudah, transparan, dan aman untuk semua pihak.',
    },
    {
      icon: 'fas fa-key',
      title: 'Sewa Properti',
      content: 'Temukan properti untuk disewa atau sewakan properti Anda dengan bantuan tim profesional kami.',
    },
    {
      icon: 'fas fa-chart-line',
      title: 'Investasi Properti',
      content: 'Konsultasi investasi properti untuk memaksimalkan keuntungan dan pertumbuhan aset Anda.',
    },
    {
      icon: 'fas fa-file-contract',
      title: 'Legalitas Properti',
      content: 'Bantuan pengurusan dokumen dan legalitas properti untuk keamanan transaksi Anda.',
    },
    {
      icon: 'fas fa-calculator',
      title: 'Penilaian Properti',
      content: 'Layanan appraisal profesional untuk mengetahui nilai pasar properti Anda secara akurat.',
    },
    {
      icon: 'fas fa-handshake',
      title: 'Konsultasi Gratis',
      content: 'Konsultasi gratis dengan tim ahli kami untuk menemukan solusi terbaik kebutuhan properti Anda.',
    },
  ],
};

const sectionState = ref({ ...baseSection });

// Helper functions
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

const getItemByTag = (tag, allData) => {
  const section = allData?.[tag];
  if (!section) return [];
  const parseItem = (item) => parse(item) || {};
  return Array.isArray(section) ? section.map(parseItem) : [parseItem(section)];
};

// Apply CMS content
const applyContentFromProps = () => {
  const cached = getCachedHomeData();
  const source =
    (props.pageData && Object.keys(props.pageData || {}).length && props.pageData) ||
    cached ||
    {};

  const getField = (obj, key1, key2) => (obj ? obj[key1] || obj[key2] || '' : '');

  const badgeObj = getItemByTag('service_badge9', source)[0] || {};
  const mainObj = getItemByTag('service_main9', source)[0] || {};
  const itemArr = getItemByTag('service_item9', source);

  sectionState.value = {
    badge: getField(badgeObj, 'title', 'content') || baseSection.badge,
    title: getField(mainObj, 'title', 'heading') || baseSection.title,
    subtitle: getField(mainObj, 'content', 'subtitle') || baseSection.subtitle,
    items: itemArr.length > 0
      ? itemArr.map(item => ({
          icon: item?.icon || 'fas fa-home',
          title: item?.title || '',
          content: item?.content || '',
        }))
      : baseSection.items,
  };
};

watch(
  () => props.pageData,
  () => applyContentFromProps(),
  { deep: true, immediate: true }
);

onMounted(() => {
  applyContentFromProps();
});
</script>
