<script setup lang="ts">
const business = {
  title: "Beauty Max salon and training center",
  category: "Beauty salon & Training Center",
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
  phone: "+92 310 0851340",
  review_count: 128,
  review_rating: 4.8,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLevNHpeHDN5whIS-B_6h8Pfzky3IULuJoYB2onuoM8jUEwpxa8PCTU7RxCBq4onb5DYFJJOp3kcYd0hXRJGiNwaNht8yM41DaC1w5BNJ9fbsza6seWtikj46hCRZW-UFkj-G2CHPeoOT-qc=w408-h725-k-no",
  open_hours: {
    Friday: ["Open 24 hours"],
    Monday: ["Open 24 hours"],
    Saturday: ["Open 24 hours"],
    Sunday: ["Open 24 hours"],
    Thursday: ["Open 24 hours"],
    Tuesday: ["Open 24 hours"],
    Wednesday: ["Open 24 hours"]
  },
  about: [
    {
      id: "accessibility",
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
      Rating: 5,
      Description: "I had a wonderful experience at Beauty Max Salon & Training Center. The salon offers high-end facials, trendy hair colours and streaks, specialized whitening manicure and pedicure with relaxing massage, professional hair makeovers, and keratin treatments. The environment is hygienic and relaxing, and the staff is professional and friendly. Highly recommended for quality beauty services!",
      When: "a month ago"
    },
    {
      Name: "Zahra Mehak",
      Rating: 5,
      Description: "Beauty Max Salon & Training Center is one of the best beauty salons and training centers in Islamabad. The staff is very professional, friendly and cooperative, and the services are excellent. The salon is clean, comfortable and well-maintained.",
      When: "3 months ago"
    },
    {
      Name: "Lycawaler Walter",
      Rating: 5,
      Description: "I am taking training from Beauty Max Salon & Training Center. Trainers are very skilled and supportive. I am learning a lot about hair colour, streaking and facials. Very professional environment. Highly recommended.",
      When: "3 weeks ago"
    },
    {
      Name: "Mustafa Awan",
      Rating: 5,
      Description: "The Beautician Training Course was very informative and practical. The trainer explained everything clearly and guided us patiently. Highly recommended for anyone who wants to learn professional beauty skills.",
      When: "2 months ago"
    }
  ]
}

useSeoMeta({
  title: `${business.title} | Professional Beauty Care & Training in Islamabad`,
  description: 'Experience high-end facials, hair makeovers, keratin treatments, and professional beautician training courses at Beauty Max salon and training center in Ghauri Town, Islamabad.',
  ogTitle: `${business.title} | Beauty Salon & Training Center`,
  ogDescription: 'Professional beauty services and certified beautician training in Islamabad. Book your appointment or training session today!',
})

defineOgImage('BusinessInfo.takumi', {}, {
  width: 1200,
  height: 630
})

defineOgImage('BusinessInfoSquare.takumi', {}, {
  key: 'whatsapp',
  width: 800,
  height: 800
})

const mobileMenuOpen = ref(false)

const servicesList = [
  {
    title: 'High-End Facials & Skincare',
    description: 'Rejuvenate your skin with our premium facial treatments tailored for glowing, healthy skin.',
    icon: 'i-lucide-sparkles'
  },
  {
    title: 'Hair Styling & Transformations',
    description: 'Trendy hair colors, streaks, keratin treatments, and professional makeovers by expert stylists.',
    icon: 'i-lucide-scissors'
  },
  {
    title: 'Manicure & Pedicure',
    description: 'Specialized whitening manicures and pedicures paired with deeply relaxing massages.',
    icon: 'i-lucide-heart-handshake'
  },
  {
    title: 'Laser Hair Removal',
    description: 'Advanced, safe, and effective laser hair removal services delivered with professional care.',
    icon: 'i-lucide-zap'
  },
  {
    title: 'Ear Piercing Service',
    description: 'Hygenic and gentle professional ear piercing services in a comfortable environment.',
    icon: 'i-lucide-gem'
  },
  {
    title: 'Professional Training Center',
    description: 'Comprehensive hands-on beautician training courses designed to build successful careers in beauty.',
    icon: 'i-lucide-graduation-cap'
  }
]
</script>

