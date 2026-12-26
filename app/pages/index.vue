<script setup lang="ts">
/**
 * Renovate Energy Efficient Solutions - Landing Page
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI
 */

// 1. Data Fetching & Business Logic
const { data: b } = await useFetch('/api/info.json', {
  default: () => null,
  transform: (data: any) => {
    if (!data) return null
    return data
  }
})

// 2. State & Refs
const isMenuOpen = ref(false)
const today = ref<string | null>(null)
const contactStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const contactForm = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  // Determine today's weekday based on business timezone if possible
  const options: Intl.DateTimeFormatOptions = { weekday: 'long' }
  if (b.value?.timezone) {
    try {
      today.value = new Intl.DateTimeFormat('en-US', { ...options, timeZone: b.value.timezone }).format(new Date())
    } catch {
      today.value = new Intl.DateTimeFormat('en-US', options).format(new Date())
    }
  } else {
    today.value = new Intl.DateTimeFormat('en-US', options).format(new Date())
  }
})

// 3. Computed Properties
const businessName = computed(() => b.value?.title || 'Renovate Energy Efficient Solutions')
const city = computed(() => b.value?.complete_address?.city || 'Fresno')
const category = computed(() => b.value?.category || 'Window installation service')
const phone = computed(() => b.value?.phone || '')
const email = computed(() => b.value?.emails?.[0] || '')
const address = computed(() => b.value?.address || '')

const rating = computed(() => b.value?.review_rating || 0)
const reviewCount = computed(() => b.value?.review_count || 0)

const services = computed(() => {
  const cats = Array.isArray(b.value?.categories) ? b.value.categories : []
  return cats.map((c: string) => ({
    name: c,
    icon: c.toLowerCase().includes('solar') ? 'i-lucide-sun' : 
          c.toLowerCase().includes('window') ? 'i-lucide-layout' :
          c.toLowerCase().includes('heating') ? 'i-lucide-thermometer' : 'i-lucide-hammer'
  }))
})

const googleMapsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longtitude || b.value?.longitude
  if (lat && lng) return `https://www.google.com/maps/search/?api=1&query=${lat},${lng}`
  if (address.value) return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(address.value)}`
  return null
})

const mapsIframeUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longtitude || b.value?.longitude
  if (lat && lng) {
    return `https://www.google.com/maps/embed?pb=!1m14!1m12!1m3!1d1000!2d${lng}!3d${lat}!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!5e0!3m2!1sen!2sus!4v1`
  }
  return null
})

// 4. Methods
const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value
}

const closeMenu = () => {
  isMenuOpen.value = false
}

