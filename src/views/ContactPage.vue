<template>
  <main class="pt-20 pb-16 bg-slate-50 min-h-screen">
    <!-- Hero Banner -->
    <div class="bg-gradient-to-r from-primary to-primary-800 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <h1 class="text-3xl sm:text-4xl font-bold text-white mb-4">{{ pageState.title }}</h1>
        <p class="text-white/80 text-lg max-w-2xl">
          {{ pageState.subtitle }}
        </p>
        
        <nav class="mt-6 flex items-center gap-2 text-white/60 text-sm">
          <router-link to="/" class="hover:text-white transition-colors">Beranda</router-link>
          <i class="fas fa-chevron-right text-xs"></i>
          <span class="text-white">Kontak</span>
        </nav>
      </div>
    </div>
    
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
      <div class="grid lg:grid-cols-3 gap-8">
        <!-- Contact Info -->
        <div class="lg:col-span-1 space-y-6">
          <div
            v-for="(info, index) in pageState.contactInfo"
            :key="index"
            class="bg-white rounded-2xl p-6 shadow-sm border border-slate-100"
          >
            <div class="w-14 h-14 rounded-xl bg-secondary/10 flex items-center justify-center text-secondary mb-4">
              <i :class="[getIcon(info.title), 'text-2xl']"></i>
            </div>
            <h3 class="font-bold text-lg text-slate-900 mb-2">{{ info.title }}</h3>
            <div class="text-slate-600" v-html="formatContent(info.content)"></div>
          </div>
        </div>
        
        <!-- Contact Form -->
        <div class="lg:col-span-2">
          <div class="bg-white rounded-2xl p-6 lg:p-8 shadow-sm border border-slate-100">
            <h2 class="text-2xl font-bold text-slate-900 mb-2">Kirim Pesan</h2>
            <p class="text-slate-600 mb-8">
              Isi form di bawah ini dan tim kami akan segera menghubungi Anda.
            </p>
            
            <form @submit.prevent="handleSubmit" class="space-y-6">
              <div class="grid sm:grid-cols-2 gap-6">
                <div>
                  <label class="block text-sm font-medium text-slate-700 mb-2">
                    Nama Lengkap <span class="text-red-500">*</span>
                  </label>
                  <input
                    v-model="form.name"
                    type="text"
                    class="input-field"
                    placeholder="John Doe"
                    required
                  />
                </div>
                <div>
                  <label class="block text-sm font-medium text-slate-700 mb-2">
                    Email <span class="text-red-500">*</span>
                  </label>
                  <input
                    v-model="form.email"
                    type="email"
                    class="input-field"
                    placeholder="john@example.com"
                    required
                  />
                </div>
              </div>
              
              <div class="grid sm:grid-cols-2 gap-6">
                <div>
                  <label class="block text-sm font-medium text-slate-700 mb-2">
                    Nomor Telepon <span class="text-red-500">*</span>
                  </label>
                  <input
                    v-model="form.phone"
                    type="tel"
                    class="input-field"
                    placeholder="+62 812 3456 7890"
                    required
                  />
                </div>
                <div>
                  <label class="block text-sm font-medium text-slate-700 mb-2">
                    Subjek
                  </label>
                  <select v-model="form.subject" class="input-field">
                    <option value="">Pilih Subjek</option>
                    <option value="inquiry">Pertanyaan Umum</option>
                    <option value="property">Konsultasi Properti</option>
                    <option value="partnership">Kerjasama</option>
                    <option value="complaint">Keluhan</option>
                    <option value="other">Lainnya</option>
                  </select>
                </div>
              </div>
              
              <div>
                <label class="block text-sm font-medium text-slate-700 mb-2">
                  Pesan <span class="text-red-500">*</span>
                </label>
                <textarea
                  v-model="form.message"
                  class="input-field resize-none"
                  rows="6"
                  placeholder="Tuliskan pesan Anda di sini..."
                  required
                ></textarea>
              </div>
              
              <div class="flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4">
                <p class="text-slate-500 text-sm">
                  <span class="text-red-500">*</span> Wajib diisi
                </p>
                <button
                  type="submit"
                  class="btn-primary"
                  :disabled="isSubmitting"
                >
                  <i class="fas" :class="isSubmitting ? 'fa-spinner fa-spin' : 'fa-paper-plane'"></i>
                  {{ isSubmitting ? 'Mengirim...' : 'Kirim Pesan' }}
                </button>
              </div>
            </form>
            
            <!-- Success Message -->
            <div
              v-if="isSuccess"
              class="mt-6 p-4 bg-green-50 border border-green-200 rounded-xl flex items-center gap-3 text-green-700"
            >
              <i class="fas fa-check-circle text-xl"></i>
              <p>Pesan Anda berhasil dikirim! Kami akan segera menghubungi Anda.</p>
            </div>
          </div>
          
          <!-- Map Embed -->
          <div class="mt-8 bg-white rounded-2xl overflow-hidden shadow-sm border border-slate-100">
            <iframe
              v-if="pageState.mapUrl"
              class="w-full h-64 lg:h-80"
              frameborder="0"
              scrolling="no"
              marginheight="0"
              marginwidth="0"
              :src="pageState.mapUrl"
            ></iframe>
            <div v-else class="h-64 lg:h-80 bg-slate-200 flex items-center justify-center">
              <div class="text-center">
                <i class="fas fa-map-marked-alt text-4xl text-slate-400 mb-2"></i>
                <p class="text-slate-500">Peta Lokasi</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </main>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import axios from 'axios';
