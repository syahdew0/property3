<template>
  <section class="bg-slate-50 py-20 lg:py-24">
    <div class="section-container">
      <div class="grid lg:grid-cols-2 gap-12 lg:gap-16 items-start">
        <!-- Left Column - Header -->
        <div class="lg:sticky lg:top-32">
          <div class="section-badge mb-4">
            <i class="fas fa-question-circle"></i>
            {{ sectionState.badge }}
          </div>
          <h2 class="section-title mb-4">{{ sectionState.title }}</h2>
          <p class="section-subtitle mb-8">{{ sectionState.subtitle }}</p>
          
          <div class="bg-white rounded-2xl p-6 border border-slate-100 shadow-sm">
            <h3 class="font-bold text-slate-900 mb-2">{{ sectionState.contactTitle }}</h3>
            <p class="text-slate-600 text-sm mb-4">{{ sectionState.contactSubtitle }}</p>
            <router-link :to="sectionState.buttonLink" class="btn-primary w-full justify-center">
              <i class="fas fa-comments"></i>
              {{ sectionState.buttonText }}
            </router-link>
          </div>
        </div>
        
        <!-- Right Column - FAQ Items -->
        <div class="space-y-4">
          <div
            v-for="(item, index) in sectionState.items"
            :key="index"
            class="bg-white rounded-2xl border border-slate-100 shadow-sm overflow-hidden"
          >
            <button
              @click="toggleItem(index)"
              class="w-full flex items-center justify-between p-5 text-left hover:bg-slate-50 transition-colors"
            >
              <span class="font-semibold text-slate-900 pr-4">{{ item.question }}</span>
              <div class="w-8 h-8 flex-shrink-0 rounded-full bg-secondary/10 flex items-center justify-center text-secondary transition-transform duration-300" :class="{ 'rotate-180': activeIndex === index }">
                <i class="fas fa-chevron-down text-sm"></i>
              </div>
            </button>
            
            <transition
              enter-active-class="transition-all duration-300 ease-out"
              enter-from-class="max-h-0 opacity-0"
              enter-to-class="max-h-96 opacity-100"
              leave-active-class="transition-all duration-200 ease-in"
              leave-from-class="max-h-96 opacity-100"
              leave-to-class="max-h-0 opacity-0"
            >
              <div v-if="activeIndex === index" class="overflow-hidden">
                <div class="px-5 pb-5 text-slate-600 leading-relaxed border-t border-slate-100 pt-4">
                  {{ item.answer }}
                </div>
              </div>
            </transition>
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
  badge: 'FAQ',
  title: 'Pertanyaan yang Sering Diajukan',
  subtitle: 'Temukan jawaban untuk pertanyaan umum tentang layanan kami.',
  contactTitle: 'Masih ada pertanyaan?',
  contactSubtitle: 'Tim kami siap membantu Anda 24/7',
  buttonText: 'Hubungi Kami',
  buttonLink: '/contact',
  items: [
    {
      question: 'Bagaimana cara mencari properti di platform ini?',
      answer: 'Anda dapat mencari properti dengan menggunakan filter lokasi, harga, tipe properti, dan spesifikasi lainnya di halaman listing. Atau hubungi tim kami untuk bantuan pencarian.',
    },
    {
      question: 'Apakah ada biaya untuk konsultasi?',
      answer: 'Konsultasi awal dengan tim kami sepenuhnya gratis. Kami akan membantu Anda memahami kebutuhan dan memberikan rekomendasi terbaik tanpa biaya.',
    },
    {
      question: 'Bagaimana proses pembelian properti?',
      answer: 'Proses pembelian meliputi: pemilihan properti, survei lokasi, negosiasi harga, pengecekan legalitas, pembayaran DP, proses KPR (jika ada), dan serah terima.',
    },
    {
      question: 'Apakah bisa mengajukan KPR melalui platform ini?',
      answer: 'Ya, kami bekerja sama dengan berbagai bank untuk membantu Anda mengajukan KPR dengan proses yang mudah dan suku bunga kompetitif.',
    },
    {
      question: 'Berapa lama proses jual beli properti?',
      answer: 'Waktu proses bervariasi tergantung kompleksitas transaksi, biasanya 30-90 hari untuk transaksi cash dan 60-120 hari untuk transaksi dengan KPR.',
    },
  ],
};

const sectionState = ref({ ...baseSection });
const activeIndex = ref(0);

const toggleItem = (index) => {
  activeIndex.value = activeIndex.value === index ? -1 : index;
};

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

  const titleObj = getItemByTag('faq_title9', source)[0] || {};
  const descriptObj = getItemByTag('faq_descript9', source)[0] || {};
  const contactObj = getItemByTag('faq_contact9', source)[0] || {};
  const buttonObj = getItemByTag('faq_button9', source)[0] || {};
  const itemArr = getItemByTag('faq_item9', source);

  sectionState.value = {
    badge: getField(titleObj, 'title', 'badge') || baseSection.badge,
    title: getField(titleObj, 'content', 'heading') || baseSection.title,
    subtitle: getField(descriptObj, 'title', 'content') || baseSection.subtitle,
    contactTitle: getField(contactObj, 'title', 'heading') || baseSection.contactTitle,
    contactSubtitle: getField(contactObj, 'content', 'subtitle') || baseSection.contactSubtitle,
    buttonText: getField(buttonObj, 'title', 'text') || baseSection.buttonText,
    buttonLink: getField(buttonObj, 'link', 'Link') || baseSection.buttonLink,
    items: itemArr.length > 0
      ? itemArr.map(item => ({
          question: item?.title || '',
          answer: item?.content || '',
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
