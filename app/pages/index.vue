<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'

// 1. Data Fetching & Business Logic
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

/**
 * Normalization Helpers
 */
const cleanString = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return (!res || res.toLowerCase() === 'n/a') ? '' : res
}

const safeArray = <T>(val: unknown): T[] => Array.isArray(val) ? val as T[] : []

/**
 * Single Data Source: b
 */
const b = computed(() => {
  const data = live.value || {
    title: "Brandon Garrett Construction",
    category: "General contractor",
    address: "3492 E Church Ave, Fresno, CA 93725",
    phone: "(559) 485-8543",
    review_rating: 5,
    review_count: 2,
    latitude: 36.713819,
    longtitude: -119.765936,
    complete_address: {
      city: "Fresno",
      state: "California",
      postal_code: "93725",
      street: "3492 E Church Ave"
    },
    open_hours: {
      Monday: ["9 AM–4 PM"],
      Tuesday: ["9 AM–4 PM"],
      Wednesday: ["9 AM–4 PM"],
      Thursday: ["9 AM–4 PM"],
      Friday: ["9 AM–4 PM"],
      Saturday: ["Closed"],
      Sunday: ["Closed"]
    },
    user_reviews: [
      {
        Name: "Alexandria Avendano",
        Rating: 5,
        text_original: "The receptionist was very nice and understanding. She even offered me mints",
        published_at: "2021-05-19T19:16:00.335952Z"
      },
      {
        Name: "Jennifer Lagace",
        Rating: 5,
        text_original: "Always a great experience when working with them.",
        published_at: "2021-08-06T07:02:08.102876Z"
      }
    ],
    about: [
      {
        id: "accessibility",
        options: [
          { name: "Wheelchair accessible entrance", enabled: true },
          { name: "Wheelchair accessible parking lot", enabled: true }
        ]
      }
    ]
  }
  return data
})

// Visual variables
const brandColor = '#1e3a8a' // Navy Blue
const brandDark = '#172554'
const brandSoft = '#eff6ff'
const brandInk = '#1e3a8a'

// State
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

/**
 * SEO & Meta
 */
const businessTitle = computed(() => cleanString(b.value?.title) || 'Brandon Garrett Construction')
const businessCategory = computed(() => cleanString(b.value?.category) || 'General Contractor')
const businessCity = computed(() => cleanString(b.value?.complete_address?.city) || 'Fresno')

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${businessTitle.value} | ${businessCategory.value} in ${businessCity.value}`,
  description: `Professional ${businessCategory.value} services in ${businessCity.value}. Rated ${b.value?.review_rating}/5. Expert construction and contracting solutions.`,
  ogTitle: `${businessTitle.value} | ${businessCategory.value}`,
  ogDescription: `Contact ${businessTitle.value} for quality general contracting in ${businessCity.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Images
defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)
defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

/**
 * Schema.org
 */
useSchemaOrg([
  defineLocalBusiness({
    name: businessTitle.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: 'US'
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longtitude || b.value?.longitude
    },
    telephone: b.value?.phone,
    ratingValue: b.value?.review_rating,
    reviewCount: b.value?.review_count
  })
])

/**
 * Computed Data
 */
const reviews = computed(() => {
  const list = safeArray<any>(b.value?.user_reviews)
  return list.filter(r => r.text_original || r.Description).slice(0, 6)
})

const hours = computed(() => b.value?.open_hours || {})
const daysList = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']

const mapUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longtitude || b.value?.longitude
  if (lat && lng) {
    return `https://www.google.com/maps/embed/v1/place?key=REPLACE_ME&q=${lat},${lng}`
  }
  const addr = b.value?.address
  if (addr) {
    return `https://www.google.com/maps/embed/v1/place?key=REPLACE_ME&q=${encodeURIComponent(addr)}`
  }
  return null
})

const directionsUrl = computed(() => {
  const addr = b.value?.address
  return addr ? `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(addr)}` : '#'
})

// Hero Image Fallback
const heroImage = "https://images.unsplash.com/photo-1541913056-26c2d0e926d1?q=80&w=2070&auto=format&fit=crop"

/**
 * Form Handling (mailto)
 */
const form = ref({ name: '', email: '', phone: '', message: '' })
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const honeypot = ref('')

const handleContact = () => {
  if (honeypot.value) {
    formStatus.value = 'success'
    return
  }
  
  if (!form.value.name || !form.value.email || !form.value.message) return
  
  const recipient = safeArray(b.value?.emails)[0] || 'info@brandongarrettconstruction.com' // Fallback for mailto intent
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )
  
  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}

