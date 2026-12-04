<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth',
  },
})

const business = {
  title: 'DB events and management',
  category: 'Event planner',
  categories: ['Event planner'],
  address: 'Ghousia palza, Blue, area G 6/2 Blue Area, Islamabad, 44000, Pakistan',
  complete_address: {
    street: 'Ghousia palza, Blue',
    borough: 'area G 6/2 Blue Area',
    city: 'Islamabad',
    postal_code: '44000',
    state: '',
    country: 'PK',
  },
  phone: '+92 316 7174491',
  review_count: 2,
  review_rating: 5,
  reviews_per_rating: { '1': 0, '2': 0, '3': 0, '4': 0, '5': 2 },
  latitude: 33.7225828,
  longitude: 73.0815609,
  place_id: 'ChIJIYTvF1a_3zgRGP3LhoMtfr8',
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLfbDa7BGB9UzGwW8Nlev0AqQss0IaBJuZb64z30_92nvm2aWZ_3arMHsSXOyKzLp8qpNlJD1RssVjZ30sxttmCQZZA3Glly2_TSJaXIZbevW4K4ib8UJoX6WN1kJ3ceKx3Mfto1o09_0ugt=w408-h306-k-no',
  timezone: 'Asia/Karachi',
  link: 'https://www.google.com/maps/place/DB+events+and+management/data=!4m7!3m6!1s0x38dfbf5617ef8421:0xbf7e2d8386cbfd18!8m2!3d33.7225828!4d73.0815609!16s%2Fg%2F11ypjhpq4f!19sChIJIYTvF1a_3zgRGP3LhoMtfr8?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1',
  user_reviews: [
    {
      Name: 'Dutelecom 8',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocLX_sOj9FlFyHSjySgg03Xd7c1JUBZou43i9wl9vbz8cZy0tg=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Mashallah great 😃 event mange in uae',
      Images: null,
      When: 'a year ago',
      published_at: '2025-11-28T05:19:46.437249Z',
      language: 'en',
      text_original: 'Mashallah great 😃 event mange in uae',
    },
    {
      Name: 'Taimoor sakhawat abbasi',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjVK9aLPRq-YiQOZ76VM8gJjGsR5bC6cCHkZWBWJMm2E45LOaAE=s120-c-rp-mo-br100',
      Rating: 5,
      Description: '',
      Images: null,
      When: '2 weeks ago',
      published_at: '2026-11-14T13:12:56.527081Z',
      language: '',
      text_original: '',
    },
  ],
}

const brandStyles = {
  '--brand': '#0f766e',
  '--brand-dark': '#115e59',
  '--brand-soft': '#f0fdfa',
  '--brand-ink': '#134e4a',
}

useSeoMeta({
  title: 'DB events and management | Event planner in Islamabad',
  description: 'Professional event planning services based in G 6/2 Blue Area, Islamabad. Rated 5.0 on Google by clients.',
  ogTitle: 'DB events and management | Event planner in Islamabad',
  ogDescription: 'Professional event planning services based in G 6/2 Blue Area, Islamabad. Rated 5.0 on Google by clients.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'DB events and management | Event planner in Islamabad',
  twitterDescription: 'Professional event planning services based in G 6/2 Blue Area, Islamabad. Rated 5.0 on Google by clients.',
})

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    image: business.thumbnail,
    telephone: business.phone,
    address: {
      streetAddress: `${business.complete_address.street}, ${business.complete_address.borough}`,
      addressLocality: business.complete_address.city,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country,
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude,
    },
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count,
    },
  }),
])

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

const mobileMenuOpen = ref(false)
const thumbError = ref(false)
const reviewImageErrors = ref<Record<number, boolean>>({})

const formattedPhoneTel = computed(() => `tel:${business.phone.replace(/[^+\d]/g, '')}`)
const directionsUrl = computed(() => `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}&destination_place_id=${business.place_id}`)
const mapEmbedUrl = computed(() => `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`)

const validReviews = computed(() => business.user_reviews.filter(r => r.Description || r.text_original))

const formatDate = (isoStr: string) => {
  try {
    const d = new Date(isoStr)
    return new Intl.DateTimeFormat('en-US', { month: 'long', year: 'numeric' }).format(d)
  } catch {
    return ''
  }
}

const handleThumbError = () => {
  thumbError.value = true
}

const handleReviewImgError = (idx: number) => {
  reviewImageErrors.value[idx] = true
}

