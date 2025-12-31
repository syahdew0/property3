<template>
  <main class="pt-20 pb-16 bg-slate-50 min-h-screen">
    <!-- Loading State -->
    <div v-if="isLoading" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
      <div class="animate-pulse space-y-8">
        <div class="h-96 bg-slate-200 rounded-2xl"></div>
        <div class="grid lg:grid-cols-3 gap-8">
          <div class="lg:col-span-2 space-y-4">
            <div class="h-8 bg-slate-200 rounded w-2/3"></div>
            <div class="h-4 bg-slate-200 rounded w-1/2"></div>
            <div class="h-32 bg-slate-200 rounded"></div>
          </div>
          <div class="h-64 bg-slate-200 rounded-2xl"></div>
        </div>
      </div>
    </div>
    
    <template v-else-if="listing">
      <!-- Image Gallery -->
      <div class="bg-slate-900">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
          <div class="relative rounded-2xl overflow-hidden">
            <img
              :src="mainImage"
              :alt="listing.post?.title"
              class="w-full h-[400px] lg:h-[500px] object-cover"
            />
            <!-- Overlay -->
            <div class="absolute inset-0 bg-gradient-to-t from-black/60 via-transparent to-transparent"></div>
            
            <!-- Back Button -->
            <router-link
              to="/listing"
              class="absolute top-6 left-6 inline-flex items-center gap-2 px-4 py-2 rounded-lg bg-white/10 backdrop-blur text-white hover:bg-white/20 transition-colors"
            >
              <i class="fas fa-arrow-left"></i>
              Kembali
            </router-link>
            
            <!-- Image Counter -->
            <div class="absolute bottom-6 right-6 px-4 py-2 rounded-lg bg-white/10 backdrop-blur text-white">
              <i class="fas fa-images mr-2"></i>
              {{ images.length }} Foto
            </div>
          </div>
          
          <!-- Thumbnails -->
          <div v-if="images.length > 1" class="flex gap-3 mt-4 overflow-x-auto pb-2">
            <button
              v-for="(img, idx) in images"
              :key="idx"
              @click="mainImage = img"
              class="flex-shrink-0 w-24 h-20 rounded-lg overflow-hidden border-2 transition-all"
              :class="mainImage === img ? 'border-secondary' : 'border-transparent opacity-70 hover:opacity-100'"
            >
              <img :src="img" class="w-full h-full object-cover" />
            </button>
          </div>
        </div>
      </div>
      
      <!-- Content -->
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
        <div class="grid lg:grid-cols-3 gap-8">
          <!-- Main Content -->
          <div class="lg:col-span-2 space-y-8">
            <!-- Title & Location -->
            <div>
              <div class="flex flex-wrap gap-2 mb-4">
                <span class="px-3 py-1 bg-secondary text-white text-sm font-medium rounded-full">
                  {{ listing.listingType?.name || 'Properti' }}
                </span>
                <span
                  v-for="cat in listing.post?.categories"
                  :key="cat.id"
                  class="px-3 py-1 bg-slate-100 text-slate-600 text-sm font-medium rounded-full"
                >
                  {{ cat.name }}
                </span>
              </div>
              
              <h1 class="text-2xl sm:text-3xl lg:text-4xl font-bold text-slate-900 mb-4">
                {{ listing.post?.title }}
              </h1>
              
              <p class="flex items-center gap-2 text-slate-600 text-lg">
                <i class="fas fa-map-marker-alt text-secondary"></i>
                {{ listing.kecamatan }}, {{ listing.kabupaten }}, {{ listing.provinsi }}
              </p>
            </div>
            
            <!-- Price -->
            <div class="bg-gradient-to-r from-primary to-primary-700 rounded-2xl p-6 text-white">
              <p class="text-white/80 mb-1">Harga</p>
              <p class="text-3xl sm:text-4xl font-bold">{{ formatPrice(listing.price) }}</p>
            </div>
            
            <!-- Specifications -->
            <div class="bg-white rounded-2xl p-6 shadow-sm border border-slate-100">
              <h2 class="text-xl font-bold text-slate-900 mb-6">Spesifikasi</h2>
              <div class="grid grid-cols-2 sm:grid-cols-4 gap-6">
                <div class="text-center p-4 bg-slate-50 rounded-xl">
                  <i class="fas fa-bed text-2xl text-secondary mb-2"></i>
                  <p class="text-2xl font-bold text-slate-900">{{ getSpecValue('bedroom') || '-' }}</p>
                  <p class="text-slate-600 text-sm">Kamar Tidur</p>
                </div>
                <div class="text-center p-4 bg-slate-50 rounded-xl">
                  <i class="fas fa-bath text-2xl text-secondary mb-2"></i>
                  <p class="text-2xl font-bold text-slate-900">{{ getSpecValue('bathroom') || '-' }}</p>
                  <p class="text-slate-600 text-sm">Kamar Mandi</p>
                </div>
                <div class="text-center p-4 bg-slate-50 rounded-xl">
                  <i class="fas fa-expand text-2xl text-secondary mb-2"></i>
                  <p class="text-2xl font-bold text-slate-900">{{ getSpecValue('luas_bangunan') || '-' }}</p>
                  <p class="text-slate-600 text-sm">Luas Bangunan (m²)</p>
                </div>
                <div class="text-center p-4 bg-slate-50 rounded-xl">
                  <i class="fas fa-ruler-combined text-2xl text-secondary mb-2"></i>
                  <p class="text-2xl font-bold text-slate-900">{{ getSpecValue('luas_tanah') || '-' }}</p>
                  <p class="text-slate-600 text-sm">Luas Tanah (m²)</p>
                </div>
              </div>
            </div>
            
            <!-- Description -->
            <div class="bg-white rounded-2xl p-6 shadow-sm border border-slate-100">
              <h2 class="text-xl font-bold text-slate-900 mb-4">Deskripsi</h2>
              <div class="prose prose-slate max-w-none" v-html="listing.post?.content || listing.post?.excerpt || 'Tidak ada deskripsi'"></div>
            </div>
            
            <!-- Additional Info -->
            <div v-if="listing.values?.length" class="bg-white rounded-2xl p-6 shadow-sm border border-slate-100">
              <h2 class="text-xl font-bold text-slate-900 mb-4">Informasi Tambahan</h2>
              <div class="grid sm:grid-cols-2 gap-4">
                <div
                  v-for="item in listing.values"
                  :key="item.tag_name"
                  class="flex justify-between py-3 border-b border-slate-100 last:border-0"
                >
                  <span class="text-slate-600">{{ formatTagName(item.tag_name) }}</span>
                  <span class="font-semibold text-slate-900">{{ item.value || '-' }}</span>
                </div>
              </div>
            </div>
          </div>
          
          <!-- Sidebar -->
          <div class="lg:col-span-1">
            <div class="bg-white rounded-2xl p-6 shadow-sm border border-slate-100 sticky top-24">
              <h3 class="text-xl font-bold text-slate-900 mb-6">Hubungi Kami</h3>
              
              <form @submit.prevent="handleContact" class="space-y-4">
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
                  placeholder="Pesan Anda"
                  class="input-field resize-none"
                  rows="4"
                ></textarea>
                
                <button type="submit" class="btn-primary w-full justify-center">
                  <i class="fab fa-whatsapp text-lg"></i>
                  Hubungi via WhatsApp
                </button>
              </form>
              
              <div class="mt-6 pt-6 border-t border-slate-100 space-y-3">
                <a href="tel:+6281234567890" class="flex items-center gap-3 text-slate-600 hover:text-primary transition-colors">
                  <i class="fas fa-phone-alt text-secondary"></i>
                  +62 812 3456 7890
                </a>
                <a href="mailto:info@property.com" class="flex items-center gap-3 text-slate-600 hover:text-primary transition-colors">
                  <i class="fas fa-envelope text-secondary"></i>
                  info@property.com
                </a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </template>
    
    <!-- Not Found -->
    <div v-else class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-24 text-center">
      <div class="w-24 h-24 mx-auto mb-6 rounded-full bg-slate-100 flex items-center justify-center">
        <i class="fas fa-home text-4xl text-slate-400"></i>
      </div>
      <h1 class="text-2xl font-bold text-slate-900 mb-4">Properti Tidak Ditemukan</h1>
      <p class="text-slate-600 mb-8">Properti yang Anda cari tidak ditemukan atau sudah tidak tersedia.</p>
      <router-link to="/listing" class="btn-primary">
        <i class="fas fa-arrow-left"></i>
        Kembali ke Daftar
      </router-link>
    </div>
  </main>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue';