import API_ENDPOINTS from '@/config/api';

// Storage key untuk cache
const CONTACT_PAGE = 'Contact';
const CONTACT_STORAGE_KEY = `customPageData:${CONTACT_PAGE}`;

// Base/default values
const baseState = {
  title: 'Hubungi Kami',
  subtitle: 'Kami siap membantu Anda. Hubungi kami kapan saja untuk informasi lebih lanjut.',
  mapUrl: '',
  contactInfo: [
    { title: 'Alamat Kantor', content: 'Jl. Sudirman No. 123<br />Jakarta Pusat, 10220<br />Indonesia' },
    { title: 'Telepon', content: '+62 812 3456 7890<br />(021) 1234-5678' },
    { title: 'Email', content: 'info@property.com<br />support@property.com' },
    { title: 'Jam Operasional', content: 'Senin - Jumat: 08:00 - 17:00<br />Sabtu: 09:00 - 15:00<br />Minggu: Tutup' },
  ],
};

const pageState = ref({ ...baseState });

const form = ref({
  name: '',
  email: '',
  phone: '',
  subject: '',
  message: '',
});

const isSubmitting = ref(false);
const isSuccess = ref(false);

// Get icon based on title
const getIcon = (title) => {
  const lower = title?.toLowerCase() || '';
  if (lower.includes('alamat') || lower.includes('address')) return 'fas fa-map-marker-alt';
  if (lower.includes('telepon') || lower.includes('phone')) return 'fas fa-phone-alt';
  if (lower.includes('email')) return 'fas fa-envelope';
  if (lower.includes('jam') || lower.includes('hour') || lower.includes('operasional')) return 'fas fa-clock';
  return 'fas fa-info-circle';
};

// Format content - convert newlines to br
const formatContent = (content) => {
  if (!content) return '';
  // If already has HTML, return as-is
  if (content.includes('<')) return content;
  // Convert newlines to br
  return content.replace(/\n/g, '<br />');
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

// Fetch page data from CMS
const fetchPageData = async () => {
  try {
    const response = await axios.get(API_ENDPOINTS.customPages, {
      params: {
        isFrontend: true,
        page: CONTACT_PAGE,
      },
    });
    
    const data = response?.data?.data || response?.data || {};
    
    // Process data into key-value format by tag
    const processed = {};
    if (Array.isArray(data)) {
      data.forEach(item => {
        const tag = item?.tag || item?.key;
        if (tag) {
          if (!processed[tag]) {
            processed[tag] = [];
          }
          processed[tag].push(item);
        }
      });
    } else if (typeof data === 'object') {
      Object.assign(processed, data);
    }
    
    // Cache to localStorage
    try {
      localStorage.setItem(CONTACT_STORAGE_KEY, JSON.stringify(processed));
    } catch (err) {
      console.warn('Failed to cache page data', err);
    }
    
    // Apply CMS data
    applyContent(processed);
  } catch (error) {
    console.warn('Failed to fetch page data, using cached', error);
    
    // Try to load from cache
    try {
      const cached = localStorage.getItem(CONTACT_STORAGE_KEY);
      if (cached) {
        applyContent(JSON.parse(cached));
      }
    } catch (err) {
      console.warn('Failed to read cached data', err);
    }
  }
};

// Apply content from CMS data
const applyContent = (source) => {
  const getField = (obj, key1, key2) => (obj ? obj[key1] || obj[key2] || '' : '');
  
  const titleObj = getItemByTag('contact_title9', source)[0] || {};
  const infoItems = getItemByTag('contact_info9', source);
  const mapObj = getItemByTag('embed_maps9', source)[0] || {};
  
  pageState.value = {
    title: getField(titleObj, 'title', 'heading') || baseState.title,
    subtitle: getField(titleObj, 'content', 'subtitle') || baseState.subtitle,
    mapUrl: getField(mapObj, 'link', 'Link') || baseState.mapUrl,
    contactInfo: infoItems.length > 0
      ? infoItems.map(item => ({
          title: item?.title || '',
          content: item?.content || '',
        }))
      : baseState.contactInfo,
  };
};

const handleSubmit = async () => {
  isSubmitting.value = true;
  
  // Simulate API call
  await new Promise(resolve => setTimeout(resolve, 1500));
  
  // Send via WhatsApp
  const message = `Nama: ${form.value.name}\nEmail: ${form.value.email}\nTelepon: ${form.value.phone}\nSubjek: ${form.value.subject}\n\nPesan:\n${form.value.message}`;
  const waLink = `https://wa.me/6281234567890?text=${encodeURIComponent(message)}`;
  window.open(waLink, '_blank');
  
  isSubmitting.value = false;
  isSuccess.value = true;
  
  // Reset form
  form.value = {
    name: '',
    email: '',
    phone: '',
    subject: '',
    message: '',
  };
  
  // Hide success message after 5 seconds
  setTimeout(() => {
    isSuccess.value = false;
  }, 5000);
};

onMounted(() => {
  fetchPageData();
});
</script>