const handleContact = () => {
  if (contactForm.website) {
    // Honeypot triggered
    contactStatus.value = 'success'
    return
  }

  if (!contactForm.name || !contactForm.email || !contactForm.message) return

  contactStatus.value = 'sending'
  
  const recipient = email.value || 'info@renovateenergy.com'
  const subject = encodeURIComponent(`Enquiry from ${contactForm.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.name}\n` +
    `Email: ${contactForm.email}\n` +
    `Phone: ${contactForm.phone || 'Not provided'}\n\n` +
    `Message:\n${contactForm.message}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  // Open email client
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    contactStatus.value = 'success'
  }, 500)
}

// 5. SEO & Meta
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const seoTitle = `${businessName.value} | ${category.value} in ${city.value}`
const seoDesc = `Professional energy-efficient home solutions in ${city.value}. Specializing in ${services.value.map(s => s.name).join(', ')}. Affordable and fast service.`

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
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

useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longtitude || b.value?.longitude
    },
    telephone: phone.value,
    image: b.value?.thumbnail,
    openingHoursSpecification: Object.entries(b.value?.open_hours || {}).map(([day, hours]: [string, any]) => ({
      dayOfWeek: day,
      opens: Array.isArray(hours) && hours[0] ? hours[0].split('–')[0] : '08:00',
      closes: Array.isArray(hours) && hours[0] ? hours[0].split('–')[1] : '20:00'
    }))
  })
])

definePageMeta({
  colorMode: 'light'
})
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)"
       style="--brand: #059669; --brand-dark: #047857; --brand-soft: #ecfdf5; --brand-ink: #064e3b;">
    
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-20">
          <!-- Logo -->
          <a href="#" class="flex items-center gap-2 group">
            <div class="size-10 bg-(--brand) rounded-xl flex items-center justify-center text-white shadow-lg shadow-emerald-200/50">
              <UIcon name="i-lucide-leaf" class="size-6" />
            </div>
            <span class="text-xl font-bold tracking-tight text-slate-900">{{ businessName }}</span>
          </a>

          <!-- Desktop Nav -->
          <nav class="hidden md:flex items-center gap-8">
            <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">About</a>
            <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Services</a>
            <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Reviews</a>
            <a href="#contact" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Contact</a>
            <UButton
              v-if="phone"
              :to="`tel:${phone.replace(/\D/g, '')}`"
              color="primary"
              variant="solid"
              class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-full px-6 py-2.5 transition-all shadow-md shadow-emerald-100"
            >
              Get a Quote
            </UButton>
          </nav>

          <!-- Mobile Toggle -->
          <button @click="toggleMenu" class="md:hidden p-2 text-slate-600" aria-label="Toggle menu" :aria-expanded="isMenuOpen">
            <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7" />
          </button>
        </div>
      </div>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" class="md:hidden bg-white border-b border-slate-100 absolute w-full shadow-xl">
          <div class="px-4 py-6 space-y-4">
            <a href="#about" @click="closeMenu" class="block text-lg font-medium text-slate-700">About</a>
            <a href="#services" @click="closeMenu" class="block text-lg font-medium text-slate-700">Services</a>
            <a href="#reviews" @click="closeMenu" class="block text-lg font-medium text-slate-700">Reviews</a>
            <a href="#contact" @click="closeMenu" class="block text-lg font-medium text-slate-700">Contact</a>
            <UButton
              v-if="phone"
              :to="`tel:${phone.replace(/\D/g, '')}`"
              block
              size="xl"
              class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-2xl"
            >
              Call Us Now
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main>
      <!-- Hero Section -->
      <section class="relative pt-16 pb-24 lg:pt-32 lg:pb-40 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="lg:grid lg:grid-cols-2 lg:gap-12 items-center">
            <div class="mb-12 lg:mb-0 text-center lg:text-left">
              <div v-if="rating" class="inline-flex items-center gap-2 px-3 py-1 bg-(--brand-soft) text-(--brand-ink) rounded-full text-sm font-semibold mb-6">
                <div class="flex">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-emerald-600 text-emerald-600" />
                </div>
                <span>{{ rating }} Rating ({{ reviewCount }} reviews)</span>
              </div>
              
              <h1 class="text-5xl lg:text-7xl font-extrabold text-slate-900 tracking-tight leading-[1.1] mb-6 text-balance">
                Efficient Solutions for a <span class="text-(--brand)">Sustainable</span> Home.
              </h1>
              <p class="text-lg lg:text-xl text-slate-600 mb-10 text-pretty max-w-2xl mx-auto lg:mx-0">
                Enhance your comfort and reduce energy bills with Fresno's premier experts in window installation, solar energy, and heating solutions.
              </p>
              
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
                <UButton
                  href="#contact"
                  size="xl"
                  class="w-full sm:w-auto bg-(--brand) hover:bg-(--brand-dark) text-white px-10 py-4 rounded-2xl text-lg font-bold shadow-lg shadow-emerald-200"
                >
                  Request a Free Quote
                </UButton>
                <UButton
                  v-if="phone"
                  :to="`tel:${phone.replace(/\D/g, '')}`"
                  variant="outline"
                  size="xl"
                  class="w-full sm:w-auto border-slate-200 text-slate-700 hover:bg-slate-50 px-10 py-4 rounded-2xl text-lg font-bold"
                >
                  <UIcon name="i-lucide-phone" class="mr-2" />
                  {{ phone }}
                </UButton>
              </div>

              <!-- Quick Highlights -->
              <div class="mt-12 grid grid-cols-3 gap-4 border-t border-slate-100 pt-8 max-w-lg mx-auto lg:mx-0">
                <div>
                  <div class="text-2xl font-bold text-slate-900">100%</div>
                  <div class="text-xs text-slate-500 uppercase tracking-wider font-semibold">Reliable</div>
                </div>
                <div>
                  <div class="text-2xl font-bold text-slate-900">Local</div>
                  <div class="text-xs text-slate-500 uppercase tracking-wider font-semibold">Fresno Service</div>
                </div>
                <div>
                  <div class="text-2xl font-bold text-slate-900">Fast</div>
                  <div class="text-xs text-slate-500 uppercase tracking-wider font-semibold">Installations</div>
                </div>
              </div>
            </div>

            <!-- Hero Image -->
            <div class="relative">
              <div class="aspect-4/3 rounded-[2rem] overflow-hidden shadow-2xl relative group">
                <img 
                  v-if="b?.thumbnail"
                  :src="b.thumbnail" 
                  :alt="businessName"
                  class="w-full h-full object-cover"
                  fetchpriority="high"
                  loading="eager"
                  referrerpolicy="no-referrer"
                >
                <img 
                  v-else
                  src="https://images.unsplash.com/photo-1513694203232-719a280e022f?auto=format&fit=crop&q=80&w=1200"
                  alt="Modern efficient home"
                  class="w-full h-full object-cover"
                  fetchpriority="high"
                  loading="eager"
                >
                <!-- Decorative Badge -->
                <div class="absolute bottom-6 left-6 bg-white/90 backdrop-blur p-4 rounded-2xl shadow-xl border border-white">
                  <div class="flex items-center gap-3">
                    <div class="size-10 rounded-full bg-emerald-100 flex items-center justify-center text-(--brand)">
                      <UIcon name="i-lucide-check-circle-2" class="size-6" />
                    </div>
                    <div>
                      <p class="text-sm font-bold text-slate-900 leading-tight">Energy Efficient</p>
                      <p class="text-xs text-slate-500">Certified Contractors</p>
                    </div>
                  </div>
                </div>
              </div>
              <!-- Floating Shapes -->
              <div class="absolute -top-6 -right-6 size-24 bg-emerald-50 rounded-full blur-3xl -z-10 animate-pulse"></div>
              <div class="absolute -bottom-6 -left-6 size-32 bg-slate-100 rounded-full blur-3xl -z-10"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-slate-50 py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-wrap justify-center items-center gap-8 lg:gap-16">
            <div v-if="address" class="flex items-center gap-3">
              <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand)" />
              <span class="font-medium text-slate-600">{{ address }}</span>
            </div>
            <div v-if="phone" class="flex items-center gap-3">
              <UIcon name="i-lucide-phone" class="size-6 text-(--brand)" />
              <span class="font-medium text-slate-600">{{ phone }}</span>
            </div>
            <div v-if="b?.about?.[0]?.options?.[0]?.enabled" class="flex items-center gap-3">
              <UIcon name="i-lucide-accessibility" class="size-6 text-(--brand)" />
              <span class="font-medium text-slate-600">Wheelchair Accessible</span>
            </div>
            <div v-if="today" class="flex items-center gap-3">
              <UIcon name="i-lucide-clock" class="size-6 text-(--brand)" />
              <span class="font-medium text-slate-600">Open Today: {{ b?.open_hours?.[today]?.[0] || 'Check Hours' }}</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-sm font-bold text-(--brand) uppercase tracking-widest mb-4">What We Do</h2>
            <p class="text-4xl font-bold text-slate-900 mb-4 tracking-tight">Our Core Services</p>
            <p class="text-lg text-slate-500 max-w-2xl mx-auto">
              We provide comprehensive home efficiency upgrades designed to save you money and improve your living environment.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="service in services" :key="service.name" class="p-8 rounded-3xl bg-white border border-slate-100 shadow-sm hover:shadow-xl transition-all hover:-translate-y-1 group">
              <div class="size-14 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon :name="service.icon" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ service.name }}</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Expert solutions tailored to your home's unique energy needs. We ensure quality results with every installation.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- About / Why Us Section -->
      <section id="about" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-2 lg:gap-20 items-center">
            <div class="grid grid-cols-2 gap-4 mb-12 lg:mb-0">
              <div class="space-y-4">
                <img src="https://images.unsplash.com/photo-1581092160562-40aa08e78837?auto=format&fit=crop&q=80&w=600" alt="Solar Installation" class="rounded-3xl shadow-lg aspect-square object-cover">
                <div class="bg-(--brand) text-white p-6 rounded-3xl text-center">
                  <div class="text-4xl font-bold mb-1">5.0</div>
                  <div class="text-xs uppercase font-bold tracking-widest">Star Service</div>
                </div>
              </div>
              <div class="space-y-4 pt-8">
                <div class="bg-white p-6 rounded-3xl shadow-lg text-center">
                  <div class="text-4xl font-bold text-slate-900 mb-1">Fast</div>
                  <div class="text-xs uppercase font-bold text-slate-500 tracking-widest">Turnaround</div>
                </div>
                <img src="https://images.unsplash.com/photo-1504384308090-c894fdcc538d?auto=format&fit=crop&q=80&w=600" alt="Energy Saving Windows" class="rounded-3xl shadow-lg aspect-[3/4] object-cover">
              </div>
            </div>

            <div>
              <h2 class="text-sm font-bold text-(--brand) uppercase tracking-widest mb-4">About Renovate</h2>
              <h3 class="text-4xl font-bold text-slate-900 mb-8 tracking-tight">Your Partner in Home Energy Upgrades.</h3>
              <p class="text-lg text-slate-600 mb-8 leading-relaxed">
                Based in Fresno, <strong>Renovate Energy Efficient Solutions</strong> is dedicated to helping homeowners transform their residences into high-performance, energy-saving assets. Whether you're looking for window installations, solar power, or efficient heating, we bring expertise and dedication to every project.
              </p>
              
              <ul class="space-y-6 mb-10">
                <li class="flex items-start gap-4">
                  <div class="size-6 bg-emerald-100 text-(--brand) rounded-full flex-shrink-0 flex items-center justify-center mt-1">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <span class="font-bold text-slate-900 block mb-1">Affordable Quotes</span>
                    <span class="text-slate-600 text-sm">We provide competitive pricing without compromising on material quality or craftsmanship.</span>
                  </div>
                </li>
                <li class="flex items-start gap-4">
                  <div class="size-6 bg-emerald-100 text-(--brand) rounded-full flex-shrink-0 flex items-center justify-center mt-1">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <span class="font-bold text-slate-900 block mb-1">Skilled Contractors</span>
                    <span class="text-slate-600 text-sm">Our team consists of professionals who understand the specific energy demands of the California climate.</span>
                  </div>
                </li>
              </ul>

              <UButton
                href="#contact"
                size="xl"
                class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-3.5 rounded-2xl font-bold"
              >
                Learn More About Our Process
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-Page CTA -->
      <section class="py-20 bg-(--brand)">
        <div class="max-w-4xl mx-auto px-4 text-center">
          <h2 class="text-3xl lg:text-5xl font-bold text-white mb-6 tracking-tight">Ready to Lower Your Energy Bills?</h2>
          <p class="text-emerald-50 text-lg mb-10 text-pretty">
            Join homeowners in Fresno who are saving hundreds annually. Get your free, no-obligation efficiency audit and quote today.
          </p>
          <div class="flex flex-col sm:flex-row justify-center gap-4">
            <UButton
              href="#contact"
              size="xl"
              class="bg-white text-(--brand) hover:bg-emerald-50 px-10 py-4 rounded-2xl font-bold shadow-xl"
            >
              Get My Free Quote
            </UButton>
            <UButton
              v-if="phone"
              :to="`tel:${phone.replace(/\D/g, '')}`"
              variant="outline"
              size="xl"
              class="border-white/40 text-white hover:bg-white/10 px-10 py-4 rounded-2xl font-bold"
            >
              Call Us: {{ phone }}
            </UButton>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-sm font-bold text-(--brand) uppercase tracking-widest mb-4">Testimonials</h2>
            <p class="text-4xl font-bold text-slate-900 mb-4 tracking-tight">What Our Customers Say</p>
          </div>

          <div v-if="b?.user_reviews?.length" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8 justify-center">
            <div 
              v-for="review in b.user_reviews.slice(0, 6)" 
              :key="review.review_id"
              class="p-8 rounded-3xl bg-slate-50 border border-slate-100 flex flex-col"
            >
              <div class="flex gap-1 mb-4">
                <UIcon 
                  v-for="i in 5" 
                  :key="i" 
                  name="i-lucide-star" 
                  class="size-5" 
                  :class="i <= (review.rating_float || review.Rating) ? 'fill-emerald-500 text-emerald-500' : 'text-slate-300'"
                />
              </div>
              <p class="text-slate-700 italic mb-8 flex-grow leading-relaxed">
                "{{ review.text_original || review.Description }}"
              </p>
              <div class="flex items-center gap-4 border-t border-slate-200 pt-6">
                <img 
                  v-if="review.ProfilePicture"
                  :src="review.ProfilePicture" 
                  :alt="review.Name"
                  class="size-12 rounded-full object-cover"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                >
                <div v-else class="size-12 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold">
                  {{ review.Name ? review.Name.charAt(0) : 'C' }}
                </div>
                <div>
                  <p class="font-bold text-slate-900">{{ review.Name || 'Anonymous Customer' }}</p>
                  <p class="text-xs text-slate-500 font-medium">{{ review.When || 'Recently' }}</p>
                </div>
              </div>
            </div>
          </div>
          <div v-else class="text-center p-12 bg-slate-50 rounded-3xl">
            <p class="text-slate-500 italic">No reviews available yet. Be the first to tell us about your experience!</p>
          </div>
        </div>
      </section>

      <!-- Business Info Section: Hours & Map -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-12 lg:gap-12">
            
            <!-- Hours -->
            <div class="lg:col-span-5 mb-12 lg:mb-0">
              <div class="bg-white p-8 sm:p-10 rounded-3xl shadow-xl border border-slate-100">
                <h3 class="text-2xl font-bold text-slate-900 mb-8 flex items-center gap-3">
                  <UIcon name="i-lucide-clock" class="text-(--brand)" />
                  Opening Hours
                </h3>
                <div class="space-y-4">
                  <div 
                    v-for="(hours, day) in b?.open_hours" 
                    :key="day"
                    class="flex justify-between items-center py-3 border-b border-slate-50 last:border-0"
                    :class="{ 'text-(--brand) font-bold': day === today }"
                  >
                    <span class="text-slate-600" :class="{ 'text-(--brand)': day === today }">{{ day }}</span>
                    <span class="text-slate-900" :class="{ 'text-(--brand)': day === today }">{{ hours?.[0] || 'Closed' }}</span>
                  </div>
                </div>
                
                <div class="mt-10 p-6 bg-slate-50 rounded-2xl">
                  <p class="text-sm font-semibold text-slate-900 mb-2">Visit Our Office</p>
                  <p class="text-sm text-slate-600 leading-relaxed">{{ address }}</p>
                  <UButton
                    v-if="googleMapsUrl"
                    :to="googleMapsUrl"
                    target="_blank"
                    variant="link"
                    class="p-0 text-(--brand) mt-3 font-bold"
                  >
                    Get Directions <UIcon name="i-lucide-external-link" class="ml-1" />
                  </UButton>
                </div>
              </div>
            </div>

            <!-- Map -->
            <div class="lg:col-span-7">
              <div class="bg-white p-4 rounded-3xl shadow-xl border border-slate-100 h-full min-h-[400px]">
                <iframe
                  v-if="mapsIframeUrl"
                  :src="mapsIframeUrl"
                  class="w-full h-full rounded-2xl min-h-[400px]"
                  style="border:0;"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
                <div v-else class="h-full flex items-center justify-center bg-slate-50 rounded-2xl">
                  <div class="text-center p-8">
                    <UIcon name="i-lucide-map" class="size-12 text-slate-300 mb-4" />
                    <p class="text-slate-500">Map view currently unavailable for this location.</p>
                    <UButton v-if="address" :to="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(address)}`" target="_blank" variant="outline" class="mt-4">
                      Open in Google Maps
                    </UButton>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-2 lg:gap-20">
            
            <!-- Contact Text -->
            <div class="mb-16 lg:mb-0">
              <h2 class="text-sm font-bold text-(--brand) uppercase tracking-widest mb-4">Contact Us</h2>
              <h3 class="text-4xl font-bold text-slate-900 mb-8 tracking-tight">Get Your Free Energy Efficiency Consultation.</h3>
              <p class="text-lg text-slate-600 mb-10 leading-relaxed">
                Interested in solar, new windows, or roofing? Fill out the form or give us a call. Our experts are ready to help you plan your next home upgrade.
              </p>

              <div class="space-y-8">
                <div v-if="phone" class="flex items-center gap-6">
                  <div class="size-14 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shadow-sm">
                    <UIcon name="i-lucide-phone" class="size-7" />
                  </div>
                  <div>
                    <p class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-1">Call Us</p>
                    <a :href="`tel:${phone.replace(/\D/g, '')}`" class="text-2xl font-bold text-slate-900 hover:text-(--brand) transition-colors">{{ phone }}</a>
                  </div>
                </div>
                <div v-if="address" class="flex items-center gap-6">
                  <div class="size-14 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shadow-sm">
                    <UIcon name="i-lucide-map-pin" class="size-7" />
                  </div>
                  <div>
                    <p class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-1">Location</p>
                    <p class="text-xl font-bold text-slate-900">{{ address }}</p>
                  </div>
                </div>
                <div v-if="email" class="flex items-center gap-6">
                  <div class="size-14 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shadow-sm">
                    <UIcon name="i-lucide-mail" class="size-7" />
                  </div>
                  <div>
                    <p class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-1">Email Us</p>
                    <a :href="`mailto:${email}`" class="text-xl font-bold text-slate-900 hover:text-(--brand) transition-colors">{{ email }}</a>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="bg-white p-8 sm:p-12 rounded-[2.5rem] shadow-2xl border border-slate-100 relative">
              <form @submit.prevent="handleContact" class="space-y-6">
                <!-- Honeypot -->
                <input v-model="contactForm.website" type="text" name="website" class="hidden" tabindex="-1" autocomplete="off" aria-hidden="true">

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Your Name</label>
                    <input 
                      v-model="contactForm.name"
                      id="name" 
                      type="text" 
                      required 
                      maxlength="100"
                      placeholder="John Doe"
                      class="w-full px-5 py-4 bg-slate-50 border border-slate-200 rounded-2xl focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden transition-all"
                    >
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                    <input 
                      v-model="contactForm.email"
                      id="email" 
                      type="email" 
                      required 
                      maxlength="254"
                      placeholder="john@example.com"
                      class="w-full px-5 py-4 bg-slate-50 border border-slate-200 rounded-2xl focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden transition-all"
                    >
                  </div>
                </div>
                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input 
                    v-model="contactForm.phone"
                    id="phone" 
                    type="tel" 
                    maxlength="30"
                    placeholder="(555) 000-0000"
                    class="w-full px-5 py-4 bg-slate-50 border border-slate-200 rounded-2xl focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden transition-all"
                  >
                </div>
                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Message</label>
                  <textarea 
                    v-model="contactForm.message"
                    id="message" 
                    rows="4" 
                    required 
                    maxlength="2000"
                    placeholder="Tell us about your project..."
                    class="w-full px-5 py-4 bg-slate-50 border border-slate-200 rounded-2xl focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden transition-all resize-none"
                  ></textarea>
                </div>

                <UButton 
                  type="submit" 
                  size="xl" 
                  block
                  :loading="contactStatus === 'sending'"
                  :disabled="contactStatus === 'sending'"
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-5 rounded-2xl text-lg shadow-xl shadow-emerald-100 transition-all active:scale-[0.98]"
                >
                  Send Enquiry
                </UButton>

                <p class="text-center text-xs text-slate-400 mt-4">
                  This form will open your email application to send the message.
                </p>

                <Transition
                  enter-active-class="transition duration-300 ease-out"
                  enter-from-class="opacity-0 translate-y-4"
                  enter-to-class="opacity-100 translate-y-0"
                >
                  <div v-if="contactStatus === 'success'" class="mt-6 p-4 bg-emerald-50 text-emerald-800 rounded-2xl border border-emerald-100 flex items-center gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="size-6 text-emerald-600 flex-shrink-0" />
                    <p class="text-sm">
                      Your email app should have opened. If not, contact us at <strong>{{ email || phone }}</strong>.
                    </p>
                  </div>
                </Transition>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 pb-16 border-b border-white/10">
          
          <div class="space-y-6">
            <div class="flex items-center gap-2">
              <div class="size-10 bg-(--brand) rounded-xl flex items-center justify-center text-white">
                <UIcon name="i-lucide-leaf" class="size-6" />
              </div>
              <span class="text-xl font-bold tracking-tight">{{ businessName }}</span>
            </div>
            <p class="text-slate-400 text-sm leading-relaxed">
              Fresno's trusted experts in energy-efficient window installation, solar equipment, and heating solutions. Committed to comfort and savings.
            </p>
          </div>

          <div>
            <h4 class="text-sm font-bold uppercase tracking-widest mb-6">Quick Links</h4>
            <ul class="space-y-4 text-slate-400 text-sm">
              <li><a href="#" class="hover:text-white transition-colors">Home</a></li>
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div>
            <h4 class="text-sm font-bold uppercase tracking-widest mb-6">Contact Info</h4>
            <ul class="space-y-4 text-slate-400 text-sm">
              <li v-if="address" class="flex gap-3">
                <UIcon name="i-lucide-map-pin" class="flex-shrink-0 text-(--brand)" />
                <span>{{ address }}</span>
              </li>
              <li v-if="phone" class="flex gap-3">
                <UIcon name="i-lucide-phone" class="flex-shrink-0 text-(--brand)" />
                <a :href="`tel:${phone.replace(/\D/g, '')}`" class="hover:text-white">{{ phone }}</a>
              </li>
              <li v-if="email" class="flex gap-3">
                <UIcon name="i-lucide-mail" class="flex-shrink-0 text-(--brand)" />
                <a :href="`mailto:${email}`" class="hover:text-white">{{ email }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-sm font-bold uppercase tracking-widest mb-6">Hours</h4>
            <ul class="space-y-3 text-slate-400 text-sm">
              <li class="flex justify-between">
                <span>Mon – Fri:</span>
                <span>8:00 AM – 8:00 PM</span>
              </li>
              <li class="flex justify-between">
                <span>Sat – Sun:</span>
                <span>Closed</span>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 flex flex-col md:flex-row justify-between items-center gap-4 text-xs text-slate-500 font-medium">
          <p>© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div v-if="googleMapsUrl" class="flex gap-6">
            <a :href="googleMapsUrl" target="_blank" class="hover:text-white">Directions</a>
            <a v-if="phone" :href="`tel:${phone.replace(/\D/g, '')}`" class="hover:text-white">Call Us</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-6 left-4 right-4 z-40">
      <div class="bg-white/90 backdrop-blur-xl border border-slate-100 rounded-3xl shadow-2xl p-4 flex gap-4">
        <UButton
          v-if="phone"
          :to="`tel:${phone.replace(/\D/g, '')}`"
          size="xl"
          class="flex-1 bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-2xl py-4"
        >
          <UIcon name="i-lucide-phone" class="mr-2" />
          Call Now
        </UButton>
        <UButton
          v-if="googleMapsUrl"
          :to="googleMapsUrl"
          target="_blank"
          variant="outline"
          size="xl"
          class="flex-1 border-slate-200 text-slate-700 bg-white font-bold rounded-2xl py-4"
        >
          <UIcon name="i-lucide-map" class="mr-2" />
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom animations and smooth behavior */
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

.animate-fade-in {
  animation: fadeIn 0.6s ease-out forwards;
}

/* Ensure brand color utilities work with Tailwind v4 */
.bg-brand { background-color: var(--brand); }
.text-brand { color: var(--brand); }
.border-brand { border-color: var(--brand); }

/* Hide scrollbar for cleaner look if needed */
.no-scrollbar::-webkit-scrollbar {
  display: none;
}
</style>