import { useRoute } from 'vue-router';
import axios from 'axios';
import API_ENDPOINTS from '@/config/api';

const route = useRoute();

const listing = ref(null);
const isLoading = ref(true);
const mainImage = ref('');

const form = ref({
  name: '',
  phone: '',
  message: '',
});

// Computed images
const images = computed(() => {
  const imgs = [];
  if (listing.value?.post?.thumbnail_url) {
    imgs.push(listing.value.post.thumbnail_url);
  }
  // Add more images if available in gallery
  if (listing.value?.post?.gallery) {
    imgs.push(...listing.value.post.gallery);
  }
  return imgs.length ? imgs : ['https://images.unsplash.com/photo-1564013799919-ab600027ffc6?w=800&q=80'];
});

// Format price
const formatPrice = (price) => {
  if (!price) return 'Hubungi Kami';
  const num = parseFloat(price);
  if (isNaN(num)) return price;
  if (num >= 1000000000) {
    return `Rp ${(num / 1000000000).toFixed(1)} Miliar`;
  }
  if (num >= 1000000) {
    return `Rp ${(num / 1000000).toFixed(0)} Juta`;
  }
  return `Rp ${num.toLocaleString('id-ID')}`;
};

// Get spec value
const getSpecValue = (tagName) => {
  const item = listing.value?.values?.find(v => v.tag_name === tagName);
  return item?.value || '';
};

// Format tag name
const formatTagName = (tagName) => {
  return tagName
    .replace(/_/g, ' ')
    .replace(/\b\w/g, l => l.toUpperCase());
};

// Handle contact form
const handleContact = () => {
  const message = `Halo, saya ${form.value.name}. Saya tertarik dengan properti "${listing.value?.post?.title}". ${form.value.message}`;
  const waLink = `https://wa.me/6281234567890?text=${encodeURIComponent(message)}`;
  window.open(waLink, '_blank');
};

// Fetch listing detail
const fetchListing = async () => {
  isLoading.value = true;
  try {
    const id = route.params.id;
    const response = await axios.get(API_ENDPOINTS.listingDetail(id));
    listing.value = response?.data?.data || response?.data || null;
    
    if (listing.value?.post?.thumbnail_url) {
      mainImage.value = listing.value.post.thumbnail_url;
    } else {
      mainImage.value = images.value[0];
    }
    
    // Pre-fill message
    form.value.message = `Saya tertarik dengan properti "${listing.value?.post?.title}". Mohon informasi lebih lanjut.`;
  } catch (error) {
    console.error('Failed to fetch listing', error);
    listing.value = null;
  } finally {
    isLoading.value = false;
  }
};

onMounted(() => {
  fetchListing();
});
</script>
