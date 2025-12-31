<template>
  <section class="bg-gradient-to-br from-slate-900 via-slate-800 to-primary-900 py-20 lg:py-24">
    <div class="section-container">
      <!-- Header -->
      <div class="text-center max-w-3xl mx-auto mb-12">
        <div class="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-secondary/20 border border-secondary/30 text-secondary mb-4">
          <i class="fas fa-star"></i>
          <span class="text-sm font-medium">{{ sectionState.badge }}</span>
        </div>
        <h2 class="text-3xl sm:text-4xl lg:text-5xl font-bold text-white mb-4">{{ sectionState.title }}</h2>
        <p class="text-lg text-slate-300">{{ sectionState.subtitle }}</p>
      </div>
      
      <!-- Loading State -->
      <div v-if="isLoading" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
        <div v-for="n in 3" :key="n" class="bg-white/5 rounded-2xl animate-pulse">
          <div class="h-56 bg-white/10 rounded-t-2xl"></div>
          <div class="p-6 space-y-3">
            <div class="h-5 bg-white/10 rounded w-3/4"></div>
            <div class="h-4 bg-white/10 rounded w-1/2"></div>
            <div class="h-10 bg-white/10 rounded w-1/3"></div>
          </div>
        </div>
      </div>
      
      <!-- Featured Listings -->
      <div v-else class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
        <router-link
          v-for="listing in featuredListings"
          :key="listing.post_id"
          :to="`/listing/${listing.post_id}`"
          class="group bg-white/5 backdrop-blur-lg rounded-2xl border border-white/10 overflow-hidden hover:bg-white/10 transition-all duration-300 hover:-translate-y-2"
        >
          <!-- Image -->
          <div class="relative overflow-hidden">
            <img
              :src="listing.post?.thumbnail_url || 'https://images.unsplash.com/photo-1600585154340-be6161a56a0c?w=600&q=80'"
              :alt="listing.post?.title"
              class="w-full h-56 object-cover group-hover:scale-110 transition-transform duration-500"
            />
            <!-- Featured Badge -->
            <div class="absolute top-4 left-4">
              <span class="px-3 py-1 bg-gradient-to-r from-amber-500 to-orange-500 text-white text-sm font-semibold rounded-full flex items-center gap-1">
                <i class="fas fa-crown text-xs"></i>
                Rekomendasi
              </span>
            </div>
            <!-- Price -->
            <div class="absolute bottom-0 left-0 right-0 p-4 bg-gradient-to-t from-black/80 to-transparent">
              <div class="text-white font-bold text-xl">{{ formatPrice(listing.price) }}</div>
            </div>
          </div>
          
          <!-- Content -->
          <div class="p-6">
            <h3 class="font-bold text-lg text-white group-hover:text-secondary transition-colors line-clamp-2">
              {{ listing.post?.title }}
            </h3>
            <p class="text-slate-400 text-sm mt-2 flex items-center gap-1">
              <i class="fas fa-map-marker-alt text-secondary"></i>
              {{ listing.kecamatan }}, {{ listing.kabupaten }}
            </p>
            
            <!-- Specs -->
            <div class="flex items-center gap-4 mt-4 pt-4 border-t border-white/10 text-slate-400 text-sm">
              <span class="flex items-center gap-1">
                <i class="fas fa-bed text-secondary"></i>
                {{ getSpecValue(listing, 'bedroom') || '3' }} KT
              </span>
              <span class="flex items-center gap-1">
                <i class="fas fa-bath text-secondary"></i>
                {{ getSpecValue(listing, 'bathroom') || '2' }} KM
              </span>
              <span class="flex items-center gap-1">
                <i class="fas fa-expand text-secondary"></i>
                {{ getSpecValue(listing, 'luas_bangunan') || '120' }} m²
              </span>
            </div>
          </div>
        </router-link>
      </div>
      
      <!-- Empty State -->
      <div v-if="!isLoading && featuredListings.length === 0" class="text-center py-12">
        <div class="w-20 h-20 mx-auto mb-4 rounded-full bg-white/10 flex items-center justify-center">
          <i class="fas fa-crown text-3xl text-secondary"></i>
        </div>
        <h3 class="text-xl font-semibold text-white">Belum ada properti rekomendasi</h3>
        <p class="text-slate-400 mt-2">Properti rekomendasi akan segera tersedia</p>
      </div>
      
      <!-- View All Button -->
      <div class="text-center mt-12">
        <router-link :to="sectionState.buttonLink" class="inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-secondary text-white font-semibold hover:bg-secondary-500 transition-all duration-200 shadow-lg shadow-secondary/25">
          {{ sectionState.buttonText }}
          <i class="fas fa-arrow-right"></i>
        </router-link>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, computed, watch, onMounted } from 'vue';
