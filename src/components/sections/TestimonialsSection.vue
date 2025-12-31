<template>
  <section class="bg-white py-20 lg:py-24">
    <div class="section-container">
      <!-- Header -->
      <div class="text-center max-w-3xl mx-auto mb-12">
        <div class="section-badge mb-4">
          <i class="fas fa-quote-left"></i>
          {{ sectionState.badge }}
        </div>
        <h2 class="section-title mb-4">{{ sectionState.title }}</h2>
        <p class="section-subtitle mx-auto">{{ sectionState.subtitle }}</p>
      </div>
      
      <!-- Loading State -->
      <div v-if="isLoading" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6 lg:gap-8">
        <div v-for="n in 3" :key="n" class="bg-slate-50 rounded-2xl p-6 lg:p-8 animate-pulse">
          <div class="flex gap-1 mb-4 pt-4">
            <div v-for="s in 5" :key="s" class="w-4 h-4 bg-slate-200 rounded"></div>
          </div>
          <div class="space-y-2 mb-6">
            <div class="h-4 bg-slate-200 rounded w-full"></div>
            <div class="h-4 bg-slate-200 rounded w-5/6"></div>
            <div class="h-4 bg-slate-200 rounded w-4/6"></div>
          </div>
          <div class="flex items-center gap-4 pt-4 border-t border-slate-200">
            <div class="w-12 h-12 bg-slate-200 rounded-full"></div>
            <div class="space-y-2">
              <div class="h-4 bg-slate-200 rounded w-24"></div>
              <div class="h-3 bg-slate-200 rounded w-16"></div>
            </div>
          </div>
        </div>
      </div>
      
      <!-- Testimonials Grid -->
      <div v-else class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6 lg:gap-8">
        <div
          v-for="(testimonial, index) in testimonials"
          :key="testimonial.id || index"
          class="bg-slate-50 rounded-2xl p-6 lg:p-8 relative"
        >
          <!-- Quote Icon -->
          <div class="absolute -top-4 left-6 w-10 h-10 rounded-full bg-secondary flex items-center justify-center shadow-lg shadow-secondary/25">
            <i class="fas fa-quote-left text-white text-sm"></i>
          </div>
          
          <!-- Rating -->
          <div class="flex gap-1 mb-4 pt-4">
            <i
              v-for="star in 5"
              :key="star"
              class="fas fa-star text-amber-400"
            ></i>
          </div>
          
          <!-- Content -->
          <div class="text-slate-600 leading-relaxed mb-6" v-html="formatContent(testimonial.content)"></div>
          
          <!-- Author -->
          <div class="flex items-center gap-4 pt-4 border-t border-slate-200">
            <img
              :src="testimonial.avatar || 'https://ui-avatars.com/api/?name=' + encodeURIComponent(testimonial.name) + '&background=random'"
              :alt="testimonial.name"
              class="w-12 h-12 rounded-full object-cover"
            />
            <div>
              <h4 class="font-bold text-slate-900">{{ testimonial.name }}</h4>
              <p class="text-slate-500 text-sm">{{ testimonial.role }}</p>
            </div>
          </div>
        </div>
      </div>
      
      <!-- Empty State -->
      <div v-if="!isLoading && testimonials.length === 0" class="text-center py-12">
        <div class="w-20 h-20 mx-auto mb-4 rounded-full bg-slate-100 flex items-center justify-center">
          <i class="fas fa-comments text-3xl text-slate-400"></i>
        </div>
        <h3 class="text-xl font-semibold text-slate-700">Belum ada testimoni</h3>
        <p class="text-slate-500 mt-2">Testimoni akan segera tersedia</p>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, watch, onMounted } from 'vue';
import axios from 'axios';
import API_ENDPOINTS from '@/config/api';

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
  badge: 'Testimoni',
  title: 'Apa Kata Mereka?',
  subtitle: 'Kepuasan klien adalah prioritas utama kami. Berikut pengalaman mereka bersama kami.',
};

const sectionState = ref({ ...baseSection });
const testimonials = ref([]);
const isLoading = ref(true);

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
  const badgeObj = getItemByTag('testimoni_badge9', source)[0] || {};
  const titleObj = getItemByTag('testimoni_title9', source)[0] || {};

  sectionState.value = {
    badge: getField(badgeObj, 'title', 'content') || baseSection.badge,
    title: getField(titleObj, 'title', 'heading') || baseSection.title,
    subtitle: getField(titleObj, 'content', 'subtitle') || baseSection.subtitle,
  };
};

// Watch for pageData changes
watch(
  () => props.pageData,
  () => applyContentFromProps(),
  { deep: true, immediate: true }
);

// Strip HTML tags for plain text display
const stripHtml = (html) => {
  if (!html) return '';
  const doc = new DOMParser().parseFromString(html, 'text/html');
  return doc.body.textContent || '';
};

// Format content - add quotes
const formatContent = (content) => {
  const text = stripHtml(content);
  return `"${text}"`;
};

// Fetch testimonials from API
const fetchTestimonials = async () => {
  isLoading.value = true;
  try {
    const response = await axios.get(API_ENDPOINTS.testimonials);
    
    const data = response?.data?.data || response?.data || [];
    
    // Map API response to testimonial format
    testimonials.value = (Array.isArray(data) ? data : []).map(item => ({
      id: item.id,
      name: item.author_name || item.title || 'Anonim',
      role: item.author_position || item.excerpt || '',
      avatar: item.thumbnail_url || null,
      content: item.content || '',
    }));
    
  } catch (error) {
    console.warn('Failed to fetch testimonials, using defaults', error);
    // Fallback to default testimonials
    testimonials.value = [
      {
        id: 1,
        name: 'Budi Santoso',
        role: 'Pengusaha',
        avatar: 'https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=150&h=150&fit=crop',
        content: 'Pelayanan sangat profesional dan membantu saya menemukan rumah impian dengan harga yang sesuai budget. Terima kasih!',
      },
      {
        id: 2,
        name: 'Siti Rahayu',
        role: 'Dokter',
        avatar: 'https://images.unsplash.com/photo-1494790108377-be9c29b29330?w=150&h=150&fit=crop',
        content: 'Proses pembelian rumah sangat mudah dan transparan. Tim sangat responsif dalam menjawab semua pertanyaan saya.',
      },
      {
        id: 3,
        name: 'Ahmad Wijaya',
        role: 'Manager',
        avatar: 'https://images.unsplash.com/photo-1472099645785-5658abf4ff4e?w=150&h=150&fit=crop',
        content: 'Sangat puas dengan layanan konsultasi investasi properti. Sekarang saya sudah punya 3 unit apartemen untuk passive income.',
      },
    ];
  } finally {
    isLoading.value = false;
  }
};

onMounted(() => {
  console.log('TestimonialsSection mounted', props.pageData);
  fetchTestimonials();
});
</script>
