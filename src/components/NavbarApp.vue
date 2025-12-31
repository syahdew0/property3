<template>
  <nav
    class="fixed top-0 left-0 right-0 z-50 transition-all duration-300"
    :class="[
      isScrolled 
        ? 'bg-white/95 backdrop-blur-lg shadow-lg border-b border-slate-100' 
        : 'bg-transparent'
    ]"
  >
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-16 md:h-20">
        <!-- Logo -->
        <router-link to="/" class="flex items-center gap-3">
          <img
            v-if="logo"
            :src="logo"
            alt="Logo"
            class="h-10 md:h-12 w-auto object-contain"
          />
          <div v-else class="w-10 h-10 md:w-12 md:h-12 bg-primary rounded-lg flex items-center justify-center">
            <i class="fas fa-building text-white text-lg md:text-xl"></i>
          </div>
          <div class="hidden sm:block">
            <h1 class="text-lg md:text-xl font-bold text-gray-900">
              {{ siteTitle }}
            </h1>
            <p class="text-xs text-gray-500">
              {{ siteDescription }}
            </p>
          </div>
        </router-link>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-1">
          <template v-for="item in menus" :key="item.id">
            <router-link
              v-if="!item.path?.startsWith('http')"
              :to="item.path"
              class="px-4 py-2 rounded-lg font-medium transition-all duration-200"
              :class="[
                isScrolled 
                  ? 'text-slate-700 hover:text-primary hover:bg-primary/5' 
                  : 'text-gray-900 hover:text-gray-500 hover:bg-gray-50/10'
              ]"
            >
              {{ item.title }}
            </router-link>
            <a
              v-else
              :href="item.path"
              :target="item.target || '_blank'"
              class="px-4 py-2 rounded-lg font-medium transition-all duration-200"
              :class="[
                isScrolled 
                  ? 'text-slate-700 hover:text-primary hover:bg-primary/5' 
                  : 'text-white/90 hover:text-white hover:bg-white/10'
              ]"
            >
              {{ item.title }}
            </a>
          </template>
          
          <!-- CTA Button -->
          <router-link
            to="/contact"
            class="ml-4 px-5 py-2.5 rounded-xl font-semibold transition-all duration-200"
            :class="[
              isScrolled
                ? 'bg-primary text-white hover:bg-primary-700'
                : 'bg-white text-primary hover:bg-white/90'
            ]"
          >
            <i class="fas fa-phone-alt mr-2"></i>
            Hubungi Kami
          </router-link>
        </div>

        <!-- Mobile Menu Button -->
        <button
          @click="isMobileMenuOpen = !isMobileMenuOpen"
          class="md:hidden p-2 rounded-lg transition-colors"
          :class="isScrolled ? 'text-slate-700 hover:bg-slate-100' : 'text-white hover:bg-white/10'"
        >
          <i class="fas" :class="isMobileMenuOpen ? 'fa-times' : 'fa-bars'" style="font-size: 1.25rem;"></i>
        </button>
      </div>
    </div>

    <!-- Mobile Menu -->
    <transition
      enter-active-class="transition duration-200 ease-out"
      enter-from-class="opacity-0 -translate-y-2"
      enter-to-class="opacity-100 translate-y-0"
      leave-active-class="transition duration-150 ease-in"
      leave-from-class="opacity-100 translate-y-0"
      leave-to-class="opacity-0 -translate-y-2"
    >
      <div
        v-if="isMobileMenuOpen"
        class="md:hidden bg-white border-t border-slate-100 shadow-lg"
      >
        <div class="px-4 py-4 space-y-1">
          <template v-for="item in menus" :key="item.id">
            <router-link
              v-if="!item.path?.startsWith('http')"
              :to="item.path"
              @click="isMobileMenuOpen = false"
              class="block px-4 py-3 rounded-lg text-slate-700 font-medium hover:bg-primary/5 hover:text-primary transition-colors"
            >
              {{ item.title }}
            </router-link>
            <a
              v-else
              :href="item.path"
              :target="item.target || '_blank'"
              @click="isMobileMenuOpen = false"
              class="block px-4 py-3 rounded-lg text-slate-700 font-medium hover:bg-primary/5 hover:text-primary transition-colors"
            >
              {{ item.title }}
            </a>
          </template>
          
          <router-link
            to="/contact"
            @click="isMobileMenuOpen = false"
            class="block w-full mt-4 px-4 py-3 bg-primary text-white text-center font-semibold rounded-xl hover:bg-primary-700 transition-colors"
          >
            <i class="fas fa-phone-alt mr-2"></i>
            Hubungi Kami
          </router-link>
        </div>
      </div>
    </transition>
  </nav>
