<template>
  <footer class="bg-slate-900 text-white">
    <!-- Main Footer -->
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12 md:py-16">
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8 lg:gap-12">
        <!-- Brand Column -->
        <div class="lg:col-span-1">
          <router-link to="/" class="inline-block mb-6">
            <img
              v-if="logo"
              :src="logo"
              alt="Logo"
              class="h-12 w-auto object-contain brightness-0 invert"
            />
            <span v-else class="text-2xl font-bold text-white">
              {{ siteName }}
            </span>
          </router-link>
          <p class="text-slate-400 text-sm leading-relaxed mb-6">
            {{ siteDescription }}
          </p>
          <!-- Social Links -->
          <div class="flex gap-3">
            <a
              v-for="social in socialLinks"
              :key="social.name"
              :href="social.url"
              target="_blank"
              rel="noopener noreferrer"
              class="w-10 h-10 flex items-center justify-center rounded-lg bg-slate-800 text-slate-400 hover:bg-secondary hover:text-white transition-all duration-200"
            >
              <i :class="social.icon"></i>
            </a>
          </div>
        </div>

        <!-- Quick Links -->
        <div>
          <h3 class="text-lg font-semibold mb-6">Menu Cepat</h3>
          <ul class="space-y-3">
            <li v-for="item in quickLinks" :key="item.path">
              <router-link
                :to="item.path"
                class="text-slate-400 hover:text-secondary transition-colors inline-flex items-center gap-2"
              >
                <i class="fas fa-chevron-right text-xs"></i>
                {{ item.title }}
              </router-link>
            </li>
          </ul>
        </div>

        <!-- Services -->
        <div>
          <h3 class="text-lg font-semibold mb-6">Layanan</h3>
          <ul class="space-y-3">
            <li v-for="service in serviceLinks" :key="service.title">
              <a
                :href="service.path"
                class="text-slate-400 hover:text-secondary transition-colors inline-flex items-center gap-2"
              >
                <i class="fas fa-chevron-right text-xs"></i>
                {{ service.title }}
              </a>
            </li>
          </ul>
        </div>

        <!-- Contact Info -->
        <div>
          <h3 class="text-lg font-semibold mb-6">Hubungi Kami</h3>
          <ul class="space-y-4">
            <li class="flex items-start gap-3">
              <div class="w-10 h-10 flex-shrink-0 flex items-center justify-center rounded-lg bg-slate-800 text-secondary">
                <i class="fas fa-map-marker-alt"></i>
              </div>
              <div class="text-slate-400 text-sm">
                {{ contactInfo.address || 'Jakarta, Indonesia' }}
              </div>
            </li>
            <li class="flex items-start gap-3">
              <div class="w-10 h-10 flex-shrink-0 flex items-center justify-center rounded-lg bg-slate-800 text-secondary">
                <i class="fas fa-phone-alt"></i>
              </div>
              <div class="text-slate-400 text-sm">
                {{ contactInfo.phone || '+62 812 3456 7890' }}
              </div>
            </li>
            <li class="flex items-start gap-3">
              <div class="w-10 h-10 flex-shrink-0 flex items-center justify-center rounded-lg bg-slate-800 text-secondary">
                <i class="fas fa-envelope"></i>
              </div>
              <div class="text-slate-400 text-sm">
                {{ contactInfo.email || 'info@property.com' }}
              </div>
            </li>
          </ul>
        </div>
      </div>
    </div>

    <!-- Bottom Bar -->
    <div class="border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6">
        <div class="flex flex-col md:flex-row items-center justify-between gap-4">
          <p class="text-slate-500 text-sm text-center md:text-left">
            &copy; {{ currentYear }} {{ siteName }}. All rights reserved.
          </p>
          <div class="flex items-center gap-6">
            <router-link to="/help" class="text-slate-500 text-sm hover:text-secondary transition-colors">
              Kebijakan Privasi
            </router-link>
            <router-link to="/help" class="text-slate-500 text-sm hover:text-secondary transition-colors">
              Syarat & Ketentuan
            </router-link>
          </div>
        </div>
      </div>
    </div>
  </footer>
</template>

<script setup>
import { ref, onMounted, inject } from 'vue';
import axios from 'axios';
import API_ENDPOINTS, { API_URL } from '@/config/api';

/* global defineProps */
const props = defineProps({
  settings: { type: Object, default: () => ({}) },
});

const siteInfo = inject('siteInfo', {});

const logo = ref('');
const siteName = ref('Property Template');
const siteDescription = ref('Platform properti terpercaya untuk menemukan hunian impian Anda dengan harga terbaik dan pelayanan profesional.');
const currentYear = new Date().getFullYear();

const contactInfo = ref({
  address: 'Jakarta, Indonesia',
  phone: '+62 812 3456 7890',
  email: 'info@property.com',
});

const quickLinks = ref([
  { title: 'Beranda', path: '/' },
  { title: 'Properti', path: '/listing' },
  { title: 'Kontak', path: '/contact' },
  { title: 'Bantuan', path: '/help' },
]);

const serviceLinks = ref([
  { title: 'Jual Properti', path: '#' },
  { title: 'Sewa Properti', path: '#' },
  { title: 'Konsultasi', path: '#' },
  { title: 'Penilaian Properti', path: '#' },
]);

const socialLinks = ref([
  { name: 'Facebook', icon: 'fab fa-facebook-f', url: '#' },
  { name: 'Instagram', icon: 'fab fa-instagram', url: '#' },
  { name: 'Twitter', icon: 'fab fa-twitter', url: '#' },
  { name: 'WhatsApp', icon: 'fab fa-whatsapp', url: '#' },
]);

// Join URL helper
const joinUrl = (base, path) => {
  if (!base || !path) return path || base || '';
  const cleanBase = base.endsWith('/') ? base.slice(0, -1) : base;
  const cleanPath = path.startsWith('/') ? path : `/${path}`;
  return `${cleanBase}${cleanPath}`;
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

// Fetch footer menu
const fetchFooterMenu = async () => {
  try {
    const response = await axios.get(API_ENDPOINTS.FOOTER_MENU);
    const data = response?.data?.data || response?.data || {};
    
    if (data.menus && data.menus.length > 0) {
      quickLinks.value = data.menus.map(item => ({
        title: item.title || item.name,
        path: item.path || item.url || '/',
      }));
    }
    
    if (data.contact) {
      contactInfo.value = {
        address: data.contact.address || contactInfo.value.address,
        phone: data.contact.phone || contactInfo.value.phone,
        email: data.contact.email || contactInfo.value.email,
      };
    }
    
    if (data.social && data.social.length > 0) {
      socialLinks.value = data.social.map(item => ({
        name: item.name,
        icon: item.icon,
        url: item.url,
      }));
    }
  } catch (error) {
    console.warn('Failed to fetch footer menu, using defaults', error);
  }
};

onMounted(() => {
  siteName.value = siteInfo?.site_title || props.settings?.site_title || 'Property Template';
  siteDescription.value = siteInfo?.site_description || props.settings?.site_description || siteDescription.value;
  
  fetchLogo();
  fetchFooterMenu();
});
</script>
