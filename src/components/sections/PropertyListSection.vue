<template>
  <section class="bg-white py-20 lg:py-24">
    <div class="section-container">
      <!-- Header -->
      <div class="text-center max-w-3xl mx-auto mb-12">
        <div class="section-badge mb-4">
          <i class="fas fa-building"></i>
          {{ sectionState.badge }}
        </div>
        <h2 class="section-title mb-4">{{ sectionState.title }}</h2>
        <p class="section-subtitle mx-auto">{{ sectionState.subtitle }}</p>
      </div>
      
      <!-- Category Filter -->
      <div class="flex flex-wrap justify-center gap-3 mb-10">
        <button
          v-for="cat in categories"
          :key="cat.id"
          @click="selectedCategory = cat.id"
          class="px-5 py-2.5 rounded-full font-medium transition-all duration-200"
          :class="[
            selectedCategory === cat.id
              ? 'bg-primary text-white shadow-lg shadow-primary/25'
              : 'bg-slate-100 text-slate-600 hover:bg-slate-200'
          ]"
        >
          {{ cat.name }}
        </button>
      </div>
      
      <!-- Loading State -->
      <div v-if="isLoading" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
        <div v-for="n in 6" :key="n" class="card animate-pulse">
          <div class="h-48 bg-slate-200"></div>
          <div class="p-5 space-y-3">
            <div class="h-4 bg-slate-200 rounded w-3/4"></div>
            <div class="h-3 bg-slate-200 rounded w-1/2"></div>
            <div class="h-8 bg-slate-200 rounded w-1/3"></div>
          </div>
        </div>
      </div>
      
      <!-- Listings Grid -->
      <div v-else class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
        <router-link
          v-for="listing in filteredListings"
          :key="listing.post_id"
          :to="`/listing/${listing.post_id}`"
          class="card group"
        >
          <!-- Image -->
          <div class="relative overflow-hidden">
            <img
              :src="listing.post?.thumbnail_url || 'https://images.unsplash.com/photo-1564013799919-ab600027ffc6?w=600&q=80'"
              :alt="listing.post?.title"
              class="card-image group-hover:scale-110 transition-transform duration-500"
            />
            <!-- Badge -->
            <div class="absolute top-4 left-4">
              <span class="px-3 py-1 bg-secondary text-white text-sm font-medium rounded-full">
                {{ listing.listingType?.name || 'Properti' }}
              </span>
            </div>
            <!-- Price Badge -->
            <div class="absolute bottom-4 right-4">
              <span class="px-4 py-2 bg-white/95 backdrop-blur text-primary font-bold rounded-lg shadow-lg">
                {{ formatPrice(listing.price) }}
              </span>
            </div>
          </div>
          
          <!-- Content -->
          <div class="card-body">
            <h3 class="font-bold text-lg text-slate-900 group-hover:text-primary transition-colors line-clamp-2">
              {{ listing.post?.title }}
            </h3>
            <p class="text-slate-500 text-sm mt-2 flex items-center gap-1">
              <i class="fas fa-map-marker-alt text-secondary"></i>
              {{ listing.kecamatan }}, {{ listing.kabupaten }}
            </p>
            
            <!-- Specs -->
            <div class="flex items-center gap-4 mt-4 pt-4 border-t border-slate-100 text-slate-600 text-sm">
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
      <div v-if="!isLoading && filteredListings.length === 0" class="text-center py-12">
        <div class="w-20 h-20 mx-auto mb-4 rounded-full bg-slate-100 flex items-center justify-center">
          <i class="fas fa-home text-3xl text-slate-400"></i>
        </div>
        <h3 class="text-xl font-semibold text-slate-700">Belum ada properti</h3>
        <p class="text-slate-500 mt-2">Properti akan segera tersedia</p>
      </div>
      
      <!-- View All Button -->
      <div class="text-center mt-12">
        <router-link :to="sectionState.buttonLink" class="btn-outline">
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
const LISTING_DISPLAY_IN = window.LISTING_DISPLAY_IN || 8;

/* global defineProps */
const props = defineProps({
  pageData: {
    type: Object,
    default: () => ({}),
  },
});

// Base/default values
const baseSection = {
  badge: 'Daftar Properti',
  title: 'Temukan Properti Pilihan Anda',
  subtitle: 'Jelajahi berbagai pilihan properti terbaik yang kami tawarkan untuk kebutuhan Anda.',
  buttonText: 'Lihat Semua Properti',
  buttonLink: '/listing',
};

const sectionState = ref({ ...baseSection });
const listings = ref([]);
const categories = ref([{ id: null, name: 'Semua' }]);
const selectedCategory = ref(null);
const isLoading = ref(true);

// Filtered listings
const filteredListings = computed(() => {
  let result = listings.value;
  
  if (selectedCategory.value) {
    result = result.filter(listing => 
      listing.post?.categories?.some(cat => cat.id === selectedCategory.value)
    );
  }
  
  return result.slice(0, 6);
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

// Fetch listings
const fetchListings = async () => {
  isLoading.value = true;
  try {
    const response = await axios.get(API_ENDPOINTS.listings, {
      params: { listing_type: LISTING_TYPE }
    });
    const data = response?.data?.data || response?.data || [];
    listings.value = data.filter(listing => listing.listing_type === LISTING_TYPE);
    
    // Extract unique categories from listings
    const categoriesMap = {};
    listings.value.forEach(listing => {
      (listing.post?.categories || []).forEach(cat => {
        if (cat.display_in === LISTING_DISPLAY_IN) {
          categoriesMap[cat.id] = {
            id: cat.id,
            name: cat.name,
            slug: cat.slug
          };
        }
      });
    });
    
    categories.value = [
      { id: null, name: 'Semua' },
      ...Object.values(categoriesMap)
    ];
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

  const badgeObj = getItemByTag('propertyList_badge9', source)[0] || {};
  const mainObj = getItemByTag('propertyList_main9', source)[0] || {};
  const buttonObj = getItemByTag('propertyList_button9', source)[0] || {};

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
