<template>
  <main class="pt-20 pb-16 bg-slate-50 min-h-screen">
    <!-- Hero Banner -->
    <div class="bg-gradient-to-r from-primary to-primary-800 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <h1 class="text-3xl sm:text-4xl font-bold text-white mb-4">Daftar Properti</h1>
        <p class="text-white/80 text-lg max-w-2xl">
          Temukan properti impian Anda dari berbagai pilihan terbaik yang kami tawarkan.
        </p>
        
        <!-- Breadcrumb -->
        <nav class="mt-6 flex items-center gap-2 text-white/60 text-sm">
          <router-link to="/" class="hover:text-white transition-colors">Beranda</router-link>
          <i class="fas fa-chevron-right text-xs"></i>
          <span class="text-white">Properti</span>
        </nav>
      </div>
    </div>
    
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
      <div class="grid lg:grid-cols-4 gap-8">
        <!-- Sidebar Filters -->
        <aside class="lg:col-span-1">
          <div class="bg-white rounded-2xl p-6 shadow-sm border border-slate-100 sticky top-24">
            <h3 class="font-bold text-lg text-slate-900 mb-6">Filter Properti</h3>
            
            <!-- Search -->
            <div class="mb-6">
              <label class="text-sm font-medium text-slate-700 mb-2 block">Cari</label>
              <div class="relative">
                <input
                  v-model="searchQuery"
                  type="text"
                  placeholder="Cari properti..."
                  class="input-field pl-10"
                />
                <i class="fas fa-search absolute left-3 top-1/2 -translate-y-1/2 text-slate-400"></i>
              </div>
            </div>
            
            <!-- Categories -->
            <div class="mb-6">
              <label class="text-sm font-medium text-slate-700 mb-3 block">Kategori</label>
              <div class="space-y-2">
                <button
                  v-for="cat in categories"
                  :key="cat.id"
                  @click="selectedCategory = cat.id"
                  class="w-full flex items-center justify-between px-4 py-2.5 rounded-lg text-left transition-all duration-200"
                  :class="[
                    selectedCategory === cat.id
                      ? 'bg-primary text-white'
                      : 'bg-slate-50 text-slate-700 hover:bg-slate-100'
                  ]"
                >
                  <span>{{ cat.name }}</span>
                  <span
                    class="text-xs px-2 py-0.5 rounded-full"
                    :class="selectedCategory === cat.id ? 'bg-white/20' : 'bg-slate-200'"
                  >
                    {{ cat.count || 0 }}
                  </span>
                </button>
              </div>
            </div>
            
            <!-- Price Range -->
            <div class="mb-6">
              <label class="text-sm font-medium text-slate-700 mb-3 block">Rentang Harga</label>
              <select v-model="priceRange" class="input-field">
                <option value="">Semua Harga</option>
                <option value="0-500">&lt; 500 Juta</option>
                <option value="500-1000">500 Jt - 1 M</option>
                <option value="1000-2000">1 M - 2 M</option>
                <option value="2000+">2 M ke atas</option>
              </select>
            </div>
            
            <!-- Reset Button -->
            <button
              @click="resetFilters"
              class="w-full py-2.5 rounded-lg border border-slate-300 text-slate-600 font-medium hover:bg-slate-50 transition-colors"
            >
              <i class="fas fa-redo mr-2"></i>
              Reset Filter
            </button>
          </div>
        </aside>
        
        <!-- Main Content -->
        <div class="lg:col-span-3">
          <!-- Results Info -->
          <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4 mb-6">
            <p class="text-slate-600">
              Menampilkan <span class="font-semibold text-slate-900">{{ filteredListings.length }}</span> properti
            </p>
            <div class="flex items-center gap-3">
              <select v-model="sortBy" class="input-field py-2 pr-10">
                <option value="newest">Terbaru</option>
                <option value="price-low">Harga Terendah</option>
                <option value="price-high">Harga Tertinggi</option>
              </select>
            </div>
          </div>
          
          <!-- Loading State -->
          <div v-if="isLoading" class="grid sm:grid-cols-2 gap-6">
            <div v-for="n in 6" :key="n" class="card animate-pulse">
              <div class="h-48 bg-slate-200"></div>
              <div class="p-5 space-y-3">
                <div class="h-5 bg-slate-200 rounded w-3/4"></div>
                <div class="h-4 bg-slate-200 rounded w-1/2"></div>
                <div class="h-8 bg-slate-200 rounded w-1/3"></div>
              </div>
            </div>
          </div>
          
          <!-- Listings Grid -->
          <div v-else class="grid sm:grid-cols-2 gap-6">
            <router-link
              v-for="listing in paginatedListings"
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
                <div class="absolute top-4 left-4">
                  <span class="px-3 py-1 bg-secondary text-white text-sm font-medium rounded-full">
                    {{ listing.listingType?.name || 'Properti' }}
                  </span>
                </div>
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
          <div v-if="!isLoading && filteredListings.length === 0" class="text-center py-16 bg-white rounded-2xl">
            <div class="w-20 h-20 mx-auto mb-4 rounded-full bg-slate-100 flex items-center justify-center">
              <i class="fas fa-search text-3xl text-slate-400"></i>
            </div>
            <h3 class="text-xl font-semibold text-slate-700">Tidak ada properti ditemukan</h3>
            <p class="text-slate-500 mt-2">Coba ubah filter pencarian Anda</p>
            <button @click="resetFilters" class="btn-primary mt-6">
              Reset Filter
            </button>
          </div>
          
          <!-- Pagination -->
          <div v-if="totalPages > 1" class="flex justify-center gap-2 mt-10">
            <button
              @click="currentPage--"
              :disabled="currentPage === 1"
              class="px-4 py-2 rounded-lg border border-slate-300 text-slate-600 hover:bg-slate-50 disabled:opacity-50 disabled:cursor-not-allowed"
            >
              <i class="fas fa-chevron-left"></i>
            </button>
            <button
              v-for="page in visiblePages"
              :key="page"
              @click="currentPage = page"
              class="w-10 h-10 rounded-lg font-medium transition-all"
              :class="[
                currentPage === page
                  ? 'bg-primary text-white'
                  : 'border border-slate-300 text-slate-600 hover:bg-slate-50'
              ]"
            >
              {{ page }}
            </button>
            <button
              @click="currentPage++"
              :disabled="currentPage === totalPages"
              class="px-4 py-2 rounded-lg border border-slate-300 text-slate-600 hover:bg-slate-50 disabled:opacity-50 disabled:cursor-not-allowed"
            >
              <i class="fas fa-chevron-right"></i>
            </button>
          </div>
        </div>
      </div>
    </div>
  </main>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue';