import axios from 'axios';
import API_ENDPOINTS from '@/config/api';

// Storage key untuk cache
const HOME_PAGE = 'Home';
const HOME_STORAGE_KEY = `customPageData:${HOME_PAGE}`;

// Get config from window
const LISTING_TYPE = window.LISTING_TYPE || 1;

/* global defineProps */
const props = defineProps({
  pageData: {
    type: Object,
    default: () => ({}),
  },
});

// Base/default values
const baseSection = {
  badge: 'Rekomendasi',
  title: 'Properti Pilihan Kami',
  subtitle: 'Properti terbaik yang kami rekomendasikan khusus untuk Anda.',
  buttonText: 'Lihat Semua',
  buttonLink: '/listing',
};

const sectionState = ref({ ...baseSection });
const listings = ref([]);
const isLoading = ref(true);

// Featured listings (first 3)
const featuredListings = computed(() => {
  return listings.value.slice(0, 3);
});

// Format price
const formatPrice = (price) => {
  if (!price) return 'Hubungi Kami';
  const num = parseFloat(price);
  if (isNaN(num)) return price;
  if (num >= 1000000000) {
    return `Rp ${(num / 1000000000).toFixed(1)} M`;
  }
  if (num >= 1000000) {
    return `Rp ${(num / 1000000).toFixed(0)} Jt`;
  }
  return `Rp ${num.toLocaleString('id-ID')}`;
};

// Get spec value from listing values
const getSpecValue = (listing, tagName) => {
  const item = listing.values?.find(v => v.tag_name === tagName);
  return item?.value || '';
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

// Fetch listings
const fetchListings = async () => {
  isLoading.value = true;
  try {
    const response = await axios.get(API_ENDPOINTS.listings, {
      params: { listing_type: LISTING_TYPE }
    });
    const data = response?.data?.data || response?.data || [];
    listings.value = data.filter(listing => listing.listing_type === LISTING_TYPE);
  } catch (error) {
    console.warn('Failed to fetch listings', error);
  } finally {
    isLoading.value = false;
  }
};

// Apply CMS content
const applyContentFromProps = () => {
  const cached = getCachedHomeData();
  const source =
    (props.pageData && Object.keys(props.pageData || {}).length && props.pageData) ||
    cached ||
    {};

  const getField = (obj, key1, key2) => (obj ? obj[key1] || obj[key2] || '' : '');

  const badgeObj = getItemByTag('recommend_badge9', source)[0] || {};
  const mainObj = getItemByTag('recommend_main9', source)[0] || {};
  const buttonObj = getItemByTag('recommend_button9', source)[0] || {};

  sectionState.value = {
    badge: getField(badgeObj, 'title', 'content') || baseSection.badge,
    title: getField(mainObj, 'title', 'heading') || baseSection.title,
    subtitle: getField(mainObj, 'content', 'subtitle') || baseSection.subtitle,
    buttonText: getField(buttonObj, 'title', 'text') || baseSection.buttonText,
    buttonLink: getField(buttonObj, 'link', 'Link') || baseSection.buttonLink,
  };
};

watch(
  () => props.pageData,
  () => applyContentFromProps(),
  { deep: true, immediate: true }
);

onMounted(() => {
  applyContentFromProps();
  fetchListings();
});
</script>
