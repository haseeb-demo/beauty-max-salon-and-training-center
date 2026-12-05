<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { defineOgImage, useSeoMeta, useHead, useSchemaOrg, defineLocalBusiness, useFetch } from '#imports'

definePageMeta({ colorMode: 'light' })

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// Normalization Helpers
const clean = (val: unknown) => (typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : '')
const safeArr = <T>(val: unknown): T[] => (Array.isArray(val) ? val as T[] : [])
const safeNum = (val: unknown) => (typeof val === 'number' ? val : null)

const businessName = computed(() => b.value?.title || 'Beauty Max')
const city = computed(() => clean(b.value?.complete_address?.city) || 'Islamabad')
const businessCategory = computed(() => b.value?.category || 'Beauty Salon')

useSeoMeta({
  title: `${businessName.value} | ${businessCategory.value} in ${city.value}`,
  description: `Experience professional beauty services and training at ${businessName.value} in ${city.value}. We offer facials, hair care, and professional beautician training courses.`,
  ogTitle: `${businessName.value} | ${businessCategory.value} in ${city.value}`,
  ogDescription: `Professional salon and training center in ${city.value}. Expert hair, skin, and beauty training services.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessName.value}`,
  twitterDescription: `Expert beauty services and training in ${city.value}.`
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      addressLocality: city.value,
      addressCountry: 'PK'
    },
    telephone: b.value?.phone || '',
    priceRange: '$$'
  })
])

// State
const mobileMenuOpen = ref(false)
const contactForm = ref({ name: '', email: '', phone: '', message: '' })
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

// Logic
const reviews = computed(() => safeArr(b.value?.user_reviews))
const categories = computed(() => safeArr(b.value?.categories))
const phone = computed(() => b.value?.phone)

const submitForm = () => {
  if (!contactForm.value.name || !contactForm.value.email || !contactForm.value.message) return
  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${contactForm.value.name} via website`)
  const body = encodeURIComponent(`Name: ${contactForm.value.name}\nEmail: ${contactForm.value.email}\nPhone: ${contactForm.value.phone}\n\nMessage:\n${contactForm.value.message}`)
  
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@example.com'}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900" style="--brand: #e11d48; --brand-dark: #be123c; --brand-soft: #fff1f2; --brand-ink: #9f1239;">
    
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-xs border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
        <a href="#hero" class="text-xl font-bold text-slate-900">{{ businessName }}</a>
        <div class="hidden md:flex items-center gap-6 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#services" class="hover:text-(--brand)">Services</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="px-4 py-2 bg-(--brand) text-white rounded-full hover:bg-(--brand-dark)">Contact Us</a>
        </div>
        <button class="md:hidden" @click="mobileMenuOpen = !mobileMenuOpen" aria-label="Menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <main>
      <section id="hero" class="relative py-20 px-4 sm:px-6 text-center">
        <h1 class="text-5xl md:text-7xl font-extrabold mb-6 tracking-tight">{{ businessName }}</h1>
        <p class="text-xl text-slate-600 mb-8 max-w-2xl mx-auto">Premium beauty salon and professional training center in {{ city }}.</p>
        <div class="flex gap-4 justify-center">
          <a href="#contact" class="px-8 py-3 bg-(--brand) text-white rounded-full text-lg font-semibold hover:bg-(--brand-dark)">Book Now</a>
          <a :href="`tel:${phone}`" class="px-8 py-3 bg-slate-100 rounded-full text-lg font-semibold hover:bg-slate-200">Call {{ phone }}</a>
        </div>
      </section>

      <section id="about" class="py-20 max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-12 items-center">
        <div>
          <h2 class="text-3xl font-bold mb-6">Expert Beauty & Training</h2>
          <p class="text-slate-600 leading-relaxed">
            At {{ businessName }}, we combine luxury salon services with professional beautician training. Our expert staff provides high-end facials, hair treatments, and specialized care in a professional, hygienic environment.
          </p>
        </div>
        <div class="bg-(--brand-soft) p-8 rounded-2xl">
          <h3 class="font-bold mb-4">Core Services</h3>
          <ul class="grid grid-cols-2 gap-4">
            <li v-for="cat in categories.slice(0, 6)" :key="cat" class="text-sm flex items-center gap-2">
              <UIcon name="i-lucide-check" class="text-(--brand)" /> {{ cat }}
            </li>
          </ul>
        </div>
      </section>

      <section id="reviews" class="py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-12 text-center">Selected Reviews ({{ b?.review_count || 0 }})</h2>
          <div class="grid md:grid-cols-3 gap-6">
            <div v-for="review in reviews.slice(0, 6)" :key="review.review_id" class="bg-white p-6 rounded-xl shadow-sm border border-slate-100">
              <div class="flex items-center gap-3 mb-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <p class="font-bold">{{ review.Name }}</p>
                  <p class="text-sm text-slate-500">{{ review.When }}</p>
                </div>
              </div>
              <p class="text-slate-600 text-sm italic">"{{ review.text_original?.substring(0, 150) }}..."</p>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Get in touch</h2>
            <p class="mb-8 text-slate-600">Have questions about our training or need to book an appointment? We're here to help.</p>
            <div class="space-y-4">
              <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" /> {{ phone }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" /> {{ b?.address }}</p>
            </div>
          </div>
          <form @submit.prevent="submitForm" class="bg-white p-8 rounded-2xl border border-slate-100 shadow-sm">
            <div class="grid gap-4">
              <input v-model="contactForm.name" placeholder="Name" required class="w-full p-3 border rounded-lg" />
              <input v-model="contactForm.email" type="email" placeholder="Email" required class="w-full p-3 border rounded-lg" />
              <textarea v-model="contactForm.message" placeholder="Message" required class="w-full p-3 border rounded-lg h-32"></textarea>
              <button type="submit" class="w-full p-3 bg-(--brand) text-white rounded-lg hover:bg-(--brand-dark)">Send via Email</button>
            </div>
            <p class="text-xs text-slate-400 mt-4">This form opens your email app with your message ready to send.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-10 text-center text-slate-500 text-sm border-t border-slate-100">
      &copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.
    </footer>

    <div v-if="mobileMenuOpen" class="fixed inset-0 z-50 bg-white p-4">
      <div class="flex justify-end mb-8">
        <button @click="mobileMenuOpen = false" class="p-2"><UIcon name="i-lucide-x" class="size-6" /></button>
      </div>
      <div class="flex flex-col gap-6 text-xl items-center font-semibold">
        <a href="#about" @click="mobileMenuOpen = false">About</a>
        <a href="#services" @click="mobileMenuOpen = false">Services</a>
        <a href="#reviews" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#contact" @click="mobileMenuOpen = false">Contact</a>
      </div>
    </div>

    <div class="md:hidden fixed bottom-0 w-full bg-white p-4 border-t flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <a :href="`tel:${phone}`" class="flex-1 flex items-center justify-center gap-2 p-3 bg-slate-900 text-white rounded-lg font-bold"><UIcon name="i-lucide-phone" /> Call</a>
      <a href="#contact" class="flex-1 flex items-center justify-center gap-2 p-3 bg-(--brand) text-white rounded-lg font-bold"><UIcon name="i-lucide-calendar" /> Book</a>
    </div>
  </div>
</template>

<style>
  html { scroll-behavior: smooth; }
  body { margin: 0; font-family: ui-sans-serif, system-ui, sans-serif; }
</style>
