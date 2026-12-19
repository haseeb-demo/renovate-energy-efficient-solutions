<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const fallbackData = {
  longitude: -119.72761009999999,
  input_id: "1d2a607e-c35e-4325-892e-7f009ef2ea9a",
  link: "https://www.google.com/maps/place/Renovate+Energy+Efficient+Solutions/data=!4m7!3m6!1s0x80945fdd0aba0c5b:0xb0cc8b34b117e4!8m2!3d36.7659995!4d-119.7276101!16s%2Fg%2F11h5mpz4sc!19sChIJWwy6Ct1flIAR5BexNIvMsAA?authuser=0&hl=en&g_ep=EgoyMDI2MTIxNi4wIJJjKgBIAVAD&rclk=1",
  cid: "49764494157617124",
  title: "Renovate Energy Efficient Solutions",
  categories: [
    "Window installation service",
    "Contractor",
    "Heating contractor",
    "Solar energy equipment supplier"
  ],
  category: "Window installation service",
  address: "4991 E McKinley Ave Ste 118, Fresno, CA 93727",
  open_hours: {
    Friday: ["8 AM–8 PM"],
    Monday: ["8 AM–8 PM"],
    Saturday: ["Closed"],
    Sunday: ["Closed"],
    Thursday: ["8 AM–8 PM"],
    Tuesday: ["8 AM–8 PM"],
    Wednesday: ["8 AM–8 PM"]
  },
  popular_times: {},
  web_site: "",
  phone: "(559) 455-8880",
  plus_code: "Q78C+9X Fresno, California",
  review_count: 1,
  review_rating: 5,
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 0, "5": 1 },
  latitude: 36.7659995,
  longtitude: -119.72761009999999,
  status: "",
  description: "",
  reviews_link: "",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AL4_8Wg9wr3MKD9IpwHPLS2GFtTrKmWKHJPcfUMGFtUFr4Z8-Z0OOLU43_wus7AMD0E8OqYVZaw5G9eYPmZ8aPes-14X_l9rclLDywl-AQ0itizYylJxEBUgv6TF1c5sBYKT=w426-h240-k-no",
  timezone: "America/Los_Angeles",
  price_range: "",
  data_id: "0x80945fdd0aba0c5b:0xb0cc8b34b117e4",
  street_view_url: "",
  place_id: "ChIJWwy6Ct1flIAR5BexNIvMsAA",
  images: [],
  reservations: null,
  order_online: null,
  menu: { link: "", source: "" },
  owner: {
    id: "115158779409298482851",
    name: "Renovate Energy Efficient Solutions (Owner)",
    link: "https://www.google.com/maps/contrib/115158779409298482851"
  },
  complete_address: {
    borough: "McLane",
    street: "4991 E McKinley Ave Ste 118",
    city: "Fresno",
    postal_code: "93727",
    state: "California",
    country: "US"
  },
  credit_cards_accepted: null,
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [{ name: "Wheelchair accessible parking lot", enabled: true }]
    }
  ],
  user_reviews: [
    {
      Name: "Barbara Hamm",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJT0CzcyeP7e0P9SshtuYeNEYa9mrlR-DepENKZR3dScdeYGg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Efrain at Renovate came in and did my roofing. The job was affordable and got done fast. Call for a quote!",
      Images: null,
      When: "7 years ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSUNNa19YX253RRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/114853040800636850317/reviews?hl=en-US",
      published_at: "2019-12-04T04:50:28.163953Z"
    }
  ],
  user_reviews_extended: null,
  emails: null
}

const b = computed(() => live.value || fallbackData)

