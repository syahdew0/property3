<template>
  <section class="relative bg-gradient-to-br from-primary via-primary-700 to-primary-900 py-20 lg:py-24 overflow-hidden">
    <!-- Background Pattern -->
    <div class="absolute inset-0 opacity-10">
      <div class="absolute inset-0" style="background-image: url('data:image/svg+xml,%3Csvg width=\'60\' height=\'60\' viewBox=\'0 0 60 60\' xmlns=\'http://www.w3.org/2000/svg\'%3E%3Cg fill=\'none\' fill-rule=\'evenodd\'%3E%3Cg fill=\'%23ffffff\' fill-opacity=\'0.4\'%3E%3Cpath d=\'M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z\'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E');"></div>
    </div>
    
    <div class="relative section-container">
      <div class="grid lg:grid-cols-2 gap-12 lg:gap-16 items-center">
        <!-- Left Column - Content -->
        <div class="text-white space-y-6">
          <div class="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-white/10 border border-white/20">
            <i class="fas fa-headset"></i>
            <span class="text-sm font-medium">{{ sectionState.badge }}</span>
          </div>
          
          <h2 class="text-3xl sm:text-4xl lg:text-5xl font-bold leading-tight">
            {{ sectionState.title }}
          </h2>
          
          <p class="text-lg text-white/80 max-w-lg leading-relaxed">
            {{ sectionState.subtitle }}
          </p>
          
          <!-- Contact Info -->
          <div class="space-y-4 pt-4">
            <a
              v-for="(info, index) in sectionState.contactInfo"
              :key="index"
              :href="info.link"
              class="flex items-center gap-4 p-4 rounded-xl bg-white/10 hover:bg-white/20 transition-colors group"
            >
              <div class="w-12 h-12 rounded-xl bg-secondary flex items-center justify-center text-white shadow-lg shadow-secondary/25 group-hover:scale-110 transition-transform">
                <i :class="[info.icon || 'fas fa-phone', 'text-lg']"></i>
              </div>
              <div>
                <p class="text-white/60 text-sm">{{ info.label }}</p>
                <p class="text-white font-semibold">{{ info.title }}</p>
              </div>
            </a>
          </div>
        </div>
        
        <!-- Right Column - Form or Options -->
        <div class="bg-white rounded-3xl p-6 lg:p-8 shadow-2xl">
          <h3 class="text-xl font-bold text-slate-900 mb-2">Tertarik dengan Properti?</h3>
          <p class="text-slate-600 mb-6">Pilih jenis properti yang Anda cari, tim kami akan menghubungi Anda.</p>
          
          <!-- Property Options -->
          <div class="grid grid-cols-2 gap-3 mb-6">
            <button
              v-for="(option, index) in sectionState.propertyOptions"
              :key="index"
              @click="selectedOption = option"
              class="p-4 rounded-xl border-2 text-center font-medium transition-all duration-200"
              :class="[
                selectedOption === option
                  ? 'border-secondary bg-secondary/10 text-secondary'
                  : 'border-slate-200 text-slate-600 hover:border-secondary/50'
              ]"
            >
              {{ option }}
            </button>
          </div>
          
          <!-- Contact Form -->
          <form @submit.prevent="handleSubmit" class="space-y-4">
            <input
              v-model="form.name"
              type="text"
              placeholder="Nama Lengkap"
              class="input-field"
              required
            />
            <input
              v-model="form.phone"
              type="tel"
              placeholder="Nomor WhatsApp"
              class="input-field"
              required
            />
            <textarea
              v-model="form.message"
              placeholder="Pesan Anda (opsional)"
              class="input-field resize-none"
              rows="3"
            ></textarea>
            
            <button type="submit" class="btn-primary w-full justify-center">
              <i class="fas fa-paper-plane"></i>
              Kirim Pesan
            </button>
          </form>
          
          <p class="text-slate-500 text-sm text-center mt-4">
            Dengan mengirim, Anda menyetujui kebijakan privasi kami.
          </p>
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
  badge: 'Hubungi Kami',
  title: 'Siap Membantu Anda Menemukan Properti Impian',
  subtitle: 'Tim profesional kami siap memberikan konsultasi dan bantuan terbaik untuk kebutuhan properti Anda.',
  contactInfo: [
    { icon: 'fas fa-phone-alt', label: 'Telepon', title: '+62 812 3456 7890', link: 'tel:+6281234567890' },
    { icon: 'fab fa-whatsapp', label: 'WhatsApp', title: '+62 812 3456 7890', link: 'https://wa.me/6281234567890' },
    { icon: 'fas fa-envelope', label: 'Email', title: 'info@property.com', link: 'mailto:info@property.com' },
  ],
  propertyOptions: ['Rumah', 'Apartemen', 'Tanah', 'Ruko'],
};

const sectionState = ref({ ...baseSection });
const selectedOption = ref('Rumah');
const form = ref({
  name: '',
  phone: '',
  message: '',
});

const handleSubmit = () => {
  const message = `Halo, saya ${form.value.name}. Saya tertarik dengan properti ${selectedOption.value}. ${form.value.message}`;
  const waLink = `https://wa.me/6281234567890?text=${encodeURIComponent(message)}`;
  window.open(waLink, '_blank');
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

  const badgeObj = getItemByTag('contact_home_badge9', source)[0] || {};
  const mainObj = getItemByTag('contact_home_main9', source)[0] || {};
  const infoArr = getItemByTag('contact_home_info9', source);
  const optionArr = getItemByTag('contact_home_optionProperty9', source);

  sectionState.value = {
    badge: getField(badgeObj, 'title', 'content') || baseSection.badge,
    title: getField(mainObj, 'title', 'heading') || baseSection.title,
    subtitle: getField(mainObj, 'content', 'subtitle') || baseSection.subtitle,
    contactInfo: infoArr.length > 0
      ? infoArr.map(item => ({
          icon: item?.icon || 'fas fa-phone',
          label: item?.label || '',
          title: item?.title || '',
          link: item?.link || item?.Link || '#',
        }))
      : baseSection.contactInfo,
    propertyOptions: optionArr.length > 0
      ? optionArr.map(item => item?.title || '')
      : baseSection.propertyOptions,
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