import axios from 'axios';
import API_ENDPOINTS from '@/config/api';

// Get config from window
const LISTING_TYPE = window.LISTING_TYPE || 1;
const LISTING_DISPLAY_IN = window.LISTING_DISPLAY_IN || 8;

const listings = ref([]);
const categories = ref([{ id: null, name: 'Semua', count: 0 }]);
const isLoading = ref(true);

// Filters
const searchQuery = ref('');
const selectedCategory = ref(null);
const priceRange = ref('');
const sortBy = ref('newest');
const currentPage = ref(1);
const perPage = 9;

// Reset filters
const resetFilters = () => {
  searchQuery.value = '';
  selectedCategory.value = null;
  priceRange.value = '';
  sortBy.value = 'newest';
  currentPage.value = 1;
};

// Filtered listings
const filteredListings = computed(() => {
  let result = [...listings.value];
  
  // Search filter
  if (searchQuery.value) {
    const query = searchQuery.value.toLowerCase();
    result = result.filter(listing =>
      listing.post?.title?.toLowerCase().includes(query) ||
      listing.kabupaten?.toLowerCase().includes(query) ||
      listing.kecamatan?.toLowerCase().includes(query)
    );
  }
  
  // Category filter
  if (selectedCategory.value) {
    result = result.filter(listing =>
      listing.post?.categories?.some(cat => cat.id === selectedCategory.value)
    );
  }
  
  // Price filter
  if (priceRange.value) {
    const [min, max] = priceRange.value.split('-').map(v => parseFloat(v) * 1000000);
    result = result.filter(listing => {
      const price = parseFloat(listing.price) || 0;
      if (max) {
        return price >= min && price <= max;
      }
      return price >= min;
    });
  }
  
  // Sort
  if (sortBy.value === 'price-low') {
    result.sort((a, b) => (parseFloat(a.price) || 0) - (parseFloat(b.price) || 0));
  } else if (sortBy.value === 'price-high') {
    result.sort((a, b) => (parseFloat(b.price) || 0) - (parseFloat(a.price) || 0));
  }
  
  return result;
});

// Pagination
const totalPages = computed(() => Math.ceil(filteredListings.value.length / perPage));

const paginatedListings = computed(() => {
  const start = (currentPage.value - 1) * perPage;
  return filteredListings.value.slice(start, start + perPage);
});

const visiblePages = computed(() => {
  const pages = [];
  const start = Math.max(1, currentPage.value - 2);
  const end = Math.min(totalPages.value, start + 4);
  for (let i = start; i <= end; i++) {
    pages.push(i);
  }
  return pages;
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

// Get spec value
const getSpecValue = (listing, tagName) => {
  const item = listing.values?.find(v => v.tag_name === tagName);
  return item?.value || '';
};

// Fetch data
const fetchListings = async () => {
  isLoading.value = true;
  try {
    const response = await axios.get(API_ENDPOINTS.listings, {
      params: { listing_type: LISTING_TYPE }
    });
    const data = response?.data?.data || response?.data || [];
    listings.value = data.filter(listing => listing.listing_type === LISTING_TYPE);
    
    // Extract categories
    const categoriesMap = {};
    listings.value.forEach(listing => {
      (listing.post?.categories || []).forEach(cat => {
        if (cat.display_in === LISTING_DISPLAY_IN) {
          if (!categoriesMap[cat.id]) {
            categoriesMap[cat.id] = { id: cat.id, name: cat.name, slug: cat.slug, count: 0 };
          }
          categoriesMap[cat.id].count++;
        }
      });
    });
    
    categories.value = [
      { id: null, name: 'Semua', count: listings.value.length },
      ...Object.values(categoriesMap)
    ];
  } catch (error) {
    console.warn('Failed to fetch listings', error);
  } finally {
    isLoading.value = false;
  }
};

onMounted(() => {
  fetchListings();
});
</script>