useSeoMeta({
  title: `${b.value?.title || 'Renovate Energy Efficient Solutions'} | ${b.value?.category || 'Window Installation Service'} in ${b.value?.complete_address?.city || 'Fresno'}`,
  description: `${b.value?.title} provides professional ${b.value?.category?.toLowerCase()} and contracting services in ${b.value?.complete_address?.city || 'Fresno'}, California. Contact us for quotes and expert solutions.`,
  ogTitle: `${b.value?.title} | Expert Contracting & Installation in ${b.value?.complete_address?.city || 'Fresno'}`,
  ogDescription: `Professional ${b.value?.category} and energy efficient solutions in ${b.value?.complete_address?.city || 'Fresno'}. Rated ${b.value?.review_rating || 5}/5 stars.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title}`,
  twitterDescription: `Expert contracting and installation services in ${b.value?.complete_address?.city || 'Fresno'}.`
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
    name: b.value?.title,
    image: b.value?.thumbnail || undefined,
    telephone: b.value?.phone || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || '',
      addressRegion: b.value?.complete_address?.state || '',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'US'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude || 36.7659995,
      longitude: b.value?.longitude || -119.7276101
    },
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday'],
        opens: '08:00',
        closes: '20:00'
      }
    ],
    priceRange: b.value?.price_range || '$$',
    aggregateRating: b.value?.review_count ? {
      '@type': 'AggregateRating',
      ratingValue: b.value?.review_rating,
      reviewCount: b.value?.review_count
    } : undefined
  })
])

const mobileMenuOpen = ref(false)
const todayName = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayName.value = days[new Date().getDay()]
})

const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('') // honeypot
const formStatus = ref<'idle' | 'success'>('idle')

function handleFormSubmit() {
  if (formWebsite.value) {
    formStatus.value = 'success'
    return
  }
  if (!formName.value.trim() || !formEmail.value.trim() || !formMessage.value.trim()) {
    return
  }
  const recipient = (Array.isArray(b.value?.emails) && b.value.emails[0]) ? b.value.emails[0] : 'info@renovateenergysolutions.local'
  const subject = encodeURIComponent(`Enquiry from ${formName.value.trim()} via the website`)
  const body = encodeURIComponent(`Name: ${formName.value.trim()}\nEmail: ${formEmail.value.trim()}\nPhone: ${formPhone.value.trim()}\n\nMessage:\n${formMessage.value.trim()}`)
  
  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}

const cleanCategories = computed(() => {
  return Array.isArray(b.value?.categories) ? b.value.categories.filter(Boolean) : [b.value?.category].filter(Boolean)
})

const cleanReviews = computed(() => {
  const list = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return list.filter(r => r?.Description || r?.text_original || r?.text_translated)
})

const mapEmbedUrl = computed(() => {
  const lat = b.value?.latitude
  const lon = b.value?.longitude || b.value?.longtitude
  if (lat && lon) {
    return `https://maps.google.com/maps?q=${lat},${lon}&z=15&output=embed`
  }
  const addr = encodeURIComponent(b.value?.address || '')
  if (addr) {
    return `https://maps.google.com/maps?q=${addr}&z=15&output=embed`
  }
  return ''
})
</script>

