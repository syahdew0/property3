<template>
  <main class="bg-white text-slate-900 pt-16">
    <section id="home">
      <HeroSection :pageData="pageData" />
    </section>
    <section id="about">
      <AboutSection :pageData="pageData" />
    </section>
    <section id="properties">
      <PropertyListSection :pageData="pageData" />
    </section>
    <section id="featured">
      <FeaturedPropertiesSection :pageData="pageData" />
    </section>
    <section id="services">
      <ServicesSection :pageData="pageData" />
    </section>
    <section id="testimonials">
      <TestimonialsSection :pageData="pageData" />
    </section>
    <section id="faq">
      <FAQSection :pageData="pageData" />
    </section>
    <section id="contact">
      <ContactSection :pageData="pageData" />
    </section>
  </main>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import axios from 'axios';
import API_ENDPOINTS from '@/config/api';

import HeroSection from '@/components/sections/HeroSection.vue';
import AboutSection from '@/components/sections/AboutSection.vue';
import PropertyListSection from '@/components/sections/PropertyListSection.vue';
import FeaturedPropertiesSection from '@/components/sections/FeaturedPropertiesSection.vue';
import ServicesSection from '@/components/sections/ServicesSection.vue';
import TestimonialsSection from '@/components/sections/TestimonialsSection.vue';
import FAQSection from '@/components/sections/FAQSection.vue';
import ContactSection from '@/components/sections/ContactSection.vue';

// Storage key
const HOME_PAGE = 'Home';
const HOME_STORAGE_KEY = `customPageData:${HOME_PAGE}`;

const pageData = ref({});

// Fetch custom page data
const fetchPageData = async () => {
  try {
    const response = await axios.get(API_ENDPOINTS.customPages, {
      params: {
        isFrontend: true,
        page: HOME_PAGE,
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
    
    pageData.value = processed;
    
    // Cache to localStorage
    try {
      localStorage.setItem(HOME_STORAGE_KEY, JSON.stringify(processed));
    } catch (err) {
      console.warn('Failed to cache page data', err);
    }
  } catch (error) {
    console.warn('Failed to fetch page data, using cached', error);
    
    // Try to load from cache
    try {
      const cached = localStorage.getItem(HOME_STORAGE_KEY);
      if (cached) {
        pageData.value = JSON.parse(cached);
      }
    } catch (err) {
      console.warn('Failed to read cached data', err);
    }
  }
};

onMounted(() => {
  fetchPageData();
});
</script>