</template>

<script setup>
import { ref, onMounted, onUnmounted, inject } from 'vue';
import axios from 'axios';
import API_ENDPOINTS, { API_URL } from '@/config/api';

/* global defineProps */
const props = defineProps({
  settings: { type: Object, default: () => ({}) },
  menuItems: { type: Array, default: () => [] },
});

const siteInfo = inject('siteInfo', {});

const logo = ref('');
const siteTitle = ref('Property Template');
const siteDescription = ref('Find Your Dream Property');
const menus = ref([]);
const isScrolled = ref(false);
const isMobileMenuOpen = ref(false);

const defaultMenuItems = [
  { id: 1, title: 'Beranda', path: '/' },
  { id: 2, title: 'Properti', path: '/listing' },
  { id: 3, title: 'Blog', path: '/blog' },
  { id: 4, title: 'Bantuan', path: '/help' },
];

// Join URL helper
const joinUrl = (base, path) => {
  if (!base || !path) return path || base || '';
  const cleanBase = base.endsWith('/') ? base.slice(0, -1) : base;
  const cleanPath = path.startsWith('/') ? path : `/${path}`;
  return `${cleanBase}${cleanPath}`;
};

// Handle scroll
const handleScroll = () => {
  isScrolled.value = window.scrollY > 50;
};

// Fetch logo from API
const fetchLogo = async () => {
  try {
    const res = await axios.get(API_ENDPOINTS.settingLogo);
    const raw = res?.data?.data || res?.data || {};
    const candidate = raw.logo || raw.icon || raw.value;
    if (candidate) {
      logo.value = /^https?:\/\//i.test(candidate) ? candidate : joinUrl(API_URL, candidate);
    }
  } catch (error) {
    logo.value = props.settings?.logo || siteInfo?.logo || '';
  }
};

// Fetch site settings from API
const websiteId = 1;
const fetchSiteSettings = async () => {
  try {
    const res = await axios.get(API_ENDPOINTS.siteSettingsPublic(websiteId));
    const settings = res.data?.settings || res.data?.data || res.data;
    
    if (settings) {
      siteTitle.value = settings.title || settings.site_title || siteTitle.value;
      siteDescription.value = settings.site_description || settings.description || settings.site_tagline || siteDescription.value;
    }
  } catch (err) {
    console.error('Error fetch site settings:', err);
    // Fallback ke props atau default
    siteTitle.value = props.settings?.site_title || siteInfo?.site_title || 'Property Template';
    siteDescription.value = props.settings?.site_tagline || siteInfo?.site_tagline || 'Find Your Dream Property';
  }
};

// Fetch menu from API
const fetchMenu = async () => {
  try {
    const menuGroup = window.MENU_GROUP_SLUG || 'main';
    const response = await axios.get(API_ENDPOINTS.menuListByGroup(menuGroup));
    const items = response?.data?.data || response?.data || [];
    
    if (items.length > 0) {
      menus.value = items.map(item => ({
        id: item.id,
        title: item.title || item.label || item.name,
        path: item.path || item.url || item.link || '/',
        target: item.target || '_self',
        parent_id: item.parent_id || null,
      }));
    } else {
      menus.value = defaultMenuItems;
    }
  } catch (error) {
    console.warn('Failed to fetch menu, using defaults', error);
    menus.value = defaultMenuItems;
  }
};

onMounted(async () => {
  window.addEventListener('scroll', handleScroll);
  handleScroll();
  
  await fetchLogo();
  await fetchSiteSettings();
  await fetchMenu();
});

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll);
});
</script>
