<script setup lang="ts">
const business = {
  name: "Beauty Max salon and training center",
  category: "Beauty Salon & Training Center",
  address: "20a, house 483,phase, 4a Street, Phase Phase 4A Ghauri Town, Islamabad, 44000, Pakistan",
  phone: "+92 310 0851340",
  rating: 4.8,
  reviewCount: 128,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLevNHpeHDN5whIS-B_6h8Pfzky3IULuJoYB2onuoM8jUEwpxa8PCTU7RxCBq4onb5DYFJJOp3kcYd0hXRJGiNwaNht8yM41DaC1w5BNJ9fbsza6seWtikj46hCRZW-UFkj-G2CHPeoOT-qc=w408-h725-k-no",
  description: "A premier beauty salon and professional training center in Islamabad, dedicated to providing high-quality beauty services including facials, hair treatments, makeup, and comprehensive beautician training programs in a hygienic and professional environment.",
  reviews: [
    { name: "Laibahasnain", rating: 5, text: "I had a wonderful experience at Beauty Max Salon & Training Center. The salon offers high-end facials, trendy hair colours and streaks, professional hair makeovers, and keratin treatments.", date: "2026-10-18" },
    { name: "Zahra Mehak", rating: 5, text: "Beauty Max Salon & Training Center is one of the best beauty salons and training centers in Islamabad. The staff is very professional, friendly and cooperative.", date: "2026-08-18" },
    { name: "Mustafa Awan", rating: 5, text: "The Beautician Training Course was very informative and practical. The trainer explained everything clearly and guided us patiently.", date: "2026-09-08" }
  ],
  services: [
    { title: "Professional Hair Services", desc: "Trendy hair colors, streaks, extensions, and professional makeovers." },
    { title: "Advanced Facials", desc: "High-end facial treatments for rejuvenated and glowing skin." },
    { title: "Manicure & Pedicure", desc: "Specialized whitening treatments with relaxing massages." },
    { title: "Keratin Treatments", desc: "Premium smoothing and straightening treatments." },
    { title: "Beautician Training", desc: "Hands-on professional training in makeup, skincare, and salon techniques." }
  ]
}

useSeoMeta({
  title: `${business.name} | ${business.category}`,
  description: business.description,
  ogTitle: business.name,
  ogDescription: business.description,
})

defineOgImage('BusinessInfo.takumi', {}, {
  width: 1200,
  height: 630
})

defineOgImage('BusinessInfoSquare.takumi', {}, {
  key: 'whatsapp',
  width: 800,
  height: 800,
})

const isOpen = ref(false)
</script>

<template>
  <UApp>
    <!-- Navigation -->
    <header class="sticky top-0 z-50 bg-white border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-6 h-20 flex items-center justify-between">
        <div class="font-bold text-xl text-gray-900 truncate">{{ business.name }}</div>
        <div class="hidden md:flex gap-8 text-sm font-medium text-gray-600">
          <a href="#about" class="hover:text-pink-600 transition">About</a>
          <a href="#services" class="hover:text-pink-600 transition">Services</a>
          <a href="#reviews" class="hover:text-pink-600 transition">Reviews</a>
        </div>
        <a :href="`tel:${business.phone.replace(/\s+/g, '')}`" class="bg-pink-600 text-white px-5 py-2.5 rounded-full text-sm font-semibold hover:bg-pink-700 transition">
          Call Now
        </a>
      </nav>
    </header>

    <main class="max-w-7xl mx-auto px-6 py-12 md:py-20">
      <!-- Hero -->
      <section class="grid md:grid-cols-2 gap-12 items-center mb-24">
        <div>
          <span class="text-pink-600 font-semibold tracking-wide uppercase text-xs">Welcome to Beauty Max</span>
          <h1 class="text-5xl md:text-6xl font-extrabold text-gray-900 mt-4 leading-tight">Expert Beauty Care & Professional Training</h1>
          <p class="text-lg text-gray-600 mt-6 leading-relaxed">{{ business.description }}</p>
          <div class="mt-10 flex gap-4">
            <a href="#services" class="bg-gray-900 text-white px-8 py-3 rounded-full font-semibold hover:bg-gray-800 transition">Explore Services</a>
          </div>
          <div class="mt-8 flex items-center gap-2 text-sm text-gray-500">
            <span class="font-bold text-gray-900">{{ business.rating }}</span>
            <span>★</span>
            <span>Based on {{ business.reviewCount }} reviews</span>
          </div>
        </div>
        <img :src="business.thumbnail" alt="Beauty Max Salon" class="w-full h-[500px] object-cover rounded-3xl shadow-xl" loading="lazy">
      </section>

      <!-- Services -->
      <section id="services" class="mb-24">
        <h2 class="text-3xl font-bold text-gray-900 mb-12">Our Services & Training</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div v-for="service in business.services" :key="service.title" class="p-8 bg-gray-50 rounded-2xl border border-gray-100 hover:border-pink-200 transition">
            <h3 class="text-xl font-semibold text-gray-900">{{ service.title }}</h3>
            <p class="text-gray-600 mt-3 text-sm leading-relaxed">{{ service.desc }}</p>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="mb-24">
        <h2 class="text-3xl font-bold text-gray-900 mb-12">Customer Love</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div v-for="review in business.reviews" :key="review.name" class="p-8 bg-white border border-gray-100 rounded-2xl shadow-sm">
            <div class="text-pink-500 text-lg mb-4">★★★★★</div>
            <p class="text-gray-700 text-sm leading-relaxed italic">"{{ review.text }}"</p>
            <p class="mt-6 font-semibold text-gray-900 text-sm">— {{ review.name }}</p>
          </div>
        </div>
      </section>

      <!-- Location / Contact -->
      <section id="contact" class="grid md:grid-cols-2 gap-12 bg-pink-50 p-10 md:p-16 rounded-3xl">
        <div>
          <h2 class="text-3xl font-bold text-gray-900 mb-6">Visit Us</h2>
          <p class="text-gray-700 leading-relaxed">{{ business.address }}</p>
          <div class="mt-8 space-y-4">
            <a :href="`tel:${business.phone.replace(/\s+/g, '')}`" class="block text-pink-600 font-semibold hover:underline">Phone: {{ business.phone }}</a>
            <a href="https://www.google.com/maps/place/Beauty+Max+salon+and+training+center" target="_blank" class="inline-block bg-white text-gray-900 px-6 py-3 rounded-full font-semibold hover:bg-gray-100 transition mt-4">
              Get Directions
            </a>
          </div>
        </div>
        <div class="bg-gray-200 rounded-2xl flex items-center justify-center text-gray-500">
          <span class="text-sm">Location Map Available on Google Maps</span>
        </div>
      </section>
    </main>

    <footer class="bg-gray-900 text-gray-400 py-12 mt-12">
      <div class="max-w-7xl mx-auto px-6 text-center text-sm">
        <p class="text-white font-bold mb-2">{{ business.name }}</p>
        <p>&copy; {{ new Date().getFullYear() }} All rights reserved.</p>
      </div>
    </footer>
  </UApp>
</template>
