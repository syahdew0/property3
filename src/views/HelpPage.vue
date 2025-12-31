<template>
  <main class="pt-20 pb-16 bg-slate-50 min-h-screen">
    <!-- Hero Banner -->
    <div class="bg-gradient-to-r from-primary to-primary-800 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <h1 class="text-3xl sm:text-4xl font-bold text-white mb-4">Pusat Bantuan</h1>
        <p class="text-white/80 text-lg max-w-2xl">
          Temukan jawaban untuk pertanyaan Anda atau hubungi tim support kami.
        </p>
        
        <nav class="mt-6 flex items-center gap-2 text-white/60 text-sm">
          <router-link to="/" class="hover:text-white transition-colors">Beranda</router-link>
          <i class="fas fa-chevron-right text-xs"></i>
          <span class="text-white">Bantuan</span>
        </nav>
      </div>
    </div>
    
    <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
      <!-- Search -->
      <div class="bg-white rounded-2xl p-6 shadow-sm border border-slate-100 mb-10">
        <div class="relative max-w-2xl mx-auto">
          <input
            v-model="searchQuery"
            type="text"
            placeholder="Cari pertanyaan..."
            class="input-field pl-12 py-4 text-lg"
          />
          <i class="fas fa-search absolute left-4 top-1/2 -translate-y-1/2 text-slate-400 text-xl"></i>
        </div>
      </div>
      
      <!-- Quick Links -->
      <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-4 mb-10">
        <div
          v-for="(link, index) in quickLinks"
          :key="index"
          class="bg-white rounded-xl p-5 shadow-sm border border-slate-100 hover:shadow-md hover:-translate-y-1 transition-all cursor-pointer text-center"
        >
          <div class="w-12 h-12 mx-auto rounded-xl bg-secondary/10 flex items-center justify-center text-secondary mb-3">
            <i :class="[link.icon, 'text-xl']"></i>
          </div>
          <h3 class="font-semibold text-slate-900">{{ link.title }}</h3>
        </div>
      </div>
      
      <!-- FAQ Section -->
      <div class="bg-white rounded-2xl p-6 lg:p-8 shadow-sm border border-slate-100">
        <h2 class="text-2xl font-bold text-slate-900 mb-6">Pertanyaan Umum</h2>
        
        <div class="space-y-4">
          <div
            v-for="(faq, index) in filteredFaqs"
            :key="index"
            class="border border-slate-100 rounded-xl overflow-hidden"
          >
            <button
              @click="toggleFaq(index)"
              class="w-full flex items-center justify-between p-5 text-left hover:bg-slate-50 transition-colors"
            >
              <span class="font-semibold text-slate-900 pr-4">{{ faq.question }}</span>
              <div
                class="w-8 h-8 flex-shrink-0 rounded-full bg-secondary/10 flex items-center justify-center text-secondary transition-transform duration-300"
                :class="{ 'rotate-180': activeIndex === index }"
              >
                <i class="fas fa-chevron-down text-sm"></i>
              </div>
            </button>
            
            <transition
              enter-active-class="transition-all duration-300 ease-out"
              enter-from-class="max-h-0 opacity-0"
              enter-to-class="max-h-96 opacity-100"
              leave-active-class="transition-all duration-200 ease-in"
              leave-from-class="max-h-96 opacity-100"
              leave-to-class="max-h-0 opacity-0"
            >
              <div v-if="activeIndex === index" class="overflow-hidden">
                <div class="px-5 pb-5 text-slate-600 leading-relaxed border-t border-slate-100 pt-4">
                  {{ faq.answer }}
                </div>
              </div>
            </transition>
          </div>
        </div>
        
        <!-- No Results -->
        <div v-if="filteredFaqs.length === 0" class="text-center py-8">
          <i class="fas fa-search text-4xl text-slate-300 mb-4"></i>
          <p class="text-slate-500">Tidak ada hasil untuk "{{ searchQuery }}"</p>
        </div>
      </div>
      
      <!-- Contact Support -->
      <div class="mt-10 bg-gradient-to-r from-secondary to-secondary-600 rounded-2xl p-8 text-center text-white">
        <h3 class="text-2xl font-bold mb-2">Masih butuh bantuan?</h3>
        <p class="text-white/80 mb-6">Tim support kami siap membantu Anda 24/7</p>
        <div class="flex flex-col sm:flex-row justify-center gap-4">
          <a
            href="https://wa.me/6281234567890"
            target="_blank"
            class="inline-flex items-center justify-center gap-2 px-6 py-3 rounded-xl bg-white text-secondary font-semibold hover:bg-white/90 transition-colors"
          >
            <i class="fab fa-whatsapp text-xl"></i>
            Chat WhatsApp
          </a>
          <router-link
            to="/contact"
            class="inline-flex items-center justify-center gap-2 px-6 py-3 rounded-xl border-2 border-white text-white font-semibold hover:bg-white/10 transition-colors"
          >
            <i class="fas fa-envelope"></i>
            Kirim Email
          </router-link>
        </div>
      </div>
    </div>
  </main>