<template>
  <UApp>
    <div class="min-h-screen bg-white text-gray-900 selection:bg-rose-100 selection:text-rose-900 font-sans">
      
      <!-- Header -->
      <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
          <a href="#" class="flex items-center gap-3 group">
            <div class="w-10 h-10 rounded-xl bg-rose-50 flex items-center justify-center text-rose-600 font-bold text-xl group-hover:bg-rose-100 transition-colors">
              BM
            </div>
            <div>
              <span class="font-bold text-lg tracking-tight text-gray-900 block leading-tight">Beauty Max</span>
              <span class="text-xs text-rose-600 font-medium tracking-wide uppercase">Salon & Training Center</span>
            </div>
          </a>

          <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-gray-600">
            <a href="#about" class="hover:text-rose-600 transition-colors">About</a>
            <a href="#services" class="hover:text-rose-600 transition-colors">Services & Training</a>
            <a href="#reviews" class="hover:text-rose-600 transition-colors">Reviews</a>
            <a href="#hours" class="hover:text-rose-600 transition-colors">Hours</a>
            <a href="#contact" class="hover:text-rose-600 transition-colors">Contact</a>
          </nav>

          <div class="hidden md:flex items-center gap-4">
            <UButton
              to="tel:+923100851340"
              icon="i-lucide-phone"
              color="rose"
              variant="solid"
              size="md"
              class="rounded-full px-5 shadow-sm"
            >
              Call Now
            </UButton>
          </div>

          <!-- Mobile Menu Button -->
          <div class="md:hidden flex items-center">
            <UButton
              variant="ghost"
              color="gray"
              icon="i-lucide-menu"
              @click="mobileMenuOpen = !mobileMenuOpen"
            />
          </div>
        </div>

        <!-- Mobile Nav Dropdown -->
        <div v-if="mobileMenuOpen" class="md:hidden border-b border-gray-100 bg-white px-4 pt-2 pb-6 space-y-3">
          <a href="#about" @click="mobileMenuOpen = false" class="block py-2 text-sm font-medium text-gray-700 hover:text-rose-600">About</a>
          <a href="#services" @click="mobileMenuOpen = false" class="block py-2 text-sm font-medium text-gray-700 hover:text-rose-600">Services & Training</a>
          <a href="#reviews" @click="mobileMenuOpen = false" class="block py-2 text-sm font-medium text-gray-700 hover:text-rose-600">Reviews</a>
          <a href="#hours" @click="mobileMenuOpen = false" class="block py-2 text-sm font-medium text-gray-700 hover:text-rose-600">Hours</a>
          <a href="#contact" @click="mobileMenuOpen = false" class="block py-2 text-sm font-medium text-gray-700 hover:text-rose-600">Contact</a>
          <div class="pt-2">
            <UButton
              to="tel:+923100851340"
              icon="i-lucide-phone"
              color="rose"
              block
              size="lg"
              class="rounded-xl"
            >
              Call +92 310 0851340
            </UButton>
          </div>
        </div>
      </header>

      <!-- Hero Section -->
      <section class="relative overflow-hidden py-20 lg:py-32 bg-gradient-to-b from-rose-50/50 via-white to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-8 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-rose-100 text-rose-800 text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-sparkles" class="w-4 h-4 text-rose-600" />
                Islamabad's Premier Beauty Destination
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-gray-900 tracking-tight leading-[1.1]">
                Elevate Your Beauty & Master the Art
              </h1>
              
              <p class="text-lg sm:text-xl text-gray-600 max-w-2xl mx-auto lg:mx-0 font-normal leading-relaxed">
                Welcome to <strong class="text-gray-900">Beauty Max salon and training center</strong>. Experience luxurious high-end salon treatments and professional hands-on beautician training courses in Islamabad.
              </p>

              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
                <UButton
                  to="tel:+923100851340"
                  icon="i-lucide-calendar"
                  color="rose"
                  size="xl"
                  class="w-full sm:w-auto rounded-xl px-8 shadow-md font-semibold"
                >
                  Book Appointment / Join Training
                </UButton>
                <UButton
                  to="#services"
                  variant="outline"
                  color="gray"
                  size="xl"
                  class="w-full sm:w-auto rounded-xl px-8 font-semibold bg-white"
                >
                  Explore Services
                </UButton>
              </div>

              <!-- Ratings Badge -->
              <div class="pt-4 flex items-center justify-center lg:justify-start gap-4 border-t border-gray-100 max-w-md mx-auto lg:mx-0">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon name="i-lucide-star" class="w-5 h-5 fill-current" />
                  <UIcon name="i-lucide-star" class="w-5 h-5 fill-current" />
                  <UIcon name="i-lucide-star" class="w-5 h-5 fill-current" />
                  <UIcon name="i-lucide-star" class="w-5 h-5 fill-current" />
                  <UIcon name="i-lucide-star" class="w-5 h-5 fill-current" />
                </div>
                <div class="text-sm font-semibold text-gray-800">
                  {{ business.review_rating }} <span class="text-gray-500 font-normal">({{ business.review_count }} Google Reviews)</span>
                </div>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-gradient-to-tr from-rose-200 to-pink-100 rounded-3xl transform rotate-2 filter blur-lg opacity-70"></div>
                <div class="relative rounded-3xl overflow-hidden shadow-2xl border-4 border-white bg-gray-100 aspect-[4/5]">
                  <img 
                    :src="business.thumbnail" 
                    alt="Beauty Max salon and training center" 
                    class="w-full h-full object-cover"
                  />
                  <div class="absolute inset-0 bg-gradient-to-t from-black/60 via-transparent to-transparent flex items-end p-6">
                    <div class="text-white">
                      <p class="text-xs font-semibold uppercase tracking-wider text-rose-300">Ghauri Town, Islamabad</p>
                      <p class="text-lg font-bold">Open 24 Hours For Your Convenience</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights / Trust Bar -->
      <section class="border-y border-gray-100 bg-gray-50/50 py-10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 bg-white rounded-2xl shadow-sm border border-gray-100">
              <div class="w-10 h-10 mx-auto mb-3 rounded-full bg-rose-50 flex items-center justify-center text-rose-600">
                <UIcon name="i-lucide-star" class="w-5 h-5" />
              </div>
              <p class="text-2xl font-bold text-gray-900">{{ business.review_rating }} / 5.0</p>
              <p class="text-xs text-gray-500 mt-1">Verified Client Rating</p>
            </div>
            <div class="p-4 bg-white rounded-2xl shadow-sm border border-gray-100">
              <div class="w-10 h-10 mx-auto mb-3 rounded-full bg-rose-50 flex items-center justify-center text-rose-600">
                <UIcon name="i-lucide-users" class="w-5 h-5" />
              </div>
              <p class="text-2xl font-bold text-gray-900">{{ business.review_count }}+</p>
              <p class="text-xs text-gray-500 mt-1">Happy Clients & Students</p>
            </div>
            <div class="p-4 bg-white rounded-2xl shadow-sm border border-gray-100">
              <div class="w-10 h-10 mx-auto mb-3 rounded-full bg-rose-50 flex items-center justify-center text-rose-600">
                <UIcon name="i-lucide-clock" class="w-5 h-5" />
              </div>
              <p class="text-2xl font-bold text-gray-900">24/7</p>
              <p class="text-xs text-gray-500 mt-1">Open All Week</p>
            </div>
            <div class="p-4 bg-white rounded-2xl shadow-sm border border-gray-100">
              <div class="w-10 h-10 mx-auto mb-3 rounded-full bg-rose-50 flex items-center justify-center text-rose-600">
                <UIcon name="i-lucide-award" class="w-5 h-5" />
              </div>
              <p class="text-2xl font-bold text-gray-900">Expert</p>
              <p class="text-xs text-gray-500 mt-1">Professional Training & Care</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-rose-50 text-rose-700 text-xs font-semibold tracking-wide uppercase">
                About Our Establishment
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-gray-900 tracking-tight">
                Where Professional Beauty Meets Expert Training in Islamabad
              </h2>
              <p class="text-gray-600 leading-relaxed text-lg">
                At <strong class="text-gray-900">Beauty Max salon and training center</strong>, located in Phase 4A Ghauri Town, Islamabad, we take pride in delivering exceptional beauty services and comprehensive professional training. Whether you are looking for high-end facials, trendy hair colors, customized manicures, or want to build a career in the beauty industry through our specialized training programs, we provide a clean, relaxing, and hygienic environment.
              </p>
              <p class="text-gray-600 leading-relaxed">
                Our skilled trainers and friendly staff ensure every client and student receives personalized attention, expert guidance, and top-tier results.
              </p>

              <div class="grid sm:grid-cols-2 gap-4 pt-4">
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-rose-100 flex items-center justify-center text-rose-600 mt-0.5 shrink-0">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <span class="text-sm font-medium text-gray-800">Hygienic & Relaxing Environment</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-rose-100 flex items-center justify-center text-rose-600 mt-0.5 shrink-0">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <span class="text-sm font-medium text-gray-800">Professional Hands-On Training</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-rose-100 flex items-center justify-center text-rose-600 mt-0.5 shrink-0">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <span class="text-sm font-medium text-gray-800">Wheelchair Accessible Restroom & Seating</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-rose-100 flex items-center justify-center text-rose-600 mt-0.5 shrink-0">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <span class="text-sm font-medium text-gray-800">Experienced & Friendly Staff</span>
                </div>
              </div>
            </div>

            <div class="relative">
              <div class="rounded-3xl overflow-hidden shadow-xl border border-gray-100 bg-rose-50 aspect-[4/3]">
                <img 
                  :src="business.thumbnail" 
                  alt="Beauty salon and training center interior" 
                  class="w-full h-full object-cover"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services & Offerings Section -->
      <section id="services" class="py-24 bg-gray-50/50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="px-3 py-1 rounded-full bg-rose-100 text-rose-800 text-xs font-semibold tracking-wide uppercase">
              What We Offer
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold text-gray-900 tracking-tight">
              Our Professional Services & Training Courses
            </h2>
            <p class="text-gray-600 text-lg">
              Explore our wide spectrum of beauty care treatments and professional beautician training programs.
            </p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="(service, index) in servicesList" 
              :key="index"
              class="bg-white p-8 rounded-3xl shadow-sm border border-gray-100 hover:shadow-md transition-shadow flex flex-col justify-between"
            >
              <div>
                <div class="w-12 h-12 rounded-2xl bg-rose-50 flex items-center justify-center text-rose-600 mb-6">
                  <UIcon :name="service.icon" class="w-6 h-6" />
                </div>
                <h3 class="text-xl font-bold text-gray-900 mb-3">{{ service.title }}</h3>
                <p class="text-gray-600 text-sm leading-relaxed">{{ service.description }}</p>
              </div>
              <div class="mt-6 pt-4 border-t border-gray-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-rose-600 uppercase tracking-wide">Available Now</span>
                <UButton 
                  to="tel:+923100851340" 
                  variant="ghost" 
                  color="rose" 
                  size="xs"
                  icon="i-lucide-arrow-right"
                  trailing
                >
                  Inquire
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-rose-900 text-white rounded-3xl p-8 sm:p-12 lg:p-16 relative overflow-hidden shadow-xl">
            <div class="absolute -right-12 -bottom-12 w-96 h-96 bg-rose-800/40 rounded-full blur-3xl pointer-events-none"></div>
            
            <div class="relative z-10 max-w-3xl space-y-6">
              <span class="px-3 py-1 rounded-full bg-rose-800/80 text-rose-200 text-xs font-semibold tracking-wide uppercase">
                Why Choose Beauty Max
              </span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-white">
                Dedicated to Quality Beauty Care & Exceptional Education
              </h2>
              <p class="text-rose-100 text-lg leading-relaxed">
                Rated 4.8 stars by over 120 satisfied clients and students in Islamabad. We combine top-tier products, hygienic standards, and hands-on professional training to give you an unmatched experience.
              </p>
              <div class="pt-4 flex flex-wrap gap-4">
                <UButton
                  to="tel:+923100851340"
                  color="white"
                  variant="solid"
                  size="lg"
                  class="rounded-xl text-rose-900 font-semibold px-6"
                >
                  Contact Us Today
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Customer Reviews / Testimonials -->
      <section id="reviews" class="py-24 bg-gray-50/50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="px-3 py-1 rounded-full bg-rose-100 text-rose-800 text-xs font-semibold tracking-wide uppercase">
              Testimonials
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold text-gray-900 tracking-tight">
              Loved by Our Clients & Students
            </h2>
            <p class="text-gray-600 text-lg">
              Read what our valued visitors have to say about their experience at Beauty Max.
            </p>
          </div>

          <div class="grid md:grid-cols-2 gap-8">
            <div 
              v-for="(review, index) in business.user_reviews" 
              :key="index"
              class="bg-white p-8 rounded-3xl shadow-sm border border-gray-100 flex flex-col justify-between space-y-6"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-1 text-amber-500">
                    <UIcon v-for="n in review.Rating" :key="n" name="i-lucide-star" class="w-4 h-4 fill-current" />
                  </div>
                  <span class="text-xs text-gray-400 font-medium">{{ review.When }}</span>
                </div>
                <p class="text-gray-700 leading-relaxed italic">"{{ review.Description }}"</p>
              </div>
              <div class="flex items-center gap-3 pt-4 border-t border-gray-100">
                <div class="w-10 h-10 rounded-full bg-rose-100 text-rose-700 font-bold flex items-center justify-center text-sm">
                  {{ review.Name.charAt(0) }}
                </div>
                <div>
                  <h4 class="font-bold text-gray-900 text-sm">{{ review.Name }}</h4>
                  <p class="text-xs text-gray-500">Verified Google Reviewer</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours -->
      <section id="hours" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="px-3 py-1 rounded-full bg-rose-100 text-rose-800 text-xs font-semibold tracking-wide uppercase">
                Schedule
              </span>
              <h2 class="text-3xl sm:text-4xl font-bold text-gray-900 tracking-tight">
                Open 24 Hours, 7 Days a Week
              </h2>
              <p class="text-gray-600 leading-relaxed">
                We are always available to serve you. Whether you need a late-night makeover or an early morning training session, Beauty Max is open around the clock.
              </p>
              <div class="pt-2">
                <UButton
                  to="tel:+923100851340"
                  icon="i-lucide-phone"
                  color="rose"
                  size="lg"
                  class="rounded-xl px-6"
                >
                  Call to Schedule
                </UButton>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-gray-50 rounded-3xl p-8 border border-gray-100 shadow-sm space-y-4">
                <h3 class="font-bold text-lg text-gray-900 mb-6 flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="w-5 h-5 text-rose-600" />
                  Weekly Operating Hours
                </h3>
                <div class="space-y-3">
                  <div v-for="(hours, day) in business.open_hours" :key="day" class="flex items-center justify-between py-2 border-b border-gray-200/60 text-sm">
                    <span class="font-medium text-gray-800">{{ day }}</span>
                    <span class="font-semibold text-rose-600 bg-rose-50 px-3 py-1 rounded-full text-xs">
                      {{ hours[0] }}
                    </span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location / Visit Us -->
      <section id="contact" class="py-24 bg-gray-50/50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="px-3 py-1 rounded-full bg-rose-100 text-rose-800 text-xs font-semibold tracking-wide uppercase">
              Find Us
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold text-gray-900 tracking-tight">
              Visit Our Salon & Training Center
            </h2>
            <p class="text-gray-600 text-lg">
              We are conveniently located in Ghauri Town, Islamabad. Stop by or get directions below.
            </p>
          </div>

          <div class="grid lg:grid-cols-2 gap-8 items-stretch">
            <div class="bg-white p-8 sm:p-10 rounded-3xl shadow-sm border border-gray-100 flex flex-col justify-between space-y-8">
              <div class="space-y-6">
                <h3 class="text-xl font-bold text-gray-900">Contact Information</h3>
                
                <div class="space-y-4">
                  <div class="flex items-start gap-4">
                    <div class="w-10 h-10 rounded-xl bg-rose-50 flex items-center justify-center text-rose-600 shrink-0 mt-1">
                      <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                    </div>
                    <div>
                      <h4 class="text-xs font-semibold text-gray-400 uppercase tracking-wider">Address</h4>
                      <p class="text-gray-800 font-medium text-sm mt-0.5">{{ business.address }}</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="w-10 h-10 rounded-xl bg-rose-50 flex items-center justify-center text-rose-600 shrink-0 mt-1">
                      <UIcon name="i-lucide-phone" class="w-5 h-5" />
                    </div>
                    <div>
                      <h4 class="text-xs font-semibold text-gray-400 uppercase tracking-wider">Phone</h4>
                      <a :href="`tel:${business.phone}`" class="text-rose-600 font-bold text-sm mt-0.5 hover:underline block">
                        {{ business.phone }}
                      </a>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="w-10 h-10 rounded-xl bg-rose-50 flex items-center justify-center text-rose-600 shrink-0 mt-1">
                      <UIcon name="i-lucide-clock" class="w-5 h-5" />
                    </div>
                    <div>
                      <h4 class="text-xs font-semibold text-gray-400 uppercase tracking-wider">Hours</h4>
                      <p class="text-gray-800 font-medium text-sm mt-0.5">Open 24 Hours, Everyday</p>
                    </div>
                  </div>
                </div>
              </div>

              <div class="pt-6 border-t border-gray-100 flex flex-col sm:flex-row gap-4">
                <UButton
                  to="https://www.google.com/maps/place/Beauty+Max+salon+and+training+center/data=!4m7!3m6!1s0x38dfeb0fe1e41341:0x7e9c7c3268c76b5b!8m2!3d33.6176256!4d73.1341942!16s%2Fg%2F11x6l5zhl7!19sChIJQRPk4Q_r3zgRW2vHaDJ8nH4?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1"
                  target="_blank"
                  icon="i-lucide-navigation"
                  color="rose"
                  size="lg"
                  class="rounded-xl flex-1 justify-center font-semibold"
                >
                  Get Directions
                </UButton>
                <UButton
                  to="tel:+923100851340"
                  variant="outline"
                  color="gray"
                  icon="i-lucide-phone-call"
                  size="lg"
                  class="rounded-xl flex-1 justify-center font-semibold bg-white"
                >
                  Call Now
                </UButton>
              </div>
            </div>

            <!-- Map Card / Visual Box -->
            <div class="bg-rose-50 rounded-3xl p-8 sm:p-10 border border-rose-100 flex flex-col justify-center items-center text-center space-y-6 relative overflow-hidden">
              <div class="w-20 h-20 rounded-2xl bg-rose-600 text-white flex items-center justify-center shadow-lg">
                <UIcon name="i-lucide-map-pin" class="w-10 h-10" />
              </div>
              <div class="space-y-2 max-w-md">
                <h3 class="text-2xl font-bold text-gray-900">Ready to Visit Us?</h3>
                <p class="text-gray-600 text-sm">
                  Find us easily on Google Maps. We look forward to welcoming you to Beauty Max salon and training center in Islamabad.
                </p>
              </div>
              <UButton
                to="https://www.google.com/maps/place/Beauty+Max+salon+and+training+center/data=!4m7!3m6!1s0x38dfeb0fe1e41341:0x7e9c7c3268c76b5b!8m2!3d33.6176256!4d73.1341942!16s%2Fg%2F11x6l5zhl7!19sChIJQRPk4Q_r3zgRW2vHaDJ8nH4?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1"
                target="_blank"
                color="rose"
                size="lg"
                class="rounded-xl px-8 font-semibold shadow-md"
              >
                Open in Google Maps
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Footer -->
      <footer class="bg-gray-900 text-white py-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 md:grid-cols-3 gap-12 pb-12 border-b border-gray-800">
            <div class="space-y-4">
              <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-xl bg-rose-600 flex items-center justify-center text-white font-bold text-xl">
                  BM
                </div>
                <div>
                  <span class="font-bold text-lg tracking-tight block leading-tight">Beauty Max</span>
                  <span class="text-xs text-rose-400 font-medium tracking-wide uppercase">Salon & Training Center</span>
                </div>
              </div>
              <p class="text-gray-400 text-sm leading-relaxed">
                Islamabad's trusted destination for high-end beauty services and professional beautician training courses. Open 24/7.
              </p>
            </div>

            <div class="space-y-4">
              <h4 class="font-bold text-sm tracking-wider uppercase text-rose-400">Quick Links</h4>
              <ul class="space-y-2 text-sm text-gray-300">
                <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
                <li><a href="#services" class="hover:text-white transition-colors">Services & Training</a></li>
                <li><a href="#reviews" class="hover:text-white transition-colors">Customer Reviews</a></li>
                <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
                <li><a href="#contact" class="hover:text-white transition-colors">Location & Contact</a></li>
              </ul>
            </div>

            <div class="space-y-4">
              <h4 class="font-bold text-sm tracking-wider uppercase text-rose-400">Contact Us</h4>
              <div class="space-y-2 text-sm text-gray-300">
                <p>Phone: <a :href="`tel:${business.phone}`" class="text-white font-semibold hover:underline">{{ business.phone }}</a></p>
                <p class="leading-relaxed">Address: {{ business.address }}</p>
              </div>
            </div>
          </div>

          <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-gray-500 gap-4">
            <p>&copy; {{ new Date().getFullYear() }} Beauty Max salon and training center. All rights reserved.</p>
            <p>Designed with professional care in Islamabad, Pakistan.</p>
          </div>
        </div>
      </footer>

    </div>
  </UApp>
</template>
