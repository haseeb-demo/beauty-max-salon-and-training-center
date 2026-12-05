<script setup lang="ts">
/**
 * Beauty Max Salon & Training Center - Islamabad
 * Production-ready Nuxt 4 Landing Page
 */

// 1. Data Fetching & Normalization
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || null)

// Helpers
const clean = (val: any) => (typeof val === 'string' ? val.trim() : '')
const hasValue = (val: any) => !!clean(val) && clean(val).toLowerCase() !== 'n/a'
const safeArr = (val: any) => (Array.isArray(val) ? val : [])

// 2. SEO & Metadata
const businessName = computed(() => b.value?.title || 'Beauty Max Salon & Training Center')
const city = computed(() => b.value?.complete_address?.city || 'Islamabad')
const seoTitle = computed(() => `${businessName.value} | ${b.value?.category || 'Beauty Salon'} in ${city.value}`)
const seoDesc = computed(() => {
  const rating = b.value?.review_rating ? `${b.value.review_rating}/5 stars from ${b.value.review_count} reviews. ` : ''
  return `${rating}Professional beauty services and beautician training center in ${city.value}. High-end facials, hair color, and keratin treatments.`
})

useSeoMeta({
  title: seoTitle.value,
  description: seoDesc.value,
  ogTitle: seoTitle.value,
  ogDescription: seoDesc.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle.value,
  twitterDescription: seoDesc.value
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// Mandatory OG Image Declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

// 3. Structured Data (Schema.org)
const structuredData = computed(() => {
  if (!b.value) return []
  return [
    defineLocalBusiness({
      name: businessName.value,
      image: b.value?.thumbnail || undefined,
      telephone: b.value?.phone || undefined,
      url: b.value?.web_site || undefined,
      address: {
        streetAddress: b.value?.complete_address?.street,
        addressLocality: b.value?.complete_address?.city,
        postalCode: b.value?.complete_address?.postal_code,
        addressCountry: b.value?.complete_address?.country
      },
      geo: b.value?.latitude && (b.value?.longitude || b.value?.longtitude) ? {
        latitude: b.value.latitude,
        longitude: b.value.longitude || b.value.longtitude
      } : undefined,
      aggregateRating: b.value?.review_rating ? {
        ratingValue: b.value.review_rating,
        reviewCount: b.value.review_count
      } : undefined
    })
  ]
})
useSchemaOrg(structuredData.value)

// 4. Page Logic & State
definePageMeta({ colorMode: 'light' })

const isMenuOpen = ref(false)
const today = ref<string | null>(null)
const emailRecipient = computed(() => safeArr(b.value?.emails)?.[0] || '')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]

  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

// Navigation
const navLinks = [
  { label: 'About', to: '#about' },
  { label: 'Services', to: '#services' },
  { label: 'Training', to: '#training' },
  { label: 'Reviews', to: '#reviews' },
  { label: 'Contact', to: '#contact' }
]

// Services extraction from Tier 2 data
const services = [
  { name: 'High-end Facials', icon: 'i-lucide-sparkles' },
  { name: 'Hair Color & Streaks', icon: 'i-lucide-scissors' },
  { name: 'Whitening Mani/Pedi', icon: 'i-lucide-hand' },
  { name: 'Keratin Treatments', icon: 'i-lucide-zap' },
  { name: 'Professional Makeup', icon: 'i-lucide-palette' },
  { name: 'Health & Beauty Shop', icon: 'i-lucide-shopping-bag' }
]

// Training details
const trainingFeatures = [
  'Skilled & Supportive Trainers',
  'Practical Hands-on Experience',
  'Professional Learning Environment',
  'Beautician Certification Courses'
]

// Reviews Deduplication
const uniqueReviews = computed(() => {
  const seen = new Set()
  return safeArr(b.value?.user_reviews).filter(r => {
    if (!r?.review_id || seen.has(r.review_id) || !r?.Description) return false
    seen.add(r.review_id)
    return true
  }).slice(0, 6)
})

// Contact Form State
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const submissionStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = reactive({ name: '', email: '', message: '' })

const validateForm = () => {
  let valid = true
  formErrors.name = !form.name.trim() ? 'Name is required' : ''
  formErrors.email = !/^\S+@\S+\.\S+$/.test(form.email) ? 'Valid email required' : ''
  formErrors.message = !form.message.trim() ? 'Message is required' : ''
  if (formErrors.name || formErrors.email || formErrors.message) valid = false
  return valid
}

const handleContactSubmit = () => {
  if (form.website) { // Honeypot check
    submissionStatus.value = 'success'
    return
  }
  
  if (!validateForm()) return

  submissionStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:${emailRecipient.value}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  submissionStatus.value = 'success'
}

// Map Helper
const mapUrl = computed(() => {
  const addr = b.value?.complete_address
  const query = addr ? `${addr.street}, ${addr.city}, ${addr.country}` : b.value?.address
  return `https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_NO_KEY_FALLBACK&q=${encodeURIComponent(query || '')}`
})

const directionsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.value?.address || '')}`
})
</script>

<template>
  <div 
    v-if="b" 
    class="min-h-dvh bg-white text-slate-900 selection:bg-pink-100 selection:text-pink-900"
    style="--brand: #db2777; --brand-dark: #be185d; --brand-soft: #fdf2f8; --brand-ink: #9d174d;"
  >
    <!-- Skip to Content -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-[100] focus:px-4 focus:py-2 focus:bg-white focus:shadow-lg focus:outline-pink-600 focus:rounded-md">
      Skip to content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-slate-100 shadow-xs">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 sm:h-20 flex items-center justify-between" aria-label="Main navigation">
        <div class="flex items-center gap-2">
          <span class="text-xl sm:text-2xl font-bold bg-linear-to-r from-pink-600 to-rose-500 bg-clip-text text-transparent">
            {{ businessName }}
          </span>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" class="text-sm font-medium text-slate-600 hover:text-pink-600 transition-colors">
            {{ link.label }}
          </a>
          <UButton 
            v-if="b.phone"
            :to="`tel:${b.phone}`"
            icon="i-lucide-phone"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-full px-6"
          >
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          class="md:hidden p-2 text-slate-600 focus:outline-pink-600"
          @click="isMenuOpen = !isMenuOpen"
          aria-label="Toggle menu"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <div 
        v-if="isMenuOpen"
        id="mobile-menu"
        class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 py-4 px-4 flex flex-col gap-4 shadow-xl"
      >
        <a 
          v-for="link in navLinks" 
          :key="link.to" 
          :href="link.to" 
          class="text-lg font-medium text-slate-700 py-2 border-b border-slate-50 last:border-0"
          @click="isMenuOpen = false"
        >
          {{ link.label }}
        </a>
        <UButton 
          v-if="b.phone"
          :to="`tel:${b.phone}`"
          icon="i-lucide-phone"
          block
          size="lg"
          class="bg-(--brand) hover:bg-(--brand-dark) text-white rounded-xl mt-2"
        >
          {{ b.phone }}
        </UButton>
      </div>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-24 lg:pb-32 bg-linear-to-b from-pink-50/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-12 lg:gap-16 items-center">
            <div class="text-center lg:text-left space-y-8">
              <div class="inline-flex items-center gap-2 px-3 py-1 bg-pink-100 text-pink-700 rounded-full text-xs font-bold uppercase tracking-wider">
                <span class="flex size-2 rounded-full bg-pink-500 animate-pulse"></span>
                {{ b.category }} & Training Center
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-7xl font-extrabold text-slate-900 leading-tight text-balance">
                Your Professional <span class="text-(--brand-ink)">Beauty Sanctuary</span> in Islamabad
              </h1>
              
              <p class="text-lg sm:text-xl text-slate-600 max-w-2xl mx-auto lg:mx-0 text-pretty">
                Experience world-class beauty treatments and professional training. Open 24/7 in Ghauri Town, providing high-end facials, keratin treatments, and expert makeovers.
              </p>

              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
                <UButton 
                  v-if="b.phone"
                  :to="`tel:${b.phone}`"
                  size="xl"
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white px-10 py-4 rounded-2xl shadow-lg shadow-pink-200 transition-all hover:-translate-y-0.5 active:translate-y-0"
                >
                  Book Appointment
                </UButton>
                <UButton 
                  href="#training"
                  variant="outline"
                  size="xl"
                  class="border-slate-200 text-slate-700 hover:bg-slate-50 px-10 py-4 rounded-2xl transition-all"
                >
                  Explore Courses
                </UButton>
              </div>

              <div v-if="b.review_count" class="flex flex-wrap items-center justify-center lg:justify-start gap-6 pt-4">
                <div class="flex items-center gap-2">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                  </div>
                  <span class="font-bold text-slate-900">{{ b.review_rating }}</span>
                </div>
                <div class="h-4 w-px bg-slate-200"></div>
                <span class="text-slate-500 font-medium">{{ b.review_count }}+ Happy Clients</span>
              </div>
            </div>

            <div class="relative group">
              <div class="absolute inset-0 bg-pink-400/20 blur-3xl rounded-full scale-90 -z-10 group-hover:scale-100 transition-transform duration-700"></div>
              <div class="relative rounded-3xl overflow-hidden shadow-2xl aspect-[4/5] sm:aspect-square bg-slate-100">
                <img 
                  v-if="b.thumbnail"
                  :src="b.thumbnail" 
                  :alt="businessName"
                  class="w-full h-full object-cover transform transition-transform duration-700 group-hover:scale-105"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="(e) => (e.target as HTMLImageElement).style.display = 'none'"
                />
                <div v-else class="w-full h-full flex items-center justify-center bg-linear-to-br from-pink-50 to-white">
                  <UIcon name="i-lucide-image" class="size-20 text-pink-200" />
                </div>
              </div>
              
              <!-- Floating Highlight Badge -->
              <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl border border-pink-50 hidden sm:block animate-bounce-subtle">
                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-full bg-pink-100 flex items-center justify-center text-pink-600">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs font-bold text-slate-400 uppercase tracking-tighter">Available</p>
                    <p class="font-bold text-slate-900">Open 24/7</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="py-12 bg-white border-y border-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-8">
            <div class="text-center space-y-1">
              <div class="text-3xl font-black text-pink-600">4.8</div>
              <div class="text-xs font-bold text-slate-400 uppercase tracking-widest">Global Rating</div>
            </div>
            <div class="text-center space-y-1">
              <div class="text-3xl font-black text-pink-600">24/7</div>
              <div class="text-xs font-bold text-slate-400 uppercase tracking-widest">Expert Care</div>
            </div>
            <div class="text-center space-y-1">
              <div class="text-3xl font-black text-pink-600">100%</div>
              <div class="text-xs font-bold text-slate-400 uppercase tracking-widest">Practical Training</div>
            </div>
            <div class="text-center space-y-1">
              <div class="text-3xl font-black text-pink-600">10+</div>
              <div class="text-xs font-bold text-slate-400 uppercase tracking-widest">Specialized Skills</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="space-y-8">
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900">
                Beyond Just a Salon: A <span class="text-pink-600 underline decoration-pink-200 underline-offset-8">Training Hub</span>
              </h2>
              <div class="space-y-4 text-lg text-slate-600 leading-relaxed">
                <p>
                  Beauty Max Salon & Training Center is one of the premier destinations for quality beauty services and professional education in Islamabad. Our professional team provides expert hair care, high-end facials, and relaxation services in a hygienic and welcoming environment.
                </p>
                <p>
                  We are equally dedicated to empowering the next generation of beauticians. Our training center offers comprehensive, hands-on courses led by skilled trainers who guide students through every step of hair coloring, professional makeup, and advanced salon techniques.
                </p>
              </div>
              
              <!-- Accessibility Features -->
              <div v-if="b.about" class="grid sm:grid-cols-2 gap-4">
                <div v-for="opt in safeArr(b.about[0]?.options).filter(o => o.enabled)" :key="opt.name" class="flex items-center gap-3 p-4 bg-slate-50 rounded-xl">
                  <UIcon name="i-lucide-check-circle" class="text-pink-600 size-5 shrink-0" />
                  <span class="text-sm font-medium text-slate-700">{{ opt.name }}</span>
                </div>
              </div>
            </div>
            <div class="grid grid-cols-2 gap-4">
              <div class="space-y-4">
                <div class="bg-pink-600 rounded-3xl aspect-[4/5] flex items-center justify-center p-8 text-white">
                  <div class="text-center">
                    <UIcon name="i-lucide-heart" class="size-12 mb-4 mx-auto opacity-50" />
                    <p class="text-lg font-bold">Hygiene & Comfort First</p>
                  </div>
                </div>
                <div class="bg-slate-100 rounded-3xl aspect-square"></div>
              </div>
              <div class="space-y-4 pt-8">
                <div class="bg-slate-900 rounded-3xl aspect-square flex items-center justify-center p-8 text-white">
                  <div class="text-center">
                    <p class="text-3xl font-black mb-2">24/7</p>
                    <p class="text-xs uppercase tracking-widest opacity-60">Service Hours</p>
                  </div>
                </div>
                <div class="bg-pink-100 rounded-3xl aspect-[4/5]"></div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900">Premium Beauty Services</h2>
            <p class="text-lg text-slate-600">
              From trendy hair makeovers to relaxing specialized massage, we offer a complete range of services tailored to your needs.
            </p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="service in services" 
              :key="service.name"
              class="group p-8 bg-white rounded-3xl border border-slate-100 shadow-sm hover:shadow-xl hover:border-pink-200 transition-all duration-300 hover:-translate-y-1"
            >
              <div class="size-14 rounded-2xl bg-pink-50 flex items-center justify-center text-pink-600 mb-6 group-hover:bg-pink-600 group-hover:text-white transition-colors duration-300">
                <UIcon :name="service.icon" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ service.name }}</h3>
              <p class="text-slate-500 text-sm leading-relaxed">
                Expertly delivered by our professional staff using high-quality products for lasting results.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Training Section -->
      <section id="training" class="py-24 bg-slate-900 text-white scroll-mt-24 relative overflow-hidden">
        <div class="absolute top-0 right-0 w-1/3 h-full bg-pink-600/10 skew-x-12 translate-x-1/2"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1">
              <div class="relative rounded-3xl overflow-hidden border-8 border-slate-800 shadow-2xl aspect-video sm:aspect-[4/3]">
                <div class="absolute inset-0 bg-linear-to-t from-slate-900/80 to-transparent flex flex-col justify-end p-8">
                  <p class="text-2xl font-bold italic mb-2">"Trainers are very skilled and supportive..."</p>
                  <p class="text-pink-400 font-medium">— Recent Student Feedback</p>
                </div>
              </div>
            </div>
            <div class="order-1 lg:order-2 space-y-8">
              <div class="inline-block px-4 py-1.5 bg-pink-600 rounded-full text-xs font-bold uppercase tracking-wider">Education Center</div>
              <h2 class="text-3xl sm:text-4xl lg:text-5xl font-bold leading-tight">Master Your <span class="text-pink-500">Beauty Career</span></h2>
              <p class="text-lg text-slate-400">
                Our Beautician Training Course is designed for those seeking professional skills. Learn hair coloring, streaking, and facial techniques through practical, real-world experience.
              </p>
              
              <ul class="space-y-4">
                <li v-for="item in trainingFeatures" :key="item" class="flex items-center gap-4">
                  <div class="size-6 rounded-full bg-pink-600 flex items-center justify-center">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="font-medium text-slate-200">{{ item }}</span>
                </li>
              </ul>

              <div class="pt-4">
                <UButton 
                  v-if="b.phone"
                  :to="`tel:${b.phone}`"
                  size="xl"
                  class="bg-white text-slate-900 hover:bg-slate-100 px-10 py-4 rounded-2xl font-bold"
                >
                  Enroll Today
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 scroll-mt-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end gap-8 mb-16">
            <div class="space-y-4 max-w-xl text-center md:text-left">
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900">What Our Clients Say</h2>
              <p class="text-lg text-slate-600">Don't just take our word for it. Explore honest feedback from our valued clients and students.</p>
            </div>
            <div class="flex items-center gap-4 bg-slate-50 p-6 rounded-2xl border border-slate-100">
              <div class="text-center px-4 border-r border-slate-200">
                <p class="text-3xl font-black text-slate-900">{{ b.review_rating }}</p>
                <div class="flex text-amber-400 justify-center">
                  <UIcon name="i-lucide-star" class="size-3 fill-current" />
                </div>
              </div>
              <div class="px-4">
                <p class="font-bold text-slate-900">{{ b.review_count }}+ Reviews</p>
                <p class="text-sm text-slate-500">Verified Client Feedback</p>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="review in uniqueReviews" 
              :key="review.review_id"
              class="p-8 bg-white rounded-3xl border border-slate-100 shadow-sm flex flex-col h-full hover:shadow-md transition-shadow"
            >
              <div class="flex items-center gap-4 mb-6">
                <UAvatar 
                  :src="review.ProfilePicture" 
                  :alt="review.Name"
                  size="lg"
                  class="ring-2 ring-pink-50"
                />
                <div>
                  <p class="font-bold text-slate-900">{{ review.Name }}</p>
                  <p class="text-xs text-slate-400 font-medium">{{ review.When }}</p>
                </div>
              </div>
              <div class="flex text-amber-400 mb-4">
                <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <blockquote class="text-slate-600 text-sm leading-relaxed italic flex-grow">
                "{{ review.Description }}"
              </blockquote>
              <div class="mt-6 pt-6 border-t border-slate-50">
                <div class="flex items-center gap-2 text-pink-600 text-xs font-bold uppercase tracking-tighter">
                  <UIcon name="i-lucide-check-badge" class="size-4" />
                  Verified on Google
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16 space-y-4">
            <h2 class="text-3xl font-bold text-slate-900">Common Questions</h2>
            <p class="text-slate-600">Everything you need to know about Beauty Max.</p>
          </div>
          
          <div class="space-y-4">
            <details class="group bg-white rounded-2xl border border-slate-100 shadow-sm p-2 transition-all">
              <summary class="list-none flex items-center justify-between p-4 cursor-pointer font-bold text-slate-900">
                <span>What are your opening hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-4 pb-4 text-slate-600">
                We are open 24 hours a day, 7 days a week, ensuring you can get the care you need at any time that suits you.
              </div>
            </details>
            
            <details class="group bg-white rounded-2xl border border-slate-100 shadow-sm p-2 transition-all">
              <summary class="list-none flex items-center justify-between p-4 cursor-pointer font-bold text-slate-900">
                <span>Do you offer professional training courses?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-4 pb-4 text-slate-600">
                Yes, we have a specialized Training Center offering hands-on beautician courses covering makeup, hair styling, hair coloring, and skincare.
              </div>
            </details>

            <details class="group bg-white rounded-2xl border border-slate-100 shadow-sm p-2 transition-all">
              <summary class="list-none flex items-center justify-between p-4 cursor-pointer font-bold text-slate-900">
                <span>Where are you located in Islamabad?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-4 pb-4 text-slate-600">
                We are located in Ghauri Town, Phase 4A. You can find us easily via our address at House 483, Phase 4A Street.
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact & Location Section -->
      <section id="contact" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <div class="space-y-12">
              <div class="space-y-4">
                <h2 class="text-3xl sm:text-4xl font-bold text-slate-900">Visit Our Studio</h2>
                <p class="text-lg text-slate-600">Our team is ready to welcome you. Contact us via phone for appointments or visit our location in Ghauri Town.</p>
              </div>

              <div class="space-y-6">
                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-2xl bg-pink-50 flex items-center justify-center text-pink-600 shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-400 uppercase tracking-widest mb-1">Phone</p>
                    <a :href="`tel:${b.phone}`" class="text-xl font-bold text-slate-900 hover:text-pink-600 transition-colors">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-2xl bg-pink-50 flex items-center justify-center text-pink-600 shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-400 uppercase tracking-widest mb-1">Address</p>
                    <p class="text-lg font-medium text-slate-900 leading-relaxed">{{ b.address }}</p>
                    <UButton 
                      :href="directionsUrl"
                      target="_blank"
                      variant="link"
                      icon="i-lucide-navigation"
                      class="px-0 text-pink-600 font-bold mt-2"
                    >
                      Get Directions
                    </UButton>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-2xl bg-pink-50 flex items-center justify-center text-pink-600 shrink-0">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-400 uppercase tracking-widest mb-1">Opening Hours</p>
                    <p class="text-lg font-medium text-slate-900">Open 24/7</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Map Iframe -->
            <div class="rounded-3xl overflow-hidden shadow-xl border border-slate-100 aspect-square lg:aspect-auto min-h-[400px] bg-slate-50 relative group">
              <iframe
                title="Location Map"
                class="absolute inset-0 w-full h-full grayscale opacity-80 group-hover:grayscale-0 group-hover:opacity-100 transition-all duration-700"
                frameborder="0"
                style="border:0"
                :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_REAL_KEY&q=${encodeURIComponent(b.address || 'Islamabad, Pakistan')}`"
                allowfullscreen
                loading="lazy"
              ></iframe>
              <!-- Static Overlay for safety -->
              <div class="absolute inset-0 pointer-events-none border-[12px] border-white/30 rounded-3xl"></div>
            </div>
          </div>
          
          <!-- Contact Form (if email exists) -->
          <div v-if="emailRecipient" class="mt-24 p-8 sm:p-12 bg-slate-900 rounded-[3rem] text-white">
            <div class="max-w-2xl mx-auto space-y-12">
              <div class="text-center space-y-4">
                <h3 class="text-3xl font-bold">Send an Enquiry</h3>
                <p class="text-slate-400">Fill in the form below and we'll prepare an email for you.</p>
              </div>

              <form @submit.prevent="handleContactSubmit" class="grid sm:grid-cols-2 gap-6">
                <!-- Honeypot -->
                <input v-model="form.website" type="text" name="website" class="hidden" tabindex="-1" autocomplete="off" aria-hidden="true" />

                <div class="space-y-2">
                  <label for="name" class="block text-sm font-bold uppercase tracking-widest text-slate-400">Name</label>
                  <input 
                    id="name"
                    v-model="form.name"
                    type="text"
                    required
                    maxlength="100"
                    placeholder="Enter your name"
                    class="w-full bg-slate-800 border-0 rounded-xl px-4 py-3 focus:ring-2 focus:ring-pink-500 transition-all"
                  />
                  <p v-if="formErrors.name" class="text-rose-400 text-xs mt-1" role="alert">{{ formErrors.name }}</p>
                </div>

                <div class="space-y-2">
                  <label for="email" class="block text-sm font-bold uppercase tracking-widest text-slate-400">Email</label>
                  <input 
                    id="email"
                    v-model="form.email"
                    type="email"
                    required
                    maxlength="254"
                    placeholder="Enter your email"
                    class="w-full bg-slate-800 border-0 rounded-xl px-4 py-3 focus:ring-2 focus:ring-pink-500 transition-all"
                  />
                  <p v-if="formErrors.email" class="text-rose-400 text-xs mt-1" role="alert">{{ formErrors.email }}</p>
                </div>

                <div class="sm:col-span-2 space-y-2">
                  <label for="phone" class="block text-sm font-bold uppercase tracking-widest text-slate-400">Phone (Optional)</label>
                  <input 
                    id="phone"
                    v-model="form.phone"
                    type="tel"
                    maxlength="30"
                    placeholder="+92 000 0000000"
                    class="w-full bg-slate-800 border-0 rounded-xl px-4 py-3 focus:ring-2 focus:ring-pink-500 transition-all"
                  />
                </div>

                <div class="sm:col-span-2 space-y-2">
                  <label for="message" class="block text-sm font-bold uppercase tracking-widest text-slate-400">Message</label>
                  <textarea 
                    id="message"
                    v-model="form.message"
                    required
                    rows="4"
                    maxlength="2000"
                    placeholder="How can we help you?"
                    class="w-full bg-slate-800 border-0 rounded-xl px-4 py-3 focus:ring-2 focus:ring-pink-500 transition-all resize-none"
                  ></textarea>
                  <p v-if="formErrors.message" class="text-rose-400 text-xs mt-1" role="alert">{{ formErrors.message }}</p>
                </div>

                <div class="sm:col-span-2 pt-4">
                  <UButton 
                    type="submit"
                    block
                    size="xl"
                    :loading="submissionStatus === 'sending'"
                    class="bg-pink-600 hover:bg-pink-700 text-white font-bold py-4 rounded-2xl transition-all"
                  >
                    Open Email Application
                  </UButton>
                  <p class="text-center text-xs text-slate-500 mt-4">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

                <!-- Success Message -->
                <div v-if="submissionStatus === 'success'" class="sm:col-span-2 p-4 bg-green-500/10 border border-green-500/20 rounded-xl text-center" aria-live="polite">
                  <p class="text-green-400 font-bold">Message Drafted!</p>
                  <p class="text-sm text-green-500/80 mt-1">Your email app should have opened. If not, contact us directly at {{ emailRecipient }}.</p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-50 pt-20 pb-28 md:pb-12 border-t border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="space-y-6">
            <span class="text-2xl font-bold bg-linear-to-r from-pink-600 to-rose-500 bg-clip-text text-transparent">
              {{ businessName }}
            </span>
            <p class="text-slate-500 text-sm leading-relaxed">
              Professional beauty salon and beautician training center in Islamabad. Committed to excellence and empowerment in the beauty industry.
            </p>
          </div>

          <div>
            <h4 class="font-bold text-slate-900 mb-6 uppercase tracking-widest text-xs">Quick Links</h4>
            <ul class="space-y-3">
              <li v-for="link in navLinks" :key="link.to">
                <a :href="link.to" class="text-sm text-slate-600 hover:text-pink-600 transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-slate-900 mb-6 uppercase tracking-widest text-xs">Visit Us</h4>
            <p class="text-sm text-slate-600 leading-relaxed">
              {{ b.address }}
            </p>
            <p class="text-sm font-bold text-slate-900 mt-4">Open 24/7</p>
          </div>

          <div>
            <h4 class="font-bold text-slate-900 mb-6 uppercase tracking-widest text-xs">Get in Touch</h4>
            <a :href="`tel:${b.phone}`" class="block text-lg font-bold text-slate-900 hover:text-pink-600 transition-colors mb-2">{{ b.phone }}</a>
            <UButton 
              :href="directionsUrl"
              target="_blank"
              icon="i-lucide-map"
              class="bg-white text-slate-900 border-slate-200 hover:bg-slate-50 rounded-lg px-4"
            >
              Directions
            </UButton>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-200 flex flex-col md:flex-row justify-between items-center gap-4">
          <p class="text-slate-400 text-xs">
            © {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.
          </p>
          <div class="flex items-center gap-4">
            <span class="text-[10px] text-slate-300 uppercase tracking-widest font-bold">Licensed Stand-in Credits: Google Business</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full z-50 px-4 pb-[calc(1rem+env(safe-area-inset-bottom))] pointer-events-none">
      <div class="max-w-md mx-auto flex gap-3 pointer-events-auto">
        <UButton 
          v-if="b.phone"
          :to="`tel:${b.phone}`"
          size="xl"
          icon="i-lucide-phone"
          class="flex-1 bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-2xl shadow-2xl h-14"
        >
          Call
        </UButton>
        <UButton 
          :href="directionsUrl"
          target="_blank"
          size="xl"
          icon="i-lucide-navigation"
          class="flex-1 bg-slate-900 hover:bg-black text-white font-bold rounded-2xl shadow-2xl h-14"
        >
          Map
        </UButton>
      </div>
    </div>
  </div>

  <!-- Loading State -->
  <div v-else class="min-h-dvh flex items-center justify-center bg-slate-50">
    <div class="flex flex-col items-center gap-4">
      <div class="size-12 rounded-full border-4 border-pink-100 border-t-pink-600 animate-spin"></div>
      <p class="text-slate-400 font-medium animate-pulse">Loading experience...</p>
    </div>
  </div>
</template>

<style>
@keyframes bounce-subtle {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}
.animate-bounce-subtle {
  animation: bounce-subtle 4s ease-in-out infinite;
}
</style>