</template>

<script setup>
import { ref, computed } from 'vue';

const searchQuery = ref('');
const activeIndex = ref(-1);

const quickLinks = [
  { icon: 'fas fa-home', title: 'Cari Properti' },
  { icon: 'fas fa-money-bill-wave', title: 'Pembayaran' },
  { icon: 'fas fa-file-contract', title: 'Dokumen' },
  { icon: 'fas fa-headset', title: 'Support' },
];

const faqs = ref([
  {
    question: 'Bagaimana cara mencari properti di platform ini?',
    answer: 'Anda dapat mencari properti dengan mengunjungi halaman Properti dan menggunakan filter yang tersedia seperti lokasi, harga, tipe properti, dan spesifikasi lainnya. Anda juga bisa menghubungi tim kami untuk bantuan pencarian yang lebih personal.',
  },
  {
    question: 'Apakah ada biaya untuk menggunakan layanan ini?',
    answer: 'Pendaftaran dan pencarian properti di platform kami sepenuhnya gratis. Biaya hanya berlaku untuk transaksi jual beli atau sewa yang berhasil, dan akan dijelaskan secara transparan sebelum Anda melakukan transaksi.',
  },
  {
    question: 'Bagaimana proses pembelian properti?',
    answer: 'Proses pembelian meliputi: 1) Pemilihan properti, 2) Survei lokasi, 3) Negosiasi harga, 4) Pengecekan legalitas, 5) Pembayaran DP (Down Payment), 6) Proses KPR jika menggunakan pembiayaan bank, 7) Akad kredit/jual beli, 8) Serah terima kunci.',
  },
  {
    question: 'Apakah bisa mengajukan KPR melalui platform ini?',
    answer: 'Ya, kami bekerja sama dengan berbagai bank untuk membantu Anda mengajukan KPR dengan proses yang lebih mudah. Tim kami akan membantu memilih bank dengan suku bunga terbaik dan memandu Anda melalui seluruh proses pengajuan.',
  },
  {
    question: 'Berapa lama proses dari booking hingga serah terima?',
    answer: 'Waktu proses bervariasi tergantung pada jenis transaksi: untuk pembelian cash biasanya 30-60 hari, sedangkan untuk pembelian dengan KPR biasanya 60-120 hari tergantung proses persetujuan bank.',
  },
  {
    question: 'Apakah properti yang ditampilkan sudah diverifikasi?',
    answer: 'Ya, semua properti yang ditampilkan di platform kami telah melalui proses verifikasi untuk memastikan keabsahan dokumen dan kondisi properti. Kami berkomitmen untuk memberikan informasi yang akurat dan transparan.',
  },
  {
    question: 'Bagaimana cara menjual properti saya?',
    answer: 'Untuk menjual properti Anda, silakan hubungi tim kami melalui halaman Kontak atau WhatsApp. Tim kami akan melakukan survei properti, membantu menentukan harga pasar, dan memasarkan properti Anda kepada calon pembeli potensial.',
  },
  {
    question: 'Apa saja dokumen yang diperlukan untuk transaksi?',
    answer: 'Dokumen yang umumnya diperlukan: KTP, KK, NPWP, Surat Nikah (jika sudah menikah), Slip gaji/bukti penghasilan (untuk KPR), dan dokumen properti seperti SHM/SHGB, IMB, dan PBB.',
  },
]);

const toggleFaq = (index) => {
  activeIndex.value = activeIndex.value === index ? -1 : index;
};

const filteredFaqs = computed(() => {
  if (!searchQuery.value) return faqs.value;
  
  const query = searchQuery.value.toLowerCase();
  return faqs.value.filter(faq =>
    faq.question.toLowerCase().includes(query) ||
    faq.answer.toLowerCase().includes(query)
  );
});
</script>