definePageMeta({ colorMode: 'light' })
</script>

<template>
  <div 
    class="min-h-screen bg-white text-slate-900 font-sans selection:bg-blue-100"
    :style="{ 
      '--brand': brandColor, 
      '--brand-dark': brandDark, 
      '--brand-soft': brandSoft, 
      '--brand-ink': brandInk 
    }"
  >
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-md border-b border-slate-100 shadow-sm">
      <div class="max-w-7xl mx-auto px-4 h-18 flex items-center justify-between">
        <a href="#" class="text-xl font-bold tracking-tight text-(--brand-ink) flex items-center gap-2">
          <span class="size-8 bg-(--brand) rounded flex items-center justify-center text-white">B</span>
          <span class="hidden sm:inline">{{ b?.title }}</span>
        </a>

        <nav class="hidden md:flex items-center gap-8">
          <a v-for="link in ['About', 'Services', 'Reviews', 'Contact']" :key="link" 
            :href="`#${link.toLowerCase()}`" 
            class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link }}
          </a>
          <UButton :to="`tel:${b?.phone}`" color="blue" size="sm" class="bg-(--brand) hover:bg-(--brand-dark) px-5 rounded-full font-semibold">
            Call Now
          </UButton>
        </nav>

        <button @click="isMenuOpen = !isMenuOpen" class="md:hidden p-2 text-slate-600" aria-label="Toggle Menu">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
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
        <div v-if="isMenuOpen" class="absolute top-full left-0 w-full bg-white border-b border-slate-100 md:hidden py-6 px-4 flex flex-col gap-4 shadow-xl">
          <a v-for="link in ['About', 'Services', 'Reviews', 'Contact']" :key="link"
            :href="`#${link.toLowerCase()}`" @click="isMenuOpen = false"
            class="text-lg font-medium text-slate-800 py-2 border-b border-slate-50">
            {{ link }}
          </a>
          <UButton :to="`tel:${b?.phone}`" block color="blue" size="lg" class="mt-4 bg-(--brand) py-4">
            Call {{ b?.phone }}
          </UButton>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero -->
      <section class="relative min-h-[85vh] flex items-center overflow-hidden bg-slate-900">
        <div class="absolute inset-0 z-0">
          <img 
            :src="heroImage" 
            alt="Construction excellence in Fresno" 
            class="w-full h-full object-cover opacity-50"
            loading="eager"
            fetchpriority="high"
          />
          <div class="absolute inset-0 bg-linear-to-t from-slate-950 via-slate-900/40 to-transparent"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 py-20 text-white">
          <div class="max-w-2xl">
            <UBadge v-if="b?.category" color="blue" variant="solid" class="mb-6 bg-blue-500/20 backdrop-blur-sm text-blue-100 border border-blue-400/30 px-3 py-1 uppercase tracking-widest text-xs font-bold">
              {{ b.category }}
            </UBadge>
            <h1 class="text-5xl md:text-7xl font-extrabold tracking-tight mb-6 text-balance leading-[1.1]">
              {{ b?.title }}
            </h1>
            <p class="text-xl md:text-2xl text-slate-300 mb-10 text-pretty leading-relaxed">
              Professional construction and general contracting services serving {{ businessCity }}. Building your vision with integrity and precision.
            </p>
            <div class="flex flex-col sm:flex-row gap-4">
              <UButton :to="`tel:${b?.phone}`" size="xl" class="bg-blue-600 hover:bg-blue-700 text-white px-8 h-14 rounded-lg font-bold text-lg shadow-lg shadow-blue-900/20">
                <UIcon name="i-lucide-phone" class="mr-2" />
                Call Now
              </UButton>
              <UButton to="#contact" variant="outline" size="xl" class="border-white/30 text-white hover:bg-white/10 px-8 h-14 rounded-lg font-bold text-lg backdrop-blur-sm">
                Get an Estimate
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Quick Stats -->
      <section class="relative z-20 -mt-10 max-w-5xl mx-auto px-4">
        <div class="grid grid-cols-2 md:grid-cols-4 gap-px bg-slate-200 border border-slate-200 rounded-2xl overflow-hidden shadow-2xl">
          <div v-for="stat in [
            { label: 'Rating', value: b?.review_rating + ' / 5', icon: 'i-lucide-star' },
            { label: 'Reviews', value: b?.review_count, icon: 'i-lucide-message-square' },
            { label: 'Location', value: businessCity, icon: 'i-lucide-map-pin' },
            { label: 'Status', value: 'Open M-F', icon: 'i-lucide-clock' }
          ]" :key="stat.label" class="bg-white p-6 text-center">
            <UIcon :name="stat.icon" class="size-5 text-blue-600 mb-2" />
            <div class="text-2xl font-bold text-slate-900">{{ stat.value }}</div>
            <div class="text-xs uppercase tracking-widest text-slate-500 font-semibold mt-1">{{ stat.label }}</div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div>
              <h2 class="text-sm font-bold text-blue-600 uppercase tracking-widest mb-4">About the Company</h2>
              <h3 class="text-4xl font-bold mb-8 text-slate-900 leading-tight">Decades of General Contracting Expertise in Fresno</h3>
              <p class="text-lg text-slate-600 mb-6 leading-relaxed">
                Brandon Garrett Construction is a trusted name in the {{ businessCity }} construction landscape. As a licensed general contractor, we specialize in delivering high-quality residential and commercial building solutions tailored to our clients' unique needs.
              </p>
              <p class="text-lg text-slate-600 mb-10 leading-relaxed">
                Our commitment to excellence is reflected in our attention to detail, adherence to timelines, and the professional reception our clients receive. We take pride in being accessible and reliable partners for your next project.
              </p>
              
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div v-for="opt in safeArray(b?.about?.[0]?.options).filter(o => o.enabled)" :key="opt.name" 
                  class="flex items-center gap-3 p-4 bg-slate-50 rounded-xl border border-slate-100">
                  <div class="size-6 bg-blue-100 rounded-full flex items-center justify-center">
                    <UIcon name="i-lucide-check" class="size-4 text-blue-600" />
                  </div>
                  <span class="font-medium text-slate-700">{{ opt.name }}</span>
                </div>
              </div>
            </div>
            <div class="relative">
              <div class="aspect-4/5 rounded-3xl overflow-hidden shadow-2xl">
                <img src="https://images.unsplash.com/photo-1503387762-592deb58ef4e?q=80&w=2062&auto=format&fit=crop" alt="Construction detail" class="w-full h-full object-cover" />
              </div>
              <div class="absolute -bottom-10 -left-10 bg-(--brand) text-white p-10 rounded-3xl hidden md:block max-w-xs shadow-2xl">
                <UIcon name="i-lucide-quote" class="size-10 opacity-20 mb-4" />
                <p class="font-medium text-lg leading-snug">"Always a great experience when working with them."</p>
                <div class="mt-4 text-sm font-bold text-blue-200">— Jennifer Lagace</div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-sm font-bold text-blue-600 uppercase tracking-widest mb-4">Our Services</h2>
            <h3 class="text-4xl font-bold mb-6 text-slate-900">Comprehensive Construction Solutions</h3>
            <p class="text-lg text-slate-600">From initial planning to the final finishing touches, we provide a full range of contracting services to bring your vision to life.</p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="service in [
              { title: 'General Contracting', desc: 'Overseeing every aspect of your project to ensure quality, safety, and timely completion.', icon: 'i-lucide-constructor' },
              { title: 'Residential Building', desc: 'Custom homes and renovations designed to fit your lifestyle and exceed expectations.', icon: 'i-lucide-home' },
              { title: 'Commercial Projects', desc: 'Professional spaces built for efficiency, durability, and business growth.', icon: 'i-lucide-building-2' },
              { title: 'Project Management', desc: 'Detailed planning and coordination to keep your construction project on budget.', icon: 'i-lucide-clipboard-check' },
              { title: 'Consultations', desc: 'Expert advice on site selection, materials, and structural feasibility.', icon: 'i-lucide-users' },
              { title: 'Facility Maintenance', desc: 'Reliable ongoing care for your physical assets to preserve long-term value.', icon: 'i-lucide-settings' }
            ]" :key="service.title" class="bg-white p-8 rounded-2xl border border-slate-200 hover:border-blue-300 hover:shadow-xl transition-all group">
              <div class="size-12 bg-blue-50 rounded-xl flex items-center justify-center text-blue-600 mb-6 group-hover:bg-blue-600 group-hover:text-white transition-colors">
                <UIcon :name="service.icon" class="size-6" />
              </div>
              <h4 class="text-xl font-bold mb-4 text-slate-900">{{ service.title }}</h4>
              <p class="text-slate-600 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 scroll-mt-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row items-end justify-between mb-16 gap-6">
            <div class="max-w-xl">
              <h2 class="text-sm font-bold text-blue-600 uppercase tracking-widest mb-4">Customer Stories</h2>
              <h3 class="text-4xl font-bold text-slate-900">Trusted by the Fresno Community</h3>
            </div>
            <div class="flex items-center gap-4 bg-slate-50 p-4 rounded-2xl border border-slate-100">
              <div class="text-4xl font-black text-slate-900">{{ b?.review_rating }}</div>
              <div>
                <div class="flex text-amber-400 mb-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <div class="text-sm font-bold text-slate-500 uppercase tracking-wide">{{ b?.review_count }} Verified Reviews</div>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 gap-8">
            <div v-for="review in reviews" :key="review.review_id" class="bg-white p-8 rounded-3xl border border-slate-100 shadow-sm relative">
              <UIcon name="i-lucide-quote" class="absolute top-8 right-8 size-12 text-slate-50 opacity-50" />
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" class="bg-blue-100 text-blue-600 font-bold" />
                <div>
                  <div class="font-bold text-slate-900">{{ review.Name || 'Verified Client' }}</div>
                  <div class="text-xs text-slate-400 font-medium">{{ review.When || 'Recently' }}</div>
                </div>
              </div>
              <p class="text-lg text-slate-700 leading-relaxed italic mb-4">"{{ review.text_original || review.Description }}"</p>
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact & Map -->
      <section id="contact" class="py-24 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-20">
            <div>
              <h2 class="text-sm font-bold text-blue-400 uppercase tracking-widest mb-4">Contact Us</h2>
              <h3 class="text-4xl font-bold mb-8">Ready to Start Your Next Project?</h3>
              <p class="text-lg text-slate-400 mb-12">Visit our office or call us directly. Our friendly staff is ready to discuss your construction needs and provide a professional estimate.</p>

              <div class="space-y-8">
                <div class="flex gap-6">
                  <div class="size-12 bg-white/5 rounded-full flex items-center justify-center shrink-0 border border-white/10">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-blue-400" />
                  </div>
                  <div>
                    <div class="text-sm font-bold text-slate-500 uppercase mb-1">Our Location</div>
                    <address class="not-italic text-xl font-medium">{{ b?.address }}</address>
                    <a :href="directionsUrl" target="_blank" class="text-blue-400 hover:underline mt-2 inline-block font-bold">Get Directions</a>
                  </div>
                </div>

                <div class="flex gap-6">
                  <div class="size-12 bg-white/5 rounded-full flex items-center justify-center shrink-0 border border-white/10">
                    <UIcon name="i-lucide-phone" class="size-6 text-blue-400" />
                  </div>
                  <div>
                    <div class="text-sm font-bold text-slate-500 uppercase mb-1">Call Us</div>
                    <div class="text-xl font-medium">{{ b?.phone }}</div>
                    <div class="text-blue-400 mt-1 font-medium">Mon - Fri, 9:00 AM - 4:00 PM</div>
                  </div>
                </div>

                <div class="flex gap-6">
                  <div class="size-12 bg-white/5 rounded-full flex items-center justify-center shrink-0 border border-white/10">
                    <UIcon name="i-lucide-clock" class="size-6 text-blue-400" />
                  </div>
                  <div class="w-full">
                    <div class="text-sm font-bold text-slate-500 uppercase mb-1">Opening Hours</div>
                    <div class="grid grid-cols-2 gap-2 max-w-xs">
                      <template v-for="day in daysList" :key="day">
                        <div class="text-slate-400" :class="{ 'text-white font-bold': day === todayDay }">{{ day }}</div>
                        <div class="text-right" :class="{ 'text-blue-400 font-bold': day === todayDay }">
                          {{ Array.isArray(hours[day]) ? hours[day][0] : 'Closed' }}
                        </div>
                      </template>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-white rounded-3xl p-8 lg:p-12 text-slate-900 shadow-2xl">
              <div v-if="formStatus === 'success'" class="text-center py-12" aria-live="polite">
                <div class="size-20 bg-green-100 rounded-full flex items-center justify-center mx-auto mb-6">
                  <UIcon name="i-lucide-check" class="size-10 text-green-600" />
                </div>
                <h4 class="text-2xl font-bold mb-4">Email App Opening...</h4>
                <p class="text-slate-600 mb-8">We've prepared your enquiry. If your email application didn't open automatically, please click the button below or call us at {{ b?.phone }}.</p>
                <UButton @click="formStatus = 'idle'" variant="outline" block>Back to Form</UButton>
              </div>

              <form v-else @submit.prevent="handleContact" class="space-y-6">
                <h4 class="text-2xl font-bold mb-2">Send an Enquiry</h4>
                <p class="text-slate-500 mb-8">Complete the form and we'll open your email client with the message ready to send.</p>
                
                <div class="hidden" aria-hidden="true">
                  <input v-model="honeypot" tabindex="-1" autocomplete="off" />
                </div>

                <div class="space-y-2">
                  <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                  <input id="name" v-model="form.name" required type="text" placeholder="John Doe" class="w-full h-12 px-4 rounded-lg bg-slate-50 border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-blue-500 transition-all" />
                </div>

                <div class="grid sm:grid-cols-2 gap-4">
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                    <input id="email" v-model="form.email" required type="email" placeholder="john@example.com" class="w-full h-12 px-4 rounded-lg bg-slate-50 border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-blue-500 transition-all" />
                  </div>
                  <div class="space-y-2">
                    <label for="phone" class="text-sm font-bold text-slate-700">Phone Number</label>
                    <input id="phone" v-model="form.phone" type="tel" placeholder="(555) 000-0000" class="w-full h-12 px-4 rounded-lg bg-slate-50 border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-blue-500 transition-all" />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">How can we help?</label>
                  <textarea id="message" v-model="form.message" required rows="4" placeholder="Tell us about your project..." class="w-full p-4 rounded-lg bg-slate-50 border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-blue-500 transition-all"></textarea>
                </div>

                <UButton type="submit" block size="xl" class="bg-blue-600 hover:bg-blue-700 h-14 rounded-xl font-bold text-lg shadow-lg">
                  Prepare Message
                </UButton>
                <p class="text-center text-xs text-slate-400 mt-4">
                  Note: This form opens your device's email application.
                </p>
              </form>
            </div>
          </div>

          <!-- Map Embed Fallback -->
          <div v-if="mapUrl" class="mt-20 rounded-3xl overflow-hidden h-[400px] border border-white/10 shadow-2xl grayscale contrast-125 opacity-70">
            <iframe
              width="100%"
              height="100%"
              frameborder="0"
              style="border:0"
              :src="mapUrl"
              allowfullscreen
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
            ></iframe>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-slate-400 py-20 border-t border-white/5">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-4 gap-12 mb-20">
          <div class="col-span-1 md:col-span-2">
            <div class="text-2xl font-bold text-white mb-6">{{ b?.title }}</div>
            <p class="text-lg leading-relaxed max-w-md">
              Your professional general contractor in {{ businessCity }}. From residential builds to commercial management, we build excellence.
            </p>
          </div>
          <div>
            <div class="font-bold text-white uppercase tracking-widest text-sm mb-6">Quick Links</div>
            <ul class="space-y-4">
              <li v-for="link in ['About', 'Services', 'Reviews', 'Contact']" :key="link">
                <a :href="`#${link.toLowerCase()}`" class="hover:text-blue-400 transition-colors">{{ link }}</a>
              </li>
            </ul>
          </div>
          <div>
            <div class="font-bold text-white uppercase tracking-widest text-sm mb-6">Contact</div>
            <p class="mb-2">{{ b?.address }}</p>
            <p class="text-white font-bold text-lg">{{ b?.phone }}</p>
          </div>
        </div>
        <div class="pt-10 border-t border-white/5 flex flex-col md:flex-row justify-between items-center gap-6 text-sm uppercase tracking-widest font-bold">
          <div>&copy; {{ new Date().getFullYear() }} {{ b?.title }}. All Rights Reserved.</div>
          <div class="flex gap-8">
            <a :href="b?.link" target="_blank" rel="noopener noreferrer" class="hover:text-white transition-colors">Google Maps</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white border-t border-slate-100 px-4 py-3 pb-[env(safe-area-inset-bottom)] z-50 shadow-[0_-10px_30px_rgba(0,0,0,0.1)] flex gap-3">
      <UButton :to="`tel:${b?.phone}`" block class="grow bg-blue-600 h-12 font-bold text-white rounded-lg">
        <UIcon name="i-lucide-phone" />
        Call
      </UButton>
      <UButton :to="directionsUrl" target="_blank" variant="outline" class="grow h-12 font-bold text-blue-600 border-blue-600 rounded-lg">
        <UIcon name="i-lucide-map-pin" />
        Directions
      </UButton>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #1e3a8a;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

.animate-fade-in {
  animation: fadeIn 0.6s ease-out forwards;
}

/* Custom Scroll Margin for Anchor Links */
section {
  scroll-margin-top: 5rem;
}
</style>
</template>
</template>
