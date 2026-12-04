<script setup lang="ts">
/**
 * Business Data Source of Truth
 */
const business = {
  title: "Beauty Max salon and training center",
  category: "Beauty salon",
  categories: [
    "Beauty salon",
    "Beautician",
    "Beauty product supplier",
    "Ear piercing service",
    "Hair extension technician",
    "Health and beauty shop",
    "Laser hair removal service",
    "Training center"
  ],
  address: "20a, house 483,phase, Beauty Max salon and training center, 4a Street, Phase Phase 4A Ghauri Town, Islamabad, 44000, Pakistan",
  complete_address: {
    borough: "Phase Phase 4A Ghauri Town",
    street: "20a, house 483,phase, 4a Street",
    city: "Islamabad",
    postal_code: "44000",
    state: "",
    country: "PK"
  },
  phone: "+92 310 0851340",
  review_count: 128,
  review_rating: 4.8,
  reviews_per_rating: {
    "1": 5,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 123
  },
  latitude: 33.6176256,
  longitude: 73.1341942,
  timezone: "Asia/Karachi",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLevNHpeHDN5whIS-B_6h8Pfzky3IULuJoYB2onuoM8jUEwpxa8PCTU7RxCBq4onb5DYFJJOp3kcYd0hXRJGiNwaNht8yM41DaC1w5BNJ9fbsza6seWtikj46hCRZW-UFkj-G2CHPeoOT-qc=w1200-k-no",
  open_hours: {
    "Monday": ["Open 24 hours"],
    "Tuesday": ["Open 24 hours"],
    "Wednesday": ["Open 24 hours"],
    "Thursday": ["Open 24 hours"],
    "Friday": ["Open 24 hours"],
    "Saturday": ["Open 24 hours"],
    "Sunday": ["Open 24 hours"]
  },
  about: [
    {
      name: "Accessibility",
      options: [
        { name: "Assistive hearing loop", enabled: true },
        { name: "Wheelchair accessible restroom", enabled: true },
        { name: "Wheelchair accessible seating", enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "Laibahasnain",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKNJdyRyxJRcaDXZJ724dR9EB02FyWCPR6mK0tdGkMHTZOTIA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had a wonderful experience at Beauty Max Salon & Training Center. The salon offers high-end facials, trendy hair colours and streaks, specialized whitening manicure and pedicure with relaxing massage, professional hair makeovers, and keratin treatments. The environment is hygienic and relaxing, and the staff is professional and friendly. Highly recommended for quality beauty services!",
      published_at: "2026-10-18T10:48:11.630428Z"
    },
    {
      Name: "Zahra Mehak",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIABZVq4zvrMylTTdobZGTHYnfObvvmROaSH2Kl5w7aOt3hDA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Beauty Max Salon & Training Center is one of the best beauty salons and training centers in Islamabad. The staff is very professional, friendly and cooperative, and the services are excellent. The salon is clean, comfortable and well-maintained, and the quality of work is truly impressive. Their beauty services and professional training are both highly recommended.",
      published_at: "2026-08-18T11:42:19.992522Z"
    },
    {
      Name: "Lycawaler Walter",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKqYTRPCzWHqAEe8MZbrbJcMLq0Q8g1nGX0e4itq9n-Vk87kA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I am taking training from Beauty Max Salon & Training Center. Trainers are very skilled and supportive. I am learning a lot about hair colour, streaking and facials. Very professional environment. Highly recommended.",
      published_at: "2026-11-11T13:50:24.872612Z"
    },
    {
      Name: "Mustafa Awan",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKbTjjnkLzaApukYhrKU00rmfOvSdELgonhJJr9deM4Nprt0Q=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had a great experience at Beauty Max Salon & Training Center, Ghauri Town, Islamabad. The Beautician Training Course was very informative and practical. The trainer explained everything clearly and guided us patiently. Highly recommended for anyone who wants to learn professional beauty skills",
      published_at: "2026-09-08T10:55:36.088218Z"
    }
  ]
}

definePageMeta({ colorMode: 'light' })

/**
 * Derived & Computed Logic
 */
const currentDay = ref<string | null>(null)
onMounted(() => {
  try {
    currentDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: business.timezone }).format(new Date())
  } catch (e) {
    currentDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  }
})

