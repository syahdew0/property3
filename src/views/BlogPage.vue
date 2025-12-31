<template>
  <main class="pt-20 pb-16 bg-slate-50 min-h-screen">
    <!-- Hero Banner -->
    <div class="bg-gradient-to-r from-primary to-primary-800 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <h1 class="text-3xl sm:text-4xl font-bold text-white mb-4">Blog & Artikel</h1>
        <p class="text-white/80 text-lg max-w-2xl">
          Temukan informasi terbaru seputar properti, tips investasi, dan berita terkini.
        </p>
        
        <nav class="mt-6 flex items-center gap-2 text-white/60 text-sm">
          <router-link to="/" class="hover:text-white transition-colors">Beranda</router-link>
          <i class="fas fa-chevron-right text-xs"></i>
          <span class="text-white">Blog</span>
        </nav>
      </div>
    </div>
    
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
      <!-- Loading State -->
      <div v-if="isLoading" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
        <div v-for="n in 6" :key="n" class="card animate-pulse">
          <div class="h-48 bg-slate-200"></div>
          <div class="p-5 space-y-3">
            <div class="h-4 bg-slate-200 rounded w-1/4"></div>
            <div class="h-5 bg-slate-200 rounded w-3/4"></div>
            <div class="h-3 bg-slate-200 rounded w-full"></div>
            <div class="h-3 bg-slate-200 rounded w-2/3"></div>
          </div>
        </div>
      </div>
      
      <!-- Posts Grid -->
      <div v-else class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
        <article
          v-for="post in posts"
          :key="post.id"
          class="card group cursor-pointer"
          @click="viewPost(post)"
        >
          <!-- Image -->
          <div class="relative overflow-hidden">
            <img
              :src="post.thumbnail_url || 'https://images.unsplash.com/photo-1486406146926-c627a92ad1ab?w=600&q=80'"
              :alt="post.title"
              class="card-image group-hover:scale-110 transition-transform duration-500"
            />
            <div class="absolute top-4 left-4">
              <span class="px-3 py-1 bg-secondary text-white text-sm font-medium rounded-full">
                {{ post.categories?.[0]?.name || 'Artikel' }}
              </span>
            </div>
          </div>
          
          <!-- Content -->
          <div class="card-body">
            <p class="text-slate-500 text-sm mb-2 flex items-center gap-2">
              <i class="fas fa-calendar-alt"></i>
              {{ formatDate(post.created_at) }}
            </p>
            <h3 class="font-bold text-lg text-slate-900 group-hover:text-primary transition-colors line-clamp-2 mb-3">
              {{ post.title }}
            </h3>
            <p class="text-slate-600 text-sm line-clamp-3">
              {{ post.excerpt || stripHtml(post.content) }}
            </p>
            
            <div class="mt-4 pt-4 border-t border-slate-100">
              <span class="inline-flex items-center gap-2 text-secondary font-medium text-sm group-hover:gap-3 transition-all">
                Baca Selengkapnya
                <i class="fas fa-arrow-right"></i>
              </span>
            </div>
          </div>
        </article>
      </div>
      
      <!-- Empty State -->
      <div v-if="!isLoading && posts.length === 0" class="text-center py-16 bg-white rounded-2xl">
        <div class="w-20 h-20 mx-auto mb-4 rounded-full bg-slate-100 flex items-center justify-center">
          <i class="fas fa-newspaper text-3xl text-slate-400"></i>
        </div>
        <h3 class="text-xl font-semibold text-slate-700">Belum ada artikel</h3>
        <p class="text-slate-500 mt-2">Artikel akan segera tersedia</p>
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
          v-for="page in totalPages"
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
  </main>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import axios from 'axios';
import API_ENDPOINTS from '@/config/api';

const posts = ref([]);
const isLoading = ref(true);
const currentPage = ref(1);
const totalPages = ref(1);

// Format date
const formatDate = (dateStr) => {
  if (!dateStr) return '';
  const date = new Date(dateStr);
  return date.toLocaleDateString('id-ID', {
    day: 'numeric',
    month: 'long',
    year: 'numeric',
  });
};

// Strip HTML
const stripHtml = (html) => {
  if (!html) return '';
  return html.replace(/<[^>]*>/g, '').substring(0, 150) + '...';
};

// View post
const viewPost = (post) => {
  // Can implement post detail view or modal
  console.log('View post:', post);
};

// Fetch posts
const fetchPosts = async () => {
  isLoading.value = true;
  try {
    const response = await axios.get(API_ENDPOINTS.allPosts());
    const data = response?.data?.data || response?.data || [];
    posts.value = Array.isArray(data) ? data : [];
    
    // Calculate pagination
    totalPages.value = Math.ceil(posts.value.length / 9);
  } catch (error) {
    console.warn('Failed to fetch posts', error);
    posts.value = [];
  } finally {
    isLoading.value = false;
  }
};

onMounted(() => {
  fetchPosts();
});
</script>
