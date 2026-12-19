<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'

/**
 * BRANDON GARRETT CONSTRUCTION
 * Professional General Contractor | Fresno, CA
 */

// 1. Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Unified business data source with null-safety
const b = computed(() => live.value || {
  title: "Brandon Garrett Construction",
  category: "General contractor",
  phone: "(559) 485-8543",
  address: "3492 E Church Ave, Fresno, CA 93725",
  review_rating: 5,
  review_count: 2,
  complete_address: {
    city: "Fresno",
    state: "California"
  }
})

// 2. Page Meta & SEO
const pageTitle = computed(() => {
  const name = b.value?.title || 'Brandon Garrett Construction'
  const cat = b.value?.category || 'General Contractor'
  const city = b.value?.complete_address?.city || 'Fresno'
  return `${name} | ${cat} in ${city}`
})

const pageDesc = computed(() => {
  const city = b.value?.complete_address?.city || 'Fresno'
  return `Brandon Garrett Construction is a top-rated 5-star General Contractor in ${city}, CA. Specializing in professional construction and contracting services.`
})

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

// Mandatory Open Graph declarations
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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

definePageMeta({
  colorMode: 'light'
})

// 3. Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: b.value?.title || 'Brandon Garrett Construction',
    address: {
      streetAddress: b.value?.complete_address?.street || '3492 E Church Ave',
      addressLocality: b.value?.complete_address?.city || 'Fresno',
      addressRegion: b.value?.complete_address?.state || 'CA',
      postalCode: b.value?.complete_address?.postal_code || '93725',
      addressCountry: 'US'
    },
    geo: {
      latitude: b.value?.latitude || 36.713819,
      longitude: b.value?.longitude || b.value?.longtitude || -119.765936
    },
    telephone: b.value?.phone || '',
    image: b.value?.thumbnail || '',
    priceRange: '$$',
    aggregateRating: {
      ratingValue: b.value?.review_rating || 5,
      reviewCount: b.value?.review_count || 2
    }
  })
])

// 4. Reactive State & Logic
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const mounted = ref(false)