<template>
  <div class="min-h-dvh bg-white text-neutral-900 font-sans selection:bg-sky-100 selection:text-sky-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-neutral-900">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-neutral-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-bold text-lg sm:text-xl tracking-tight text-neutral-900 flex items-center gap-2">
          <span class="w-8 h-8 rounded-lg bg-(--brand) text-white flex items-center justify-center font-black text-sm">R</span>
          <span class="truncate max-w-[240px] sm:max-w-md">{{ b?.title || 'Renovate Energy' }}</span>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-neutral-900 transition-colors">About</a>
          <a href="#services" class="hover:text-neutral-900 transition-colors">Services</a>
          <a href="#hours" class="hover:text-neutral-900 transition-colors">Hours</a>
          <a href="#reviews" class="hover:text-neutral-900 transition-colors">Reviews</a>
          <a href="#location" class="hover:text-neutral-900 transition-colors">Location</a>
          <a href="#contact" class="hover:text-neutral-900 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <template v-if="b?.phone">
            <a :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-neutral-900 bg-neutral-100 hover:bg-neutral-200 px-4 py-2.5 rounded-lg transition-colors">
              <UIcon name="i-lucide-phone" class="w-4 h-4 text-(--brand)" />
              {{ b.phone }}
            </a>
          </template>
          <a href="#contact" class="inline-flex items-center justify-center font-semibold text-sm bg-(--brand) hover:bg-(--brand-dark) text-white px-5 py-2.5 rounded-lg transition-colors shadow-xs">
            Get a Quote
          </a>
        </div>

        <button 
          @click="mobileMenuOpen = !mobileMenuOpen" 
          class="md:hidden p-2 rounded-lg text-neutral-700 hover:bg-neutral-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          aria-label="Toggle menu"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-neutral-200 bg-white px-4 py-6 space-y-4">
        <nav class="flex flex-col space-y-3 text-base font-medium text-neutral-700">
          <a href="#about" @click="mobileMenuOpen = false" class="hover:text-(--brand) py-1">About</a>
          <a href="#services" @click="mobileMenuOpen = false" class="hover:text-(--brand) py-1">Services</a>
          <a href="#hours" @click="mobileMenuOpen = false" class="hover:text-(--brand) py-1">Hours</a>
          <a href="#reviews" @click="mobileMenuOpen = false" class="hover:text-(--brand) py-1">Reviews</a>
          <a href="#location" @click="mobileMenuOpen = false" class="hover:text-(--brand) py-1">Location</a>
          <a href="#contact" @click="mobileMenuOpen = false" class="hover:text-(--brand) py-1">Contact</a>
        </nav>
        <div class="pt-4 border-t border-neutral-100 flex flex-col gap-3">
          <template v-if="b?.phone">
            <a :href="`tel:${b.phone}`" class="flex items-center justify-center gap-2 text-sm font-semibold text-neutral-900 bg-neutral-100 py-3 rounded-lg">
              <UIcon name="i-lucide-phone" class="w-4 h-4 text-(--brand)" />
              {{ b.phone }}
            </a>
          </template>
          <a href="#contact" @click="mobileMenuOpen = false" class="flex items-center justify-center font-semibold text-sm bg-(--brand) text-white py-3 rounded-lg shadow-xs">
            Get a Quote
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-neutral-50 py-16 sm:py-24 lg:py-32 border-b border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-8">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="w-4 h-4" />
                {{ b?.category || 'Professional Contracting' }}
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-neutral-900 tracking-tight text-balance">
                {{ b?.title }}
              </h1>

              <p class="text-lg sm:text-xl text-neutral-600 max-w-2xl text-pretty leading-relaxed">
                Professional contracting, window installation, heating, and energy-efficient solutions serving <span class="font-medium text-neutral-900">{{ b?.complete_address?.city || 'Fresno' }}</span> and surrounding areas. Fast, affordable, and quality workmanship.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a href="#contact" class="inline-flex items-center justify-center font-semibold text-base bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 rounded-xl transition-all shadow-sm">
                  Request a Free Quote
                </a>
                <template v-if="b?.phone">
                  <a :href="`tel:${b.phone}`" class="inline-flex items-center justify-center font-semibold text-base bg-white hover:bg-neutral-100 text-neutral-900 border border-neutral-300 px-6 py-4 rounded-xl transition-all">
                    <UIcon name="i-lucide-phone-call" class="w-5 h-5 mr-2 text-(--brand)" />
                    Call {{ b.phone }}
                  </a>
                </template>
              </div>

              <!-- Rating / Trust snippet -->
              <div class="pt-6 border-t border-neutral-200 flex items-center gap-6 text-sm text-neutral-600">
                <div v-if="b?.review_rating" class="flex items-center gap-1.5">
                  <div class="flex text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-500" />
                  </div>
                  <span class="font-bold text-neutral-900">{{ b.review_rating }}.0</span>
                  <span v-if="b?.review_count">({{ b.review_count }} verified review)</span>
                </div>
                <div class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-neutral-400" />
                  <span>{{ b?.complete_address?.city }}, {{ b?.complete_address?.state }}</span>
                </div>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5">
              <div class="relative rounded-2xl overflow-hidden shadow-2xl bg-neutral-900 aspect-4/3 ring-1 ring-neutral-900/10">
                <img 
                  v-if="b?.thumbnail" 
                  :src="b.thumbnail" 
                  :alt="b?.title || 'Business image'"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="$event.target.style.display = 'none'"
                />
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 bg-neutral-900 text-neutral-300 text-center">
                  <UIcon name="i-lucide-wrench" class="w-16 h-16 text-(--brand) mb-4" />
                  <p class="font-semibold text-lg text-white">{{ b?.title }}</p>
                  <p class="text-sm text-neutral-400 mt-1">Professional Energy Efficient Solutions</p>
                </div>
                <div class="absolute inset-0 bg-gradient-to-t from-neutral-950/60 via-transparent to-transparent"></div>
                <div class="absolute bottom-4 left-4 right-4 text-white">
                  <p class="text-xs font-medium uppercase tracking-wider text-sky-400">Licensed & Reliable</p>
                  <p class="text-sm font-semibold truncate">{{ b?.address }}</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-b border-neutral-200 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-y md:divide-y-0 md:divide-x divide-neutral-100">
            <div class="space-y-1 pt-4 md:pt-0">
              <p class="text-xs font-semibold uppercase tracking-wider text-neutral-400">Primary Service</p>
              <p class="text-sm font-bold text-neutral-900 truncate px-2">{{ b?.category || 'Contractor' }}</p>
            </div>
            <div class="space-y-1 pt-4 md:pt-0">
              <p class="text-xs font-semibold uppercase tracking-wider text-neutral-400">Customer Rating</p>
              <p class="text-sm font-bold text-neutral-900">
                <template v-if="b?.review_rating">⭐️ {{ b.review_rating }} / 5.0</template>
                <template v-else>Professional Standard</template>
              </p>
            </div>
            <div class="space-y-1 pt-4 md:pt-0">
              <p class="text-xs font-semibold uppercase tracking-wider text-neutral-400">Location</p>
              <p class="text-sm font-bold text-neutral-900 truncate px-2">{{ b?.complete_address?.city || 'Fresno' }}, {{ b?.complete_address?.state || 'CA' }}</p>
            </div>
            <div class="space-y-1 pt-4 md:pt-0">
              <p class="text-xs font-semibold uppercase tracking-wider text-neutral-400">Accessibility</p>
              <p class="text-sm font-bold text-neutral-900">Wheelchair Accessible Lot</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-neutral-100 text-neutral-700 text-xs font-semibold uppercase tracking-wider">
                About Our Business
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight text-balance">
                Dedicated to efficiency, quality, and affordable service.
              </h2>
              <p class="text-base sm:text-lg text-neutral-600 leading-relaxed text-pretty">
                {{ b?.title }} specializes in comprehensive contracting, window installation, heating services, and solar energy equipment supply. Based in {{ b?.complete_address?.city || 'Fresno' }}, California, we deliver prompt, reliable workmanship tailored to residential and commercial properties.
              </p>
              <div class="space-y-3 pt-2">
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <p class="text-sm text-neutral-700 font-medium">Experienced professional contractors focused on durable outcomes.</p>
                </div>
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <p class="text-sm text-neutral-700 font-medium">Fast turnarounds with transparent communication and fair pricing.</p>
                </div>
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <p class="text-sm text-neutral-700 font-medium">Serving the McLane borough and greater Fresno area.</p>
                </div>
              </div>
            </div>
            <div class="lg:col-span-6">
              <div class="bg-neutral-50 rounded-2xl p-8 border border-neutral-200 space-y-6">
                <h3 class="text-xl font-bold text-neutral-900">Service Categories</h3>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div v-for="cat in cleanCategories" :key="cat" class="bg-white p-4 rounded-xl border border-neutral-200 shadow-xs flex items-center gap-3">
                    <div class="w-10 h-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-wrench" class="w-5 h-5" />
                    </div>
                    <span class="font-semibold text-sm text-neutral-900">{{ cat }}</span>
                  </div>
                </div>
                <div class="pt-4 border-t border-neutral-200 flex items-center justify-between">
                  <div class="text-sm text-neutral-600">
                    <span class="font-semibold text-neutral-900">Address:</span> {{ b?.address }}
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 sm:py-28 bg-neutral-50 border-y border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Expertise & Offerings</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight">Our Core Services</h2>
            <p class="text-base sm:text-lg text-neutral-600">Professional contracting solutions designed for maximum energy efficiency and property value.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="(cat, index) in cleanCategories" :key="cat" class="bg-white rounded-2xl p-8 border border-neutral-200 shadow-xs flex flex-col justify-between hover:shadow-md transition-shadow">
              <div class="space-y-4">
                <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-lg">
                  0{{ index + 1 }}
                </div>
                <h3 class="text-xl font-bold text-neutral-900">{{ cat }}</h3>
                <p class="text-sm text-neutral-600 leading-relaxed">
                  Professional {{ cat.toLowerCase() }} delivered with high standards of craftsmanship and reliable customer service in Fresno.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-neutral-100">
                <a href="#contact" class="inline-flex items-center text-sm font-semibold text-(--brand-ink) hover:underline">
                  Inquire about this service <UIcon name="i-lucide-arrow-right" class="w-4 h-4 ml-1" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us Section -->
      <section class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Why Choose Us</span>
              <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight text-balance">
                Trusted by homeowners and property managers.
              </h2>
              <p class="text-base text-neutral-600 leading-relaxed text-pretty">
                Based on verified customer feedback and professional experience, our projects are completed quickly and affordably.
              </p>
              <div class="pt-4">
                <a href="#contact" class="inline-flex items-center justify-center font-semibold text-sm bg-(--brand) hover:bg-(--brand-dark) text-white px-6 py-3.5 rounded-xl transition-colors shadow-xs">
                  Get Started Today
                </a>
              </div>
            </div>
            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="bg-neutral-50 p-6 rounded-2xl border border-neutral-200 space-y-3">
                <div class="w-10 h-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-zap" class="w-5 h-5" />
                </div>
                <h3 class="font-bold text-neutral-900 text-lg">Fast Execution</h3>
                <p class="text-sm text-neutral-600">Jobs completed efficiently without unnecessary delays, respecting your schedule.</p>
              </div>
              <div class="bg-neutral-50 p-6 rounded-2xl border border-neutral-200 space-y-3">
                <div class="w-10 h-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-badge-percent" class="w-5 h-5" />
                </div>
                <h3 class="font-bold text-neutral-900 text-lg">Affordable Pricing</h3>
                <p class="text-sm text-neutral-600">Competitive rates for quality roofing, windows, and energy-efficient contracting.</p>
              </div>
              <div class="bg-neutral-50 p-6 rounded-2xl border border-neutral-200 space-y-3">
                <div class="w-10 h-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-star" class="w-5 h-5" />
                </div>
                <h3 class="font-bold text-neutral-900 text-lg">Top Rated Service</h3>
                <p class="text-sm text-neutral-600">Backed by 5-star customer feedback highlighting excellent workmanship.</p>
              </div>
              <div class="bg-neutral-50 p-6 rounded-2xl border border-neutral-200 space-y-3">
                <div class="w-10 h-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                </div>
                <h3 class="font-bold text-neutral-900 text-lg">Local Fresno Experts</h3>
                <p class="text-sm text-neutral-600">Proudly serving the local community with accessible, reliable support.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA Band -->
      <section class="bg-(--brand) text-white py-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-balance">
            Ready to upgrade your property's energy efficiency?
          </h2>
          <p class="text-lg text-sky-100 max-w-2xl mx-auto text-pretty">
            Contact us today for a professional consultation and quote for your next installation or contracting project.
          </p>
          <div class="pt-2 flex flex-wrap justify-center gap-4">
            <a href="#contact" class="bg-white hover:bg-neutral-100 text-neutral-900 font-bold px-8 py-4 rounded-xl transition-colors shadow-sm">
              Request a Quote
            </a>
            <template v-if="b?.phone">
              <a :href="`tel:${b.phone}`" class="bg-sky-700 hover:bg-sky-800 text-white font-bold px-8 py-4 rounded-xl transition-colors border border-sky-600">
                Call {{ b.phone }}
              </a>
            </template>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div class="space-y-4">
              <span class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Customer Feedback</span>
              <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight">Selected Reviews</h2>
              <p class="text-base text-neutral-600">Read what our clients say about our work.</p>
            </div>
            <div v-if="b?.review_rating" class="flex items-center gap-4 bg-neutral-50 border border-neutral-200 px-6 py-4 rounded-2xl">
              <div class="text-3xl font-black text-neutral-900">{{ b.review_rating }}.0</div>
              <div>
                <div class="flex text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-500" />
                </div>
                <p class="text-xs text-neutral-500 mt-0.5">Based on {{ b.review_count }} verified review</p>
              </div>
            </div>
          </div>

          <div v-if="cleanReviews.length > 0" class="grid grid-cols-1 md:grid-cols-1 gap-8 max-w-3xl mx-auto">
            <div v-for="review in cleanReviews" :key="review.review_id" class="bg-neutral-50 border border-neutral-200 rounded-2xl p-8 space-y-6 shadow-xs">
              <div class="flex items-center justify-between">
                <div class="flex items-center gap-4">
                  <div class="w-12 h-12 rounded-full bg-neutral-200 overflow-hidden flex items-center justify-center font-bold text-neutral-700">
                    <img 
                      v-if="review.ProfilePicture" 
                      :src="review.ProfilePicture" 
                      :alt="review.Name || 'Reviewer'" 
                      class="w-full h-full object-cover"
                      referrerpolicy="no-referrer"
                      @error="$event.target.style.display = 'none'"
                    />
                    <span v-else>{{ (review.Name || 'A').charAt(0) }}</span>
                  </div>
                  <div>
                    <h3 class="font-bold text-neutral-900 text-lg">{{ review.Name || 'Verified Customer' }}</h3>
                    <p class="text-xs text-neutral-500">{{ review.When || 'Recent Review' }}</p>
                  </div>
                </div>
                <div class="flex text-amber-500">
                  <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-500" />
                </div>
              </div>
              <p class="text-neutral-700 text-base leading-relaxed italic">
                "{{ review.Description || review.text_original || review.text_translated }}"
              </p>
              <div v-if="review.reply_text_original" class="bg-white p-4 rounded-xl border border-neutral-200 text-sm text-neutral-600 space-y-1">
                <p class="font-semibold text-neutral-900 text-xs uppercase tracking-wider">Owner Response:</p>
                <p>{{ review.reply_text_original }}</p>
              </div>
            </div>
          </div>
          <div v-else class="text-center py-12 text-neutral-500">
            <p>No reviews available at the moment.</p>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 sm:py-28 bg-neutral-50 border-y border-neutral-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Business Hours</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight">When We're Open</h2>
            <p class="text-base text-neutral-600">Feel free to reach out during our operating hours.</p>
          </div>

          <div class="bg-white rounded-2xl border border-neutral-200 overflow-hidden shadow-xs">
            <div class="divide-y divide-neutral-200">
              <div 
                v-for="(times, day) in (b?.open_hours || {})" 
                :key="day"
                class="flex items-center justify-between px-6 py-4 text-sm sm:text-base"
                :class="{ 'bg-sky-50/60 font-semibold text-(--brand-ink)': day === todayName }"
              >
                <span class="text-neutral-900 flex items-center gap-2">
                  {{ day }}
                  <span v-if="day === todayName" class="text-xs bg-(--brand) text-white px-2 py-0.5 rounded-full font-normal">Today</span>
                </span>
                <span class="text-neutral-600">
                  <template v-if="Array.isArray(times) && times.length > 0">
                    {{ times.join(', ') }}
                  </template>
                  <template v-else>
                    Closed
                  </template>
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Our Location</span>
              <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight">Visit Or Contact Us</h2>
              <p class="text-base text-neutral-600 leading-relaxed">
                Conveniently located in Fresno, California with wheelchair accessible parking. Drop by or get in touch for inquiries.
              </p>
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-neutral-900">Address</h3>
                    <p class="text-sm text-neutral-600">{{ b?.address }}</p>
                  </div>
                </div>
                <template v-if="b?.phone">
                  <div class="flex items-start gap-4">
                    <div class="w-10 h-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="w-5 h-5" />
                    </div>
                    <div>
                      <h3 class="font-bold text-neutral-900">Phone</h3>
                      <a :href="`tel:${b.phone}`" class="text-sm text-(--brand-ink) hover:underline">{{ b.phone }}</a>
                    </div>
                  </div>
                </template>
                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-neutral-900">Timezone</h3>
                    <p class="text-sm text-neutral-600">{{ b?.timezone || 'America/Los_Angeles' }}</p>
                  </div>
                </div>
              </div>
            </div>
            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden border border-neutral-200 shadow-lg h-[400px] bg-neutral-100">
                <iframe
                  v-if="mapEmbedUrl"
                  :src="mapEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen=""
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Business Location Map"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center text-neutral-500">
                  Map view unavailable
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 sm:py-28 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Got Questions?</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight">Frequently Asked Questions</h2>
            <p class="text-base text-neutral-600">Quick answers about our services, hours, and location.</p>
          </div>

          <div class="space-y-4">
            <details class="bg-white rounded-2xl border border-neutral-200 p-6 group shadow-xs">
              <summary class="font-bold text-neutral-900 cursor-pointer flex items-center justify-between">
                What services does Renovate Energy Efficient Solutions provide?
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-neutral-500 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-sm text-neutral-600 leading-relaxed">
                We specialize in window installation service, general contracting, heating contractor work, and solar energy equipment supply in Fresno, California.
              </p>
            </details>

            <details class="bg-white rounded-2xl border border-neutral-200 p-6 group shadow-xs">
              <summary class="font-bold text-neutral-900 cursor-pointer flex items-center justify-between">
                What are your operating hours?
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-neutral-500 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-sm text-neutral-600 leading-relaxed">
                We are open Monday through Friday from 8:00 AM to 8:00 PM. We are closed on Saturdays and Sundays.
              </p>
            </details>

            <details class="bg-white rounded-2xl border border-neutral-200 p-6 group shadow-xs">
              <summary class="font-bold text-neutral-900 cursor-pointer flex items-center justify-between">
                Where is your office located?
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-neutral-500 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-sm text-neutral-600 leading-relaxed">
                Our office is located at 4991 E McKinley Ave Ste 118, Fresno, CA 93727 in the McLane borough, featuring wheelchair accessible parking.
              </p>
            </details>

            <details class="bg-white rounded-2xl border border-neutral-200 p-6 group shadow-xs">
              <summary class="font-bold text-neutral-900 cursor-pointer flex items-center justify-between">
                How can I request a quote or contact you?
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-neutral-500 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-sm text-neutral-600 leading-relaxed">
                You can call us directly at (559) 455-8880 or fill out the contact form on this page to prepare an email enquiry instantly.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 sm:py-28 bg-white border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Left Column: Info -->
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Get In Touch</span>
              <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight">Contact Our Team</h2>
              <p class="text-base text-neutral-600 leading-relaxed">
                Reach out for quotes, project inquiries, or service consultations. We are ready to assist you.
              </p>
              
              <div class="space-y-4 pt-4">
                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-neutral-900">Phone</h3>
                    <template v-if="b?.phone">
                      <a :href="`tel:${b.phone}`" class="text-sm text-(--brand-ink) hover:underline font-semibold">{{ b.phone }}</a>
                    </template>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-neutral-900">Address</h3>
                    <p class="text-sm text-neutral-600">{{ b?.address }}</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Column: Form -->
            <div class="lg:col-span-7 bg-neutral-50 p-8 sm:p-10 rounded-2xl border border-neutral-200 shadow-xs">
              <h3 class="text-2xl font-bold text-neutral-900 mb-2">Send Us a Message</h3>
              <p class="text-sm text-neutral-600 mb-6">Fill out the form below to prepare your message instantly.</p>

              <form @submit.prevent="handleFormSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="formWebsite" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-semibold text-neutral-900">Your Name <span class="text-red-500">*</span></label>
                    <input 
                      type="text" 
                      id="name" 
                      v-model="formName" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                      placeholder="John Doe"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-semibold text-neutral-900">Email Address <span class="text-red-500">*</span></label>
                    <input 
                      type="email" 
                      id="email" 
                      v-model="formEmail" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                      placeholder="john@example.com"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="block text-sm font-semibold text-neutral-900">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="phone" 
                    v-model="formPhone" 
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    placeholder="(559) 000-0000"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-semibold text-neutral-900">Message <span class="text-red-500">*</span></label>
                  <textarea 
                    id="message" 
                    v-model="formMessage" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    placeholder="Tell us about your project or inquiry..."
                  ></textarea>
                </div>

                <div class="space-y-4">
                  <button 
                    type="submit" 
                    class="w-full flex items-center justify-center font-semibold text-base bg-(--brand) hover:bg-(--brand-dark) text-white py-4 rounded-xl transition-colors shadow-xs cursor-pointer"
                  >
                    Send Enquiry
                  </button>
                  <p class="text-xs text-neutral-500 text-center leading-relaxed">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

                <div v-if="formStatus === 'success'" aria-live="polite" class="p-4 bg-emerald-50 border border-emerald-200 rounded-xl text-emerald-800 text-sm">
                  Your email app should have opened. If it did not, contact us directly at our listed phone or address.
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-neutral-400 py-16 border-t border-neutral-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8 items-start">
          <div class="space-y-4">
            <span class="text-white font-bold text-lg tracking-tight">{{ b?.title }}</span>
            <p class="text-sm text-neutral-400 max-w-sm leading-relaxed">
              Professional window installation, heating contracting, and energy efficient solutions in {{ b?.complete_address?.city || 'Fresno' }}, CA.
            </p>
          </div>
          <div class="space-y-4">
            <h3 class="text-white font-semibold text-sm uppercase tracking-wider">Quick Links</h3>
            <div class="flex flex-col space-y-2 text-sm">
              <a href="#about" class="hover:text-white transition-colors">About</a>
              <a href="#services" class="hover:text-white transition-colors">Services</a>
              <a href="#hours" class="hover:text-white transition-colors">Hours</a>
              <a href="#reviews" class="hover:text-white transition-colors">Reviews</a>
              <a href="#contact" class="hover:text-white transition-colors">Contact</a>
            </div>
          </div>
          <div class="space-y-4">
            <h3 class="text-white font-semibold text-sm uppercase tracking-wider">Contact Info</h3>
            <div class="space-y-2 text-sm">
              <p>{{ b?.address }}</p>
              <p v-if="b?.phone"><a :href="`tel:${b.phone}`" class="hover:text-white">{{ b.phone }}</a></p>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-neutral-800 flex flex-col sm:flex-row items-center justify-between text-xs text-neutral-500">
          <p>© {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
          <p class="mt-4 sm:mt-0">Professional Contracting Services</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-neutral-200 p-4 pb-[env(safe-area-inset-bottom)] shadow-lg flex items-center gap-3">
      <template v-if="b?.phone">
        <a :href="`tel:${b.phone}`" class="flex-1 flex items-center justify-center gap-2 font-semibold text-sm bg-neutral-100 hover:bg-neutral-200 text-neutral-900 py-3 rounded-xl transition-colors">
          <UIcon name="i-lucide-phone" class="w-4 h-4 text-(--brand)" />
          Call Now
        </a>
      </template>
      <a href="#contact" class="flex-1 flex items-center justify-center gap-2 font-semibold text-sm bg-(--brand) hover:bg-(--brand-dark) text-white py-3 rounded-xl transition-colors shadow-xs">
        <UIcon name="i-lucide-mail" class="w-4 h-4" />
        Get Quote
      </a>
    </div>
  </div>
</template>