const isMobileMenuOpen = ref(false)
const toggleMobileMenu = () => { isMobileMenuOpen.value = !isMobileMenuOpen.value }

const telLink = computed(() => `tel:${business.phone.replace(/[^0-9+]/g, '')}`)
const directionsLink = computed(() => `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`)

const displayAddress = computed(() => {
  const { street, city, borough } = business.complete_address
  return [street, borough, city].filter(Boolean).join(', ').replace(/\|/g, '').trim()
})

const weekdayOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
const hoursList = computed(() => {
  return weekdayOrder.map(day => ({
    day,
    hours: (business.open_hours as any)[day]?.join(', ') || 'Closed'
  }))
})

const ratingDistribution = computed(() => {
  const total = business.review_count || 1
  return [5, 4, 3, 2, 1].map(star => ({
    star,
    count: Number((business.reviews_per_rating as any)[star.toString()] || 0),
    percentage: (Number((business.reviews_per_rating as any)[star.toString()] || 0) / total) * 100
  }))
})

const formatDate = (dateStr: string) => {
  return new Intl.DateTimeFormat('en-US', { month: 'long', year: 'numeric' }).format(new Date(dateStr))
}

const brandStyles = {
  '--brand': '#e11d48', // rose-600
  '--brand-dark': '#be123c', // rose-700
  '--brand-soft': '#fff1f2', // rose-50
  '--brand-ink': '#881337', // rose-900
}