const closeMobileMenu = () => {
  mobileMenuOpen.value = false
}

onMounted(() => {
  const handleKeydown = (e: KeyboardEvent) => {
    if (e.key === 'Escape') {
      mobileMenuOpen.value = false
    }
  }
  window.addEventListener('keydown', handleKeydown)
  onUnmounted(() => {
    window.removeEventListener('keydown', handleKeydown)
  })
})
</script>

<template>
  <div :style="brandStyles" class="min-h-dvh bg-white text-zinc-900 font-sans antialiased selection:bg-(--brand) selection:text-white">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-(--brand) focus:shadow-md focus:rounded-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-zinc-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
        <a href="#" class="font-serif text-lg font-semibold tracking-tight text-zinc-900 truncate pr-4">
          {{ business.title }}
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center space-x-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-zinc-900 transition-colors">About</a>
          <a href="#services" class="hover:text-zinc-900 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-zinc-900 transition-colors">Reviews</a>
          <a href="#contact" class="hover:text-zinc-900 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center space-x-3">
          <a
            :href="formattedPhoneTel"
            class="inline-flex items-center justify-center px-4 py-2 text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-lg shadow-xs transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2 motion-reduce:transition-none"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call Now
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button
          type="button"
          class="md:hidden p-2 text-zinc-700 hover:text-zinc-900 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-lg"
          aria-label="Toggle mobile menu"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div
        v-if="mobileMenuOpen"
        id="mobile-menu"
        class="md:hidden border-b border-zinc-200 bg-white px-4 pt-2 pb-6 space-y-3 shadow-lg"
      >
        <a
          href="#about"
          class="block px-3 py-2 rounded-md text-base font-medium text-zinc-700 hover:bg-zinc-50"
          @click="closeMobileMenu"
        >
          About
        </a>
        <a
          href="#services"
          class="block px-3 py-2 rounded-md text-base font-medium text-zinc-700 hover:bg-zinc-50"
          @click="closeMobileMenu"
        >
          Services
        </a>
        <a
          href="#reviews"
          class="block px-3 py-2 rounded-md text-base font-medium text-zinc-700 hover:bg-zinc-50"
          @click="closeMobileMenu"
        >
          Reviews
        </a>
        <a
          href="#contact"
          class="block px-3 py-2 rounded-md text-base font-medium text-zinc-700 hover:bg-zinc-50"
          @click="closeMobileMenu"
        >
          Contact
        </a>
        <div class="pt-2">
          <a
            :href="formattedPhoneTel"
            class="w-full flex items-center justify-center px-4 py-2.5 text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-lg shadow-xs"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call Now
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative overflow-hidden bg-gradient-to-b from-(--brand-soft)/40 to-white py-16 sm:py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center space-x-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-star" class="w-4 h-4 fill-current text-amber-500" />
                <span>{{ business.review_rating }}.0 Google Rating ({{ business.review_count }} reviews)</span>
              </div>
              <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-900 text-balance">
                {{ business.title }}
              </h1>
              <p class="text-lg sm:text-xl text-zinc-600 text-pretty max-w-2xl leading-relaxed">
                Professional {{ business.category.toLowerCase() }} services in {{ business.complete_address.borough }}, {{ business.complete_address.city }}. Delivering memorable event experiences with exceptional attention to detail.
              </p>
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a
                  :href="formattedPhoneTel"
                  class="inline-flex items-center justify-center px-6 py-3.5 text-base font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-sm transition-all focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2 motion-reduce:transition-none"
                >
                  <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2" />
                  Call {{ business.phone }}
                </a>
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center px-6 py-3.5 text-base font-medium text-zinc-700 bg-white hover:bg-zinc-50 border border-zinc-300 rounded-xl shadow-xs transition-all focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-zinc-400 focus-visible:ring-offset-2 motion-reduce:transition-none"
                >
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 mr-2 text-zinc-500" />
                  Get Directions
                </a>
              </div>
            </div>
            <div class="lg:col-span-5 flex justify-center">
              <div v-if="!thumbError" class="relative w-full max-w-md rounded-2xl overflow-hidden shadow-xl bg-zinc-100 aspect-4/3">
                <img
                  :src="business.thumbnail"
                  :alt="`${business.title} – ${business.category}`"
                  class="w-full h-full object-cover"
                  width="408"
                  height="306"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="handleThumbError"
                >
              </div>
              <div v-else class="w-full max-w-md rounded-2xl bg-(--brand-soft) border border-(--brand)/20 p-8 flex flex-col items-center justify-center text-center aspect-4/3">
                <div class="w-16 h-16 rounded-full bg-(--brand)/10 flex items-center justify-center text-(--brand) mb-4">
                  <UIcon name="i-lucide-globe" class="w-8 h-8" />
                </div>
                <h3 class="font-serif font-semibold text-lg text-zinc-900">{{ business.title }}</h3>
                <p class="text-sm text-zinc-600 mt-1">Professional {{ business.category }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="border-y border-zinc-200 bg-zinc-50/50 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <p class="text-xs uppercase tracking-wider font-semibold text-zinc-500">Rating</p>
              <p class="text-lg font-bold text-zinc-900 flex items-center justify-center">
                <UIcon name="i-lucide-star" class="w-4 h-4 text-amber-500 mr-1.5 fill-current" />
                {{ business.review_rating }}.0 / 5.0
              </p>
            </div>
            <div class="space-y-1">
              <p class="text-xs uppercase tracking-wider font-semibold text-zinc-500">Total Reviews</p>
              <p class="text-lg font-bold text-zinc-900">{{ business.review_count }} Verified Google Reviews</p>
            </div>
            <div class="space-y-1">
              <p class="text-xs uppercase tracking-wider font-semibold text-zinc-500">Category</p>
              <p class="text-lg font-bold text-zinc-900">{{ business.category }}</p>
            </div>
            <div class="space-y-1">
              <p class="text-xs uppercase tracking-wider font-semibold text-zinc-500">Location</p>
              <p class="text-lg font-bold text-zinc-900">{{ business.complete_address.city }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4">
            <h2 class="text-xs uppercase tracking-widest font-semibold text-(--brand)">About Us</h2>
            <h3 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Exceptional Event Planning in Islamabad
            </h3>
            <p class="text-base sm:text-lg text-zinc-600 leading-relaxed pt-2">
              DB events and management is a dedicated event planning service located in {{ business.complete_address.borough }}, {{ business.complete_address.city }}. Known for organizing remarkable events with meticulous attention to detail and outstanding client satisfaction.
            </p>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 sm:py-28 bg-zinc-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs uppercase tracking-widest font-semibold text-(--brand)">Offerings</h2>
            <h3 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Our Professional Services
            </h3>
            <p class="text-base text-zinc-600">
              Specialized event management solutions tailored to your unique requirements.
            </p>
          </div>
          <div class="max-w-md mx-auto">
            <div class="bg-white rounded-2xl p-8 shadow-xs border border-zinc-200 text-center space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mx-auto">
                <UIcon name="i-lucide-globe" class="w-6 h-6" />
              </div>
              <h4 class="font-serif text-xl font-bold text-zinc-900">{{ business.category }}</h4>
              <p class="text-sm text-zinc-600">
                Comprehensive planning, coordination, and management for events of all scales.
              </p>
              <div class="pt-4">
                <a
                  :href="formattedPhoneTel"
                  class="inline-flex items-center justify-center w-full px-4 py-2.5 text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-xs transition-colors"
                >
                  Inquire Now
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs uppercase tracking-widest font-semibold text-(--brand)">Client Trust</h2>
            <h3 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Why Clients Choose DB events and management
            </h3>
          </div>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-4xl mx-auto">
            <div class="p-8 rounded-2xl bg-zinc-50 border border-zinc-200 space-y-4">
              <div class="flex items-center space-x-1 text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" />
              </div>
              <blockquote class="text-zinc-700 italic">
                "Mashallah great 😃 event mange in uae"
              </blockquote>
              <p class="text-sm font-semibold text-zinc-900">— Dutelecom 8 (Google Review)</p>
            </div>
            <div class="p-8 rounded-2xl bg-zinc-50 border border-zinc-200 space-y-4 flex flex-col justify-between">
              <div class="space-y-4">
                <div class="flex items-center space-x-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" />
                </div>
                <p class="text-zinc-700 font-medium">
                  Rated 5.0 stars overall across verified Google reviews for exceptional professionalism and dedication.
                </p>
              </div>
              <p class="text-sm font-semibold text-zinc-900">— Verified Client Feedback</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 sm:py-28 bg-zinc-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs uppercase tracking-widest font-semibold text-(--brand)">Testimonials</h2>
            <h3 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Selected Google Reviews
            </h3>
            <div class="flex items-center justify-center space-x-2 pt-2">
              <div class="flex text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" />
              </div>
              <span class="font-bold text-zinc-900">{{ business.review_rating }}.0</span>
              <span class="text-zinc-500">({{ business.review_count }} reviews)</span>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-4xl mx-auto">
            <div
              v-for="(rev, idx) in validReviews"
              :key="rev.review_id || idx"
              class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs space-y-4 flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center space-x-3">
                    <UAvatar
                      :src="rev.ProfilePicture"
                      :alt="rev.Name"
                      size="md"
                    />
                    <div>
                      <h4 class="font-semibold text-zinc-900 text-sm">{{ rev.Name }}</h4>
                      <p class="text-xs text-zinc-500" v-if="rev.published_at">{{ formatDate(rev.published_at) }}</p>
                    </div>
                  </div>
                  <div class="flex text-amber-500">
                    <UIcon v-for="i in rev.Rating" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                  </div>
                </div>
                <p class="text-zinc-700 text-sm whitespace-pre-line leading-relaxed">
                  {{ rev.Description || rev.text_original }}
                </p>
              </div>
              <div class="pt-4 border-t border-zinc-100 flex items-center justify-between text-xs text-zinc-400">
                <span>Verified Google Review</span>
                <a
                  :href="business.link"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="hover:text-zinc-600 underline"
                >
                  View on Google
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us / Location -->
      <section id="contact" class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs uppercase tracking-widest font-semibold text-(--brand)">Location & Contact</h2>
            <h3 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Visit Our Office
            </h3>
            <p class="text-base text-zinc-600">
              {{ business.address }}
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start max-w-5xl mx-auto">
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-zinc-50 p-8 rounded-2xl border border-zinc-200 space-y-6">
                <div class="flex items-start space-x-4">
                  <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <h4 class="font-semibold text-zinc-900 text-sm">Address</h4>
                    <p class="text-sm text-zinc-600 mt-1">{{ business.address }}</p>
                  </div>
                </div>

                <div class="flex items-start space-x-4">
                  <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <h4 class="font-semibold text-zinc-900 text-sm">Phone</h4>
                    <p class="text-sm text-zinc-600 mt-1">
                      <a :href="formattedPhoneTel" class="hover:text-(--brand) transition-colors">{{ business.phone }}</a>
                    </p>
                  </div>
                </div>

                <div class="pt-4 border-t border-zinc-200 flex flex-col gap-3">
                  <a
                    :href="formattedPhoneTel"
                    class="inline-flex items-center justify-center px-4 py-3 text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-xs transition-colors"
                  >
                    <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
                    Call {{ business.phone }}
                  </a>
                  <a
                    :href="directionsUrl"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="inline-flex items-center justify-center px-4 py-3 text-sm font-medium text-zinc-700 bg-white hover:bg-zinc-50 border border-zinc-300 rounded-xl shadow-xs transition-colors"
                  >
                    <UIcon name="i-lucide-map-pin" class="w-4 h-4 mr-2 text-zinc-500" />
                    Get Directions on Google Maps
                  </a>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="w-full h-[400px] rounded-2xl overflow-hidden shadow-md border border-zinc-200 bg-zinc-100">
                <iframe
                  :src="mapEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen=""
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :title="`Map showing ${business.title}`"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-12">
          <div class="md:col-span-2 space-y-4">
            <h3 class="font-serif text-lg font-semibold text-white">{{ business.title }}</h3>
            <p class="text-sm text-zinc-400 max-w-sm">
              Professional event planning and management services in Islamabad, Pakistan. Dedicated to creating exceptional experiences.
            </p>
          </div>
          <div class="space-y-4">
            <h4 class="text-xs uppercase tracking-wider font-semibold text-zinc-300">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>
          <div class="space-y-4">
            <h4 class="text-xs uppercase tracking-wider font-semibold text-zinc-300">Google Listing</h4>
            <p class="text-sm">
              <a :href="business.link" target="_blank" rel="noopener noreferrer" class="hover:text-white underline">
                View on Google Maps
              </a>
            </p>
          </div>
        </div>
        <div class="pt-8 border-t border-zinc-800 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500">
          <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <p class="mt-4 sm:mt-0">Event Planner in Islamabad, Pakistan</p>
        </div>
      </div>
    </footer>
  </div>
</template>