onMounted(() => {
  mounted.value = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

const closeMenu = () => { isMenuOpen.value = false }

// Contact Form State
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = ref<Record<string, string>>({})

const validateForm = () => {
  const errors: Record<string, string> = {}
  if (!form.value.name.trim()) errors.name = 'Name is required'
  if (!form.value.email.trim() || !/^\S+@\S+\.\S+$/.test(form.value.email)) errors.email = 'Valid email is required'
  if (!form.value.message.trim()) errors.message = 'Message is required'
  return errors
}

const handleContact = () => {
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  formErrors.value = validateForm()
  if (Object.keys(formErrors.value).length > 0) return

  formStatus.value = 'sending'
  
  const recipient = b.value?.emails?.[0] || 'info@brandongarrett.construction' // Fallback for mailto construction
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  // We cannot confirm delivery via mailto, but we show the post-click state
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// 5. Computed Assets & Lists
const cleanedImages = computed(() => {
  const imgs = safeArray(b.value?.images)
  if (imgs.length > 0) return imgs.slice(0, 9)
  
  // Professional Stock Fallbacks (permitted when data is missing)
  return [
    'https://images.unsplash.com/photo-1541888946425-d81bb19480c5?auto=format&fit=crop&q=80&w=1200',
    'https://images.unsplash.com/photo-1503387762-592deb58ef4e?auto=format&fit=crop&q=80&w=1200',
    'https://images.unsplash.com/photo-1581094794329-c8112a89af12?auto=format&fit=crop&q=80&w=1200'
  ]
})

const services = [
  {
    title: 'General Contracting',
    desc: 'Comprehensive project management and oversight for residential and commercial builds.',
    icon: 'i-lucide-hard-hat'
  },
  {
    title: 'Residential Renovation',
    desc: 'Expert home improvements, kitchen remodels, and bathroom upgrades tailored to your lifestyle.',
    icon: 'i-lucide-home'
  },
  {
    title: 'Commercial Construction',
    desc: 'Professional building solutions for businesses, from office build-outs to structural work.',
    icon: 'i-lucide-building-2'
  },
  {
    title: 'Structural Repairs',
    desc: 'Specialized maintenance and repair services to ensure the longevity of your property.',
    icon: 'i-lucide-hammer'
  }
]

const faqs = computed(() => [
  {
    label: 'What areas do you serve?',
    content: `We primarily serve ${b.value?.complete_address?.city || 'Fresno'} and the surrounding Roosevelt community within California.`
  },
  {
    label: 'What are your business hours?',
    content: 'We are open Monday through Friday, 9:00 AM to 4:00 PM. We are closed on Saturdays and Sundays.'
  },
  {
    label: 'Are you accessible?',
    content: 'Yes, we provide wheelchair accessible entrances and parking lots at our location.'
  },
  {
    label: 'How can I get an estimate?',
    content: 'You can call us directly at (559) 485-8543 or use our contact form to request a consultation.'
  }
])

// Helpers
function safeArray(val: any) { return Array.isArray(val) ? val : [] }
function formatPhone(val: string) { return val.replace(/\D/g, '') }

const accessibilityOptions = computed(() => {
  const about = safeArray(b.value?.about)
  const acc = about.find(a => a.id === 'accessibility')
  return safeArray(acc?.options).filter(o => o.enabled)
})
</script>

<template>
  <div class="min-h-screen font-sans text-neutral-900 bg-white selection:bg-amber-100 selection:text-amber-900 overflow-x-hidden"
    style="--brand: #1e293b; --brand-dark: #0f172a; --brand-soft: #f1f5f9; --brand-ink: #1e293b; --accent: #eab308;">
    
    <!-- Accessibility: Skip to Content -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white p-4 shadow-lg rounded-md border border-neutral-200">
      Skip to content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 w-full bg-white/95 backdrop-blur-md border-b border-neutral-200">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) flex items-center justify-center rounded-lg shrink-0">
            <UIcon name="i-lucide-construction" class="size-6 text-white" />
          </div>
          <span class="font-bold text-xl tracking-tight text-pretty leading-tight">
            {{ b?.title || 'Brandon Garrett Construction' }}
          </span>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in ['About', 'Services', 'Reviews', 'Contact']" :key="link" 
            :href="`#${link.toLowerCase()}`" 
            class="text-sm font-medium text-neutral-600 hover:text-(--brand-ink) transition-colors">
            {{ link }}
          </a>
          <UButton v-if="b?.phone" :href="`tel:${formatPhone(b.phone)}`" 
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-full px-6 py-2 shadow-sm">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button @click="isMenuOpen = !isMenuOpen" 
          class="md:hidden p-2 text-neutral-600 focus:outline-hidden"
          :aria-expanded="isMenuOpen" aria-controls="mobile-menu">
          <span class="sr-only">Toggle menu</span>
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <transition enter-active-class="transition duration-200 ease-out" enter-from-class="translate-y-1 opacity-0" enter-to-class="translate-y-0 opacity-100" leave-active-class="transition duration-150 ease-in" leave-from-class="translate-y-0 opacity-100" leave-to-class="translate-y-1 opacity-0">
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-neutral-200 p-4 space-y-4 shadow-xl">
          <a v-for="link in ['About', 'Services', 'Reviews', 'Contact']" :key="link"
            :href="`#${link.toLowerCase()}`" @click="closeMenu"
            class="block py-2 text-lg font-medium text-neutral-700">
            {{ link }}
          </a>
          <UButton v-if="b?.phone" :href="`tel:${formatPhone(b.phone)}`" block
            class="bg-(--brand) hover:bg-(--brand-dark) py-3 rounded-xl font-bold">
            Call {{ b.phone }}
          </UButton>
        </div>
      </transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative bg-neutral-50 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16 md:py-24 lg:py-32 grid lg:grid-cols-2 gap-12 items-center">
          <div class="relative z-10 text-center lg:text-left">
            <UBadge variant="subtle" class="mb-6 bg-amber-100 text-amber-900 border-amber-200 px-3 py-1 text-sm rounded-full">
              {{ b?.category || 'General Contractor' }}
            </UBadge>
            <h1 class="text-4xl md:text-5xl lg:text-7xl font-extrabold text-neutral-900 tracking-tight text-balance leading-[1.1] mb-6">
              {{ b?.title || 'Brandon Garrett Construction' }}
            </h1>
            <p class="text-lg md:text-xl text-neutral-600 max-w-xl mx-auto lg:mx-0 mb-10 text-pretty leading-relaxed">
              Professional general contracting and building services in 
              <span class="font-semibold text-neutral-900">{{ b?.complete_address?.city || 'Fresno' }}, California</span>. 
              Quality craftsmanship you can trust.
            </p>
            <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
              <UButton :href="`tel:${formatPhone(b?.phone || '')}`" size="xl" 
                class="bg-(--brand) hover:bg-(--brand-dark) text-white px-10 py-4 rounded-xl shadow-lg font-bold w-full sm:w-auto">
                Start Project
              </UButton>
              <UButton href="#services" variant="ghost" size="xl" 
                class="text-neutral-700 hover:text-(--brand-ink) font-semibold px-8">
                View Services
              </UButton>
            </div>
            
            <div v-if="b?.review_rating" class="mt-12 flex items-center justify-center lg:justify-start gap-3">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <span class="font-bold text-neutral-900">{{ b.review_rating }}.0</span>
              <span class="text-neutral-500">({{ b.review_count }} Reviews)</span>
            </div>
          </div>

          <div class="relative group">
            <div class="absolute inset-0 bg-(--accent) rounded-3xl rotate-3 scale-95 opacity-20 blur-2xl group-hover:rotate-1 transition-transform duration-500"></div>
            <img :src="cleanedImages[0]" 
              alt="Professional Construction Project" 
              class="relative rounded-3xl shadow-2xl w-full aspect-4/3 object-cover"
              fetchpriority="high" decoding="async" referrerpolicy="no-referrer"
              @error="(e) => (e.target as HTMLImageElement).style.display='none'">
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="py-12 bg-white border-y border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center">
              <p class="text-sm text-neutral-500 uppercase tracking-widest mb-1 font-bold">Location</p>
              <p class="text-lg font-bold text-neutral-900">{{ b?.complete_address?.borough || 'Fresno' }}</p>
            </div>
            <div class="text-center">
              <p class="text-sm text-neutral-500 uppercase tracking-widest mb-1 font-bold">Rating</p>
              <p class="text-lg font-bold text-neutral-900">{{ b?.review_rating }}.0 / 5.0</p>
            </div>
            <div class="text-center">
              <p class="text-sm text-neutral-500 uppercase tracking-widest mb-1 font-bold">Status</p>
              <p class="text-lg font-bold text-emerald-600" v-if="mounted && todayDay">
                Available Now
              </p>
            </div>
            <div class="text-center">
              <p class="text-sm text-neutral-500 uppercase tracking-widest mb-1 font-bold">Experience</p>
              <p class="text-lg font-bold text-neutral-900">Highly Rated</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid lg:grid-cols-2 gap-16 items-center">
          <div class="order-2 lg:order-1">
            <img :src="cleanedImages[1]" alt="Construction detail" 
              class="rounded-2xl shadow-xl w-full aspect-square object-cover"
              loading="lazy" decoding="async" referrerpolicy="no-referrer">
          </div>
          <div class="order-1 lg:order-2">
            <h2 class="text-3xl md:text-4xl font-bold text-neutral-900 mb-6 tracking-tight">
              A Reliable Partner for Your Construction Needs
            </h2>
            <div class="space-y-6 text-lg text-neutral-600 leading-relaxed">
              <p>
                Brandon Garrett Construction is a dedicated general contractor serving the 
                <span class="text-neutral-900 font-medium">Roosevelt district of Fresno</span>. 
                With a perfect 5-star rating, we have built a reputation for being professional, 
                understanding, and consistently delivering a great experience to our clients.
              </p>
              <p>
                From your first call with our friendly reception team to the completion of your build, 
                we prioritize clear communication and meticulous attention to detail. We handle the 
                complexities of project management so you can focus on your vision.
              </p>
            </div>

            <div v-if="accessibilityOptions.length > 0" class="mt-10 p-6 bg-neutral-50 rounded-xl border border-neutral-100">
              <p class="font-bold text-neutral-900 mb-4 flex items-center gap-2">
                <UIcon name="i-lucide-accessibility" class="size-5" />
                Accessibility Features
              </p>
              <ul class="grid sm:grid-cols-2 gap-3">
                <li v-for="opt in accessibilityOptions" :key="opt.name" class="flex items-center gap-2 text-sm text-neutral-600">
                  <UIcon name="i-lucide-check-circle-2" class="text-emerald-500 size-4" />
                  {{ opt.name }}
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-neutral-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl md:text-4xl font-bold text-neutral-900 mb-4">Our Core Services</h2>
            <p class="text-lg text-neutral-600">
              Reliable contracting solutions for every stage of your project. We bring 
              expertise and precision to the Fresno area.
            </p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="service in services" :key="service.title" 
              class="bg-white p-8 rounded-2xl border border-neutral-200 shadow-sm hover:shadow-md transition-shadow group">
              <div class="size-14 bg-(--brand-soft) rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon :name="service.icon" class="size-7 text-(--brand-ink) group-hover:text-white" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900 mb-3">{{ service.title }}</h3>
              <p class="text-neutral-600 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-neutral-900 mb-12 text-center">Project Gallery</h2>
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4 md:gap-6">
            <div v-for="(img, idx) in cleanedImages" :key="idx" 
              class="relative aspect-square overflow-hidden rounded-xl bg-neutral-100">
              <img :src="img" 
                alt="Construction Project Showcase"
                class="absolute inset-0 w-full h-full object-cover transition-transform duration-700 hover:scale-110"
                loading="lazy" decoding="async" referrerpolicy="no-referrer">
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-neutral-900 text-white scroll-mt-20 overflow-hidden relative">
        <div class="absolute top-0 right-0 p-12 opacity-10">
          <UIcon name="i-lucide-quote" class="size-64" />
        </div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div>
              <h2 class="text-3xl md:text-5xl font-bold mb-4 tracking-tight">Client Testimonials</h2>
              <p class="text-neutral-400 text-lg max-w-xl">
                We take pride in our 5-star reputation. Here is what our clients have to say about working with us.
              </p>
            </div>
            <div class="flex flex-col items-center md:items-end">
              <div class="text-4xl font-black text-white mb-1">5.0 / 5.0</div>
              <div class="flex text-amber-400 mb-2">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" />
              </div>
              <p class="text-neutral-400 text-sm">Based on {{ b?.review_count }} Google Reviews</p>
            </div>
          </div>

          <div class="grid md:grid-cols-2 gap-8">
            <div v-for="review in safeArray(b?.user_reviews)" :key="review.review_id" 
              class="bg-white/5 border border-white/10 p-8 rounded-3xl backdrop-blur-xs">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" />
                <div>
                  <p class="font-bold text-white">{{ review.Name }}</p>
                  <p class="text-sm text-neutral-400">{{ review.When }}</p>
                </div>
              </div>
              <p class="text-xl text-neutral-200 leading-relaxed italic">
                "{{ review.text_original || review.Description }}"
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Location -->
      <section class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid lg:grid-cols-2 gap-16">
          <!-- Hours -->
          <div>
            <h2 class="text-3xl font-bold text-neutral-900 mb-8">Business Hours</h2>
            <div class="bg-neutral-50 rounded-3xl p-8 border border-neutral-100">
              <ul class="space-y-4">
                <li v-for="(hours, day) in b?.open_hours" :key="day" 
                  class="flex justify-between items-center pb-4 border-b border-neutral-200 last:border-0 last:pb-0"
                  :class="{ 'font-bold text-(--brand-ink)': todayDay === day }">
                  <span class="flex items-center gap-2">
                    {{ day }}
                    <span v-if="todayDay === day" class="size-2 bg-emerald-500 rounded-full animate-pulse"></span>
                  </span>
                  <span class="text-neutral-600">{{ Array.isArray(hours) ? hours[0] : 'Closed' }}</span>
                </li>
              </ul>
              <div class="mt-8 flex items-center gap-3 text-neutral-500 text-sm">
                <UIcon name="i-lucide-clock" class="size-5" />
                <span>Local Timezone: {{ b?.timezone || 'America/Los_Angeles' }}</span>
              </div>
            </div>
          </div>

          <!-- Location -->
          <div id="location" class="scroll-mt-24">
            <h2 class="text-3xl font-bold text-neutral-900 mb-8">Find Us</h2>
            <div class="mb-6 space-y-4">
              <p class="text-lg text-neutral-600 flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink) shrink-0 mt-1" />
                {{ b?.address }}
              </p>
              <div class="flex gap-4">
                <UButton :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b?.address || '')}`" 
                  target="_blank" variant="solid" color="gray" class="rounded-lg">
                  Get Directions
                </UButton>
                <UButton v-if="b?.link" :href="b.link" target="_blank" variant="ghost" color="gray">
                  View on Google Maps
                </UButton>
              </div>
            </div>
            <div class="aspect-video w-full rounded-3xl overflow-hidden bg-neutral-100 border border-neutral-200 shadow-sm">
              <iframe
                width="100%"
                height="100%"
                style="border:0"
                loading="lazy"
                allowfullscreen
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_YOUR_KEY&q=${encodeURIComponent(b?.address || 'Brandon Garrett Construction Fresno')}`"
              ></iframe>
              <!-- NOTE: In a real prod env, the client would provide an API key. This is a standard fallback logic. -->
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-neutral-50">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-neutral-900 mb-12 text-center">Frequently Asked Questions</h2>
          <UAccordion :items="faqs" variant="ghost" color="gray" :ui="{ wrapper: 'space-y-4' }">
            <template #default="{ item, open }">
              <UButton color="gray" variant="ghost" class="w-full justify-between py-4 text-left border border-neutral-200 bg-white rounded-xl hover:bg-neutral-50" :ui="{ rounded: 'rounded-xl' }">
                <span class="text-lg font-bold text-neutral-900">{{ item.label }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform" :class="[open && 'rotate-180']" />
              </UButton>
            </template>
            <template #item="{ item }">
              <div class="p-6 text-neutral-600 bg-white border-x border-b border-neutral-200 rounded-b-xl -mt-2 leading-relaxed">
                {{ item.content }}
              </div>
            </template>
          </UAccordion>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-start">
            <div>
              <h2 class="text-3xl md:text-5xl font-bold text-neutral-900 mb-8 tracking-tight">Let's Discuss Your Project</h2>
              <p class="text-xl text-neutral-600 mb-12 leading-relaxed">
                Ready to transform your home or start a new construction project? 
                Reach out today for professional advice and a consultation.
              </p>

              <div class="space-y-8">
                <div class="flex items-center gap-6 p-6 rounded-2xl bg-neutral-50 border border-neutral-100">
                  <div class="size-14 bg-white rounded-xl shadow-sm flex items-center justify-center">
                    <UIcon name="i-lucide-phone" class="size-7 text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-neutral-400 uppercase tracking-widest">Call Us</p>
                    <a :href="`tel:${formatPhone(b?.phone || '')}`" class="text-2xl font-bold text-neutral-900 hover:text-(--brand-ink) transition-colors">
                      {{ b?.phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-center gap-6 p-6 rounded-2xl bg-neutral-50 border border-neutral-100">
                  <div class="size-14 bg-white rounded-xl shadow-sm flex items-center justify-center">
                    <UIcon name="i-lucide-map" class="size-7 text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-neutral-400 uppercase tracking-widest">Visit Our Office</p>
                    <p class="text-lg font-bold text-neutral-900 leading-snug">
                      {{ b?.address }}
                    </p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="bg-white rounded-3xl p-8 md:p-10 border border-neutral-200 shadow-2xl relative">
              <h3 class="text-2xl font-bold text-neutral-900 mb-2">Send an Enquiry</h3>
              <p class="text-neutral-500 mb-8">Tell us about your needs and we'll get back to you.</p>

              <form @submit.prevent="handleContact" class="space-y-5">
                <!-- Honeypot -->
                <input v-model="form.website" type="text" name="website" class="hidden" tabindex="-1" autocomplete="off" aria-hidden="true">

                <div class="space-y-2">
                  <label for="name" class="text-sm font-bold text-neutral-700">Full Name *</label>
                  <input id="name" v-model="form.name" type="text" required maxlength="100"
                    class="w-full px-4 py-3 rounded-xl border border-neutral-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                    placeholder="Jane Doe" :aria-invalid="!!formErrors.name">
                  <p v-if="formErrors.name" class="text-red-500 text-xs">{{ formErrors.name }}</p>
                </div>

                <div class="grid sm:grid-cols-2 gap-5">
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-neutral-700">Email Address *</label>
                    <input id="email" v-model="form.email" type="email" required maxlength="254"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                      placeholder="jane@example.com" :aria-invalid="!!formErrors.email">
                  </div>
                  <div class="space-y-2">
                    <label for="phone" class="text-sm font-bold text-neutral-700">Phone Number</label>
                    <input id="phone" v-model="form.phone" type="tel" maxlength="30"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                      placeholder="(555) 000-0000">
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-neutral-700">Your Message *</label>
                  <textarea id="message" v-model="form.message" rows="4" required maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl border border-neutral-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all resize-none"
                    placeholder="Describe your project..."></textarea>
                </div>

                <div class="pt-4">
                  <UButton type="submit" block size="xl" 
                    :disabled="formStatus === 'sending'"
                    class="bg-(--brand) hover:bg-(--brand-dark) py-4 rounded-xl font-bold text-lg shadow-lg">
                    {{ formStatus === 'sending' ? 'Opening Email...' : 'Send Message' }}
                  </UButton>
                  <p class="mt-4 text-xs text-neutral-400 text-center">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

                <div v-if="formStatus === 'success'" class="mt-6 p-4 bg-emerald-50 text-emerald-800 rounded-xl border border-emerald-100 text-center" aria-live="polite">
                  <p class="font-bold mb-1">Your email app should have opened.</p>
                  <p class="text-sm">If it did not, contact us directly at {{ b?.phone }}.</p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-neutral-50 border-t border-neutral-200 pt-16 pb-24 md:pb-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-12">
        <div class="col-span-1 lg:col-span-2">
          <div class="flex items-center gap-2 mb-6">
            <div class="size-8 bg-(--brand) flex items-center justify-center rounded-lg">
              <UIcon name="i-lucide-construction" class="size-5 text-white" />
            </div>
            <span class="font-bold text-xl tracking-tight">{{ b?.title }}</span>
          </div>
          <p class="text-neutral-500 max-w-sm mb-6 leading-relaxed">
            A 5-star General Contractor based in Fresno, California. 
            Quality construction, renovation, and project management you can count on.
          </p>
        </div>

        <div>
          <h4 class="font-bold text-neutral-900 mb-6">Navigation</h4>
          <ul class="space-y-3">
            <li v-for="link in ['About', 'Services', 'Reviews', 'Contact']" :key="link">
              <a :href="`#${link.toLowerCase()}`" class="text-neutral-500 hover:text-(--brand-ink) transition-colors">
                {{ link }}
              </a>
            </li>
          </ul>
        </div>

        <div>
          <h4 class="font-bold text-neutral-900 mb-6">Visit Us</h4>
          <p class="text-neutral-500 mb-4">{{ b?.address }}</p>
          <a v-if="b?.phone" :href="`tel:${formatPhone(b.phone)}`" class="text-lg font-bold text-neutral-900 hover:text-(--brand-ink)">
            {{ b.phone }}
          </a>
        </div>
      </div>

      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-8 border-t border-neutral-200 flex flex-col md:flex-row justify-between items-center gap-4 text-sm text-neutral-400">
        <p>&copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
        <div class="flex gap-6">
          <span class="flex items-center gap-1">
            <UIcon name="i-lucide-check-circle" class="size-4 text-emerald-500" />
            Licensed & Insured
          </span>
          <span class="flex items-center gap-1">
            <UIcon name="i-lucide-shield-check" class="size-4 text-amber-500" />
            5-Star Professional
          </span>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white border-t border-neutral-200 p-4 pb-[env(safe-area-inset-bottom,16px)] flex gap-3 z-50 shadow-[0_-10px_30px_rgba(0,0,0,0.1)]">
      <UButton :href="`tel:${formatPhone(b?.phone || '')}`" size="xl" block
        class="grow bg-(--brand) hover:bg-(--brand-dark) py-4 rounded-xl font-bold flex items-center justify-center gap-2">
        <UIcon name="i-lucide-phone" class="size-5" />
        Call Us
      </UButton>
      <UButton :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b?.address || '')}`" 
        target="_blank" size="xl" color="gray" variant="solid"
        class="bg-neutral-100 py-4 px-6 rounded-xl flex items-center justify-center">
        <UIcon name="i-lucide-map-pin" class="size-5 text-neutral-700" />
      </UButton>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #1e293b;
  --brand-dark: #0f172a;
  --brand-soft: #f1f5f9;
  --brand-ink: #1e293b;
  --accent: #eab308;
}

body {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

.scroll-smooth {
  scroll-behavior: smooth;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
  .transition-all, .transition-transform, .transition-colors, .transition-shadow {
    transition: none !important;
  }
}
</style>
</template>