/**
 * SEO & OG Images
 */
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `Experience professional beauty services and certified training at ${business.title}. High-end facials, keratin treatments, and expert courses in Ghauri Town, Islamabad.`,
  ogTitle: `${business.title} | ${business.category} in Islamabad`,
  ogDescription: `Professional beauty services and certified training in Ghauri Town. Highly rated ${business.category} offering facials, hair makeovers, and beautician courses.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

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

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country,
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude,
    },
    telephone: business.phone,
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count,
    }
  })
])
</script>

<template>
  <div :style="brandStyles" class="min-h-dvh bg-white font-sans text-gray-900 antialiased">
    <!-- Accessibility Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-md focus:bg-white focus:px-4 focus:py-2 focus:shadow-lg focus:ring-2 focus:ring-(--brand) focus:outline-hidden">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 border-b border-gray-100 bg-white/90 backdrop-blur-md">
      <div class="mx-auto flex h-16 max-w-7xl items-center justify-between px-4 sm:px-6">
        <div class="flex items-center gap-2">
          <span class="text-xl font-serif font-bold tracking-tight text-gray-900">{{ business.title }}</span>
        </div>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex md:items-center md:gap-8">
          <a href="#about" class="text-sm font-medium text-gray-600 hover:text-(--brand)">About</a>
          <a href="#services" class="text-sm font-medium text-gray-600 hover:text-(--brand)">Services & Training</a>
          <a href="#reviews" class="text-sm font-medium text-gray-600 hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="text-sm font-medium text-gray-600 hover:text-(--brand)">Contact</a>
          <a :href="telLink" class="inline-flex items-center justify-center rounded-full bg-(--brand) px-5 py-2 text-sm font-semibold text-white shadow-sm transition-colors hover:bg-(--brand-dark) focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2 focus-visible:outline-hidden">
            Call Now
          </a>
        </nav>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="toggleMobileMenu"
          class="inline-flex items-center justify-center rounded-md p-2 text-gray-500 hover:bg-gray-100 focus:outline-hidden md:hidden"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
        >
          <span class="sr-only">Open main menu</span>
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 translate-y-1"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 translate-y-1"
      >
        <div v-if="isMobileMenuOpen" id="mobile-menu" class="absolute inset-x-0 top-16 border-b border-gray-100 bg-white p-4 shadow-xl md:hidden">
          <div class="flex flex-col gap-4">
            <a href="#about" @click="isMobileMenuOpen = false" class="block rounded-lg px-3 py-2 text-base font-medium text-gray-700 hover:bg-gray-50">About</a>
            <a href="#services" @click="isMobileMenuOpen = false" class="block rounded-lg px-3 py-2 text-base font-medium text-gray-700 hover:bg-gray-50">Services & Training</a>
            <a href="#reviews" @click="isMobileMenuOpen = false" class="block rounded-lg px-3 py-2 text-base font-medium text-gray-700 hover:bg-gray-50">Reviews</a>
            <a href="#contact" @click="isMobileMenuOpen = false" class="block rounded-lg px-3 py-2 text-base font-medium text-gray-700 hover:bg-gray-50">Contact</a>
            <a :href="telLink" class="mt-2 flex w-full items-center justify-center rounded-lg bg-(--brand) py-3 text-base font-semibold text-white shadow-sm hover:bg-(--brand-dark)">
              Call Now
            </a>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-gray-50 py-16 sm:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6">
          <div class="lg:grid lg:grid-cols-12 lg:items-center lg:gap-12">
            <div class="lg:col-span-7">
              <UBadge color="neutral" variant="soft" class="mb-4">{{ business.category }}</UBadge>
              <h1 class="text-pretty font-serif text-4xl font-bold tracking-tight text-gray-900 sm:text-6xl">
                {{ business.title }}
              </h1>
              <p class="mt-6 text-pretty text-lg leading-8 text-gray-600 sm:text-xl">
                Premier beauty services and professional certified training in Ghauri Town, Islamabad. Expert care for your hair, skin, and career.
              </p>
              
              <div class="mt-8 flex items-center gap-4">
                <div class="flex items-center text-(--brand-ink)">
                  <UIcon name="i-lucide-star" class="size-5 fill-current" />
                  <span class="ml-1.5 text-lg font-bold">{{ business.review_rating }}</span>
                </div>
                <span class="text-gray-400">|</span>
                <span class="text-gray-600">{{ business.review_count }} Reviews on Google</span>
              </div>

              <div class="mt-10 flex flex-wrap gap-4">
                <a :href="telLink" class="inline-flex h-12 items-center justify-center rounded-full bg-(--brand) px-8 text-base font-semibold text-white shadow-sm transition-transform hover:scale-105 hover:bg-(--brand-dark) focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2 focus-visible:outline-hidden motion-reduce:transition-none">
                  Book a Consultation
                </a>
                <a :href="directionsLink" target="_blank" rel="noopener noreferrer" class="inline-flex h-12 items-center justify-center rounded-full border border-gray-300 bg-white px-8 text-base font-semibold text-gray-700 shadow-xs transition-colors hover:bg-gray-50 focus-visible:ring-2 focus-visible:ring-gray-400 focus-visible:ring-offset-2 focus-visible:outline-hidden">
                  Get Directions
                </a>
              </div>
            </div>
            
            <div class="mt-12 lg:col-span-5 lg:mt-0">
              <div class="relative aspect-[4/5] overflow-hidden rounded-2xl bg-gray-200 shadow-2xl">
                <img 
                  :src="business.thumbnail" 
                  :alt="business.title"
                  class="size-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  width="408"
                  height="725"
                  @error="(e: any) => e.target.parentElement.style.display = 'none'"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <div class="border-y border-gray-100 bg-white py-6">
        <div class="mx-auto max-w-7xl px-4 sm:px-6">
          <div class="grid grid-cols-2 gap-4 md:grid-cols-4">
            <div class="flex flex-col items-center border-r border-gray-100 last:border-0">
              <span class="text-xs font-bold uppercase tracking-widest text-gray-400">Open Hours</span>
              <span class="mt-1 text-sm font-semibold text-gray-900" v-if="currentDay">Open 24 Hours</span>
              <span class="mt-1 text-sm font-semibold text-gray-900" v-else>Daily 24/7</span>
            </div>
            <div class="flex flex-col items-center border-r border-gray-100 last:border-0">
              <span class="text-xs font-bold uppercase tracking-widest text-gray-400">Location</span>
              <span class="mt-1 text-sm font-semibold text-gray-900">{{ business.complete_address.city }}</span>
            </div>
            <div class="flex flex-col items-center border-r border-gray-100 last:border-0">
              <span class="text-xs font-bold uppercase tracking-widest text-gray-400">Category</span>
              <span class="mt-1 text-sm font-semibold text-gray-900">{{ business.category }}</span>
            </div>
            <div class="flex flex-col items-center border-r border-gray-100 last:border-0">
              <span class="text-xs font-bold uppercase tracking-widest text-gray-400">Rating</span>
              <span class="mt-1 text-sm font-semibold text-gray-900">{{ business.review_rating }} / 5.0</span>
            </div>
          </div>
        </div>
      </div>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-20 sm:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6">
          <div class="grid gap-12 lg:grid-cols-2 lg:items-center">
            <div>
              <h2 class="font-serif text-3xl font-bold text-gray-900 sm:text-4xl">Excellence in Beauty & Professional Training</h2>
              <p class="mt-6 text-lg leading-relaxed text-gray-600">
                Beauty Max Salon & Training Center is one of the most respected beauty destinations in Islamabad. We provide a hygienic, relaxing environment where professional staff deliver exceptional services ranging from high-end facials and trendy hair styling to specialized nail care and keratin treatments.
              </p>
              <p class="mt-4 text-lg leading-relaxed text-gray-600">
                Beyond our salon services, we are dedicated to building future careers in the beauty industry. Our Beautician Training Courses are highly practical, patient, and comprehensive, guided by skilled trainers with real-world experience.
              </p>
              
              <div class="mt-10 grid grid-cols-1 gap-6 sm:grid-cols-2">
                <div v-for="group in business.about" :key="group.name" class="rounded-xl bg-(--brand-soft) p-6">
                  <h3 class="font-bold text-(--brand-ink)">{{ group.name }}</h3>
                  <ul class="mt-4 space-y-3">
                    <li v-for="opt in group.options.filter(o => o.enabled)" :key="opt.name" class="flex items-start gap-3 text-sm text-gray-700">
                      <UIcon name="i-lucide-check-circle-2" class="mt-0.5 size-4 shrink-0 text-(--brand)" />
                      {{ opt.name }}
                    </li>
                  </ul>
                </div>
              </div>
            </div>
            <div class="relative">
              <div class="relative z-10 overflow-hidden rounded-2xl shadow-xl">
                <img 
                  :src="business.thumbnail" 
                  alt="Training environment at Beauty Max"
                  class="aspect-square w-full object-cover"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                  width="408"
                  height="725"
                />
              </div>
              <div class="absolute -top-6 -right-6 -z-10 size-64 rounded-full bg-(--brand-soft)/50 blur-3xl"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="scroll-mt-24 bg-gray-50 py-20 sm:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6">
          <div class="text-center">
            <h2 class="font-serif text-3xl font-bold text-gray-900 sm:text-4xl">Our Specialized Offerings</h2>
            <p class="mx-auto mt-4 max-w-2xl text-lg text-gray-600">From luxury pampering to career-defining education.</p>
          </div>

          <div class="mt-16 grid gap-8 sm:grid-cols-2 lg:grid-cols-3">
            <!-- Salon Services -->
            <div class="group relative flex flex-col justify-between overflow-hidden rounded-2xl bg-white p-8 shadow-sm transition-shadow hover:shadow-md">
              <div>
                <div class="mb-6 inline-flex size-12 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand)">
                  <UIcon name="i-lucide-sparkles" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-gray-900">Salon Services</h3>
                <ul class="mt-4 space-y-3 text-gray-600">
                  <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-(--brand)" /> High-end facials</li>
                  <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-(--brand)" /> Keratin treatments</li>
                  <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-(--brand)" /> Professional makeovers</li>
                  <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-(--brand)" /> Trendy hair colours & streaks</li>
                </ul>
              </div>
            </div>

            <!-- Training Center -->
            <div class="group relative flex flex-col justify-between overflow-hidden rounded-2xl bg-white p-8 shadow-sm transition-shadow hover:shadow-md">
              <div>
                <div class="mb-6 inline-flex size-12 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand)">
                  <UIcon name="i-lucide-graduation-cap" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-gray-900">Training Center</h3>
                <ul class="mt-4 space-y-3 text-gray-600">
                  <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-(--brand)" /> Beautician Training Course</li>
                  <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-(--brand)" /> Practical, hands-on training</li>
                  <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-(--brand)" /> Hair colour & styling workshops</li>
                  <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-(--brand)" /> Skincare techniques</li>
                </ul>
              </div>
            </div>

            <!-- Specialty Care -->
            <div class="group relative flex flex-col justify-between overflow-hidden rounded-2xl bg-white p-8 shadow-sm transition-shadow hover:shadow-md">
              <div>
                <div class="mb-6 inline-flex size-12 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand)">
                  <UIcon name="i-lucide-gem" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-gray-900">Specialty Care</h3>
                <ul class="mt-4 space-y-3 text-gray-600">
                  <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-(--brand)" /> Whitening mani & pedi</li>
                  <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-(--brand)" /> Relaxing massage</li>
                  <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-(--brand)" /> Laser hair removal</li>
                  <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-(--brand)" /> Ear piercing service</li>
                </ul>
              </div>
            </div>
          </div>
          
          <!-- Category Chips -->
          <div class="mt-16 flex flex-wrap justify-center gap-2">
            <span v-for="cat in business.categories" :key="cat" class="rounded-full bg-white px-4 py-1.5 text-xs font-medium text-gray-500 shadow-xs ring-1 ring-gray-200">
              {{ cat }}
            </span>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="scroll-mt-24 py-20 sm:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6">
          <div class="lg:grid lg:grid-cols-12 lg:gap-16">
            <!-- Stats -->
            <div class="lg:col-span-4">
              <h2 class="font-serif text-3xl font-bold text-gray-900 sm:text-4xl">Loved by Our Clients & Students</h2>
              <div class="mt-8">
                <div class="flex items-baseline gap-2">
                  <span class="text-5xl font-bold text-gray-900">{{ business.review_rating }}</span>
                  <span class="text-lg text-gray-500">/ 5.0</span>
                </div>
                <div class="mt-2 flex gap-1 text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <p class="mt-2 text-sm text-gray-600">Based on {{ business.review_count }} Google reviews</p>
              </div>

              <!-- Bar Chart -->
              <div class="mt-10 space-y-3">
                <div v-for="dist in ratingDistribution" :key="dist.star" class="flex items-center gap-3">
                  <span class="w-2 text-sm font-medium text-gray-600">{{ dist.star }}</span>
                  <div class="h-2 flex-1 overflow-hidden rounded-full bg-gray-100">
                    <div 
                      class="h-full bg-amber-400 motion-safe:transition-all motion-safe:duration-1000"
                      :style="{ width: dist.percentage + '%' }"
                    ></div>
                  </div>
                  <span class="w-8 text-right text-xs text-gray-500">{{ dist.count }}</span>
                </div>
              </div>
            </div>

            <!-- Review Cards -->
            <div class="mt-16 lg:col-span-8 lg:mt-0">
              <div class="grid gap-6 sm:grid-cols-2">
                <div v-for="review in business.user_reviews" :key="review.published_at" class="flex flex-col justify-between rounded-2xl border border-gray-100 bg-white p-6 shadow-xs">
                  <div>
                    <div class="flex items-center gap-3">
                      <img :src="review.ProfilePicture" :alt="review.Name" class="size-10 rounded-full bg-gray-100" />
                      <div>
                        <h4 class="text-sm font-bold text-gray-900">{{ review.Name }}</h4>
                        <p class="text-xs text-gray-500">{{ formatDate(review.published_at) }}</p>
                      </div>
                    </div>
                    <div class="mt-4 flex gap-0.5 text-amber-400">
                      <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="size-3.5 fill-current" />
                    </div>
                    <p class="mt-4 whitespace-pre-line text-sm leading-relaxed text-gray-600">
                      {{ review.Description }}
                    </p>
                  </div>
                  <div class="mt-6 flex items-center gap-2 text-xs font-semibold text-gray-400">
                    <UIcon name="i-lucide-check-circle" class="size-3 text-emerald-500" />
                    Verified Review
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Contact Section -->
      <section id="contact" class="scroll-mt-24 bg-gray-900 py-20 text-white sm:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6">
          <div class="grid gap-16 lg:grid-cols-2">
            <div>
              <h2 class="font-serif text-3xl font-bold sm:text-4xl">Visit Us Today</h2>
              <p class="mt-4 text-gray-400">Experience the best beauty services in Islamabad. We're open 24/7 to fit your busy schedule.</p>
              
              <div class="mt-12 space-y-8">
                <div class="flex gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-full bg-white/10">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold">Address</h3>
                    <p class="mt-1 text-gray-400">{{ displayAddress }}</p>
                  </div>
                </div>

                <div class="flex gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-full bg-white/10">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold">Phone</h3>
                    <a :href="telLink" class="mt-1 block text-gray-400 transition-colors hover:text-(--brand)">{{ business.phone }}</a>
                  </div>
                </div>

                <div class="flex gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-full bg-white/10">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div class="flex-1">
                    <h3 class="font-bold">Opening Hours</h3>
                    <div class="mt-3 space-y-2">
                      <div v-for="item in hoursList" :key="item.day" 
                           class="flex justify-between border-b border-white/5 pb-1 text-sm"
                           :class="currentDay === item.day ? 'text-white' : 'text-gray-400'">
                        <span>{{ item.day }}</span>
                        <span class="font-medium" :class="item.hours.includes('24 hours') ? 'text-(--brand)' : ''">
                          {{ item.hours }}
                        </span>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="overflow-hidden rounded-2xl bg-gray-800 shadow-2xl">
              <iframe
                class="size-full min-h-[400px] border-0 grayscale invert contrast-[0.9] opacity-80"
                :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`"
                loading="lazy"
                :title="`Map showing ${business.title}`"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="border-t border-gray-100 bg-white py-12">
      <div class="mx-auto max-w-7xl px-4 sm:px-6">
        <div class="grid gap-12 md:grid-cols-4">
          <div class="md:col-span-2">
            <span class="text-xl font-serif font-bold text-gray-900">{{ business.title }}</span>
            <p class="mt-4 max-w-sm text-sm text-gray-500">
              Professional beauty salon and training center in Ghauri Town, Islamabad. Offering premium beauty services and hands-on professional courses for aspiring beauticians.
            </p>
          </div>
          <div>
            <h4 class="text-xs font-bold uppercase tracking-widest text-gray-900">Quick Links</h4>
            <ul class="mt-4 space-y-2">
              <li><a href="#about" class="text-sm text-gray-500 hover:text-(--brand)">About</a></li>
              <li><a href="#services" class="text-sm text-gray-500 hover:text-(--brand)">Services</a></li>
              <li><a href="#reviews" class="text-sm text-gray-500 hover:text-(--brand)">Reviews</a></li>
              <li><a href="#contact" class="text-sm text-gray-500 hover:text-(--brand)">Contact</a></li>
            </ul>
          </div>
          <div>
            <h4 class="text-xs font-bold uppercase tracking-widest text-gray-900">Direct Contact</h4>
            <ul class="mt-4 space-y-2">
              <li><a :href="telLink" class="text-sm text-gray-500 hover:text-(--brand)">{{ business.phone }}</a></li>
              <li><a :href="directionsLink" target="_blank" rel="noopener noreferrer" class="text-sm text-gray-500 hover:text-(--brand)">Get Directions</a></li>
            </ul>
          </div>
        </div>
        <div class="mt-12 border-t border-gray-100 pt-8 text-center text-xs text-gray-400">
          <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
@import "tailwindcss";
@import "@nuxt/ui";

:root {
  scroll-behavior: smooth;
}

/* Custom Scroll Margin for sticky header */
.scroll-mt-24 {
  scroll-margin-top: 6rem;
}
</style>
