<script setup lang="ts">
/**
 * Friends law firm | Professional Landing Page
 * Created with Nuxt 4, Tailwind v4, and Nuxt UI.
 * Archetype: Legal/Professional Services (Tax Consultant)
 */

import { computed, ref, onMounted } from 'vue'
import { 
  definePageMeta, 
  useFetch, 
  useHead, 
  useSeoMeta, 
  defineOgImage, 
  useSchemaOrg, 
  defineLocalBusiness 
} from '#imports'

// Mandatory Page Metadata
definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching & Normalization ---
const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null,
  // Attempt fallback if absolute path fails in some environments
  onResponseError: () => useFetch('api/info.json')
})

const b = computed(() => rawData.value || {})

// Helper functions for safe data access
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const result = val.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// --- SEO & Metadata ---
const businessTitle = computed(() => cleanString(b.value?.title) || 'Friends law firm')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Tax consultant')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Lahore')
const seoTitle = computed(() => `${businessTitle.value} | ${businessCategory.value} in ${city.value}`)
const seoDesc = computed(() => {
  const desc = cleanString(b.value?.description)
  if (desc) return desc.slice(0, 160)
  return `Expert tax filing, corporate registration, and legal consulting services at ${businessTitle.value} in ${city.value}. Professional tax attorneys dealing with income and sales tax.`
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
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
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

// Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: businessTitle.value,
    address: {
      streetAddress: cleanString(b.value?.complete_address?.street),
      addressLocality: cleanString(b.value?.complete_address?.city),
      addressRegion: cleanString(b.value?.complete_address?.state),
      postalCode: cleanString(b.value?.complete_address?.postal_code),
      addressCountry: cleanString(b.value?.complete_address?.country) || 'PK'
    },
    telephone: cleanString(b.value?.phone),
    geo: {
      latitude: safeNumber(b.value?.latitude),
      longitude: safeNumber(b.value?.longitude ?? b.value?.longtitude)
    },
    rating: {
      ratingValue: b.value?.review_rating || 5,
      ratingCount: b.value?.review_count || 0
    }
  })
])

// --- State Management ---
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  // Respect business timezone Asia/Karachi
  const now = new Date()
  const dayName = new Intl.DateTimeFormat('en-US', { 
    weekday: 'long', 
    timeZone: b.value?.timezone || 'Asia/Karachi' 
  }).format(now)
  todayDay.value = dayName
})

// --- Logic & Handlers ---
const navLinks = computed(() => {
  const links = [
    { label: 'Services', href: '#services' },
    { label: 'About', href: '#about' }
  ]
  if (safeArray(b.value?.user_reviews).length > 0) links.push({ label: 'Reviews', href: '#reviews' })
  if (b.value?.open_hours) links.push({ label: 'Hours', href: '#hours' })
  links.push({ label: 'Contact', href: '#contact' })
  return links
})

const handleFormSubmit = () => {
  if (contactForm.value.website) {
    // Honeypot caught a bot
    formStatus.value = 'success'
    return
  }

  if (!contactForm.value.name || !contactForm.value.email || !contactForm.value.message) {
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'
  
  const recipient = cleanString(b.value?.emails?.[0]) || 'info@friendslawfirm.example'
  const subject = encodeURIComponent(`Enquiry from ${contactForm.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.value.name}\n` +
    `Email: ${contactForm.value.email}\n` +
    `Phone: ${contactForm.value.phone || 'Not provided'}\n\n` +
    `Message:\n${contactForm.value.message}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  // Open email client
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

// Maps & Directions
const mapUrl = computed(() => {
  const lat = safeNumber(b.value?.latitude)
  const lng = safeNumber(b.value?.longitude ?? b.value?.longtitude)
  const addr = encodeURIComponent(cleanString(b.value?.address))
  
  if (lat && lng) return `https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_ACTUAL_KEY_IF_NEEDED&q=${lat},${lng}`
  return `https://www.google.com/maps?q=${addr}&output=embed`
})

const directionsUrl = computed(() => {
  const lat = safeNumber(b.value?.latitude)
  const lng = safeNumber(b.value?.longitude ?? b.value?.longtitude)
  if (lat && lng) return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(cleanString(b.value?.address))}`
})

const isImgError = ref(new Set())
const handleImgError = (url: string) => { isImgError.value.add(url) }

// Cleaned Reviews
const displayReviews = computed(() => {
  return safeArray(b.value?.user_reviews)
    .filter(r => r && (cleanString(r.Description) || cleanString(r.text_original)))
    .slice(0, 6)
})

// Logic for Hours Highlighting
const isToday = (day: string) => todayDay.value === day
</script>

<template>
  <div 
    class="min-h-dvh bg-white text-slate-900 font-sans selection:bg-indigo-100"
    style="
      --brand: #1e3a8a; 
      --brand-dark: #172554; 
      --brand-soft: #eff6ff; 
      --brand-ink: #1e3a8a;
    "
  >
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-20 flex items-center justify-between" aria-label="Main Navigation">
        <div class="flex items-center gap-2">
          <span class="text-xl font-bold tracking-tight text-(--brand-ink)">
            {{ businessTitle }}
          </span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a 
            v-for="link in navLinks" 
            :key="link.href" 
            :href="link.href"
            class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors"
          >
            {{ link.label }}
          </a>
          <UButton 
            :to="`tel:${b?.phone}`"
            size="lg"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold shadow-sm transition-all"
          >
            Call Now
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button 
          @click="toggleMenu"
          class="md:hidden p-2 text-slate-600 focus:outline-hidden"
          aria-label="Toggle Menu"
          :aria-expanded="isMenuOpen"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" class="md:hidden bg-white border-b border-slate-100 absolute w-full left-0 z-40">
          <div class="px-4 pt-2 pb-6 space-y-1">
            <a 
              v-for="link in navLinks" 
              :key="link.href" 
              :href="link.href"
              @click="closeMenu"
              class="block px-3 py-3 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-lg"
            >
              {{ link.label }}
            </a>
            <div class="pt-4">
              <UButton 
                block
                :to="`tel:${b?.phone}`"
                size="xl"
                class="bg-(--brand) hover:bg-(--brand-dark) text-white"
              >
                Call {{ b?.phone }}
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative pt-12 pb-20 lg:pt-24 lg:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 relative z-10">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="text-center lg:text-left space-y-8">
              <div class="inline-flex items-center gap-2 px-3 py-1 bg-(--brand-soft) rounded-full border border-blue-100">
                <UBadge color="primary" variant="subtle" class="rounded-full">{{ businessCategory }}</UBadge>
                <span class="text-xs font-semibold text-(--brand-ink) flex items-center gap-1">
                  <UIcon name="i-lucide-star" class="size-3 fill-current" />
                  {{ b?.review_rating }} Rating
                </span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-7xl font-extrabold text-slate-900 tracking-tight text-balance leading-[1.1]">
                {{ businessTitle }}
              </h1>

              <p class="text-lg sm:text-xl text-slate-600 max-w-2xl mx-auto lg:mx-0 text-pretty leading-relaxed">
                Expert Tax Consultants in Lahore. Dedicated to simplifying your tax filing, corporate registration, and legal compliance needs with precision and integrity.
              </p>

              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
                <UButton 
                  size="xl" 
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white px-10 py-4 shadow-lg shadow-blue-900/10"
                  icon="i-lucide-phone"
                  :to="`tel:${b?.phone}`"
                >
                  Get Free Consultation
                </UButton>
                <UButton 
                  size="xl" 
                  variant="outline" 
                  class="border-slate-200 text-slate-700 px-10 py-4 hover:bg-slate-50"
                  icon="i-lucide-map-pin"
                  href="#contact"
                >
                  Visit Office
                </UButton>
              </div>
            </div>

            <div class="relative lg:block hidden">
              <div class="absolute -top-12 -right-12 size-64 bg-blue-50 rounded-full mix-blend-multiply filter blur-3xl opacity-70 animate-pulse"></div>
              <div class="relative rounded-3xl overflow-hidden shadow-2xl border-8 border-white">
                <img 
                  v-if="b?.thumbnail && !isImgError.has(b.thumbnail)"
                  :src="b.thumbnail" 
                  :alt="businessTitle"
                  class="w-full aspect-[4/5] object-cover"
                  fetchpriority="high"
                  @error="handleImgError(b.thumbnail)"
                />
                <div v-else class="w-full aspect-[4/5] bg-(--brand-soft) flex items-center justify-center">
                  <UIcon name="i-lucide-scale" class="size-24 text-(--brand-ink) opacity-20" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">Our Professional Services</h2>
            <p class="text-lg text-slate-600">Comprehensive legal and tax solutions for individuals and businesses in Lahore.</p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-8">
            <div 
              v-for="(service, idx) in [
                { title: 'Tax Filing', desc: 'Expert assistance in Income Tax and Sales Tax filing for individuals and firms.', icon: 'i-lucide-file-text' },
                { title: 'Business Registration', desc: 'Seamless registration of firms, AOPs, companies, and NGOs.', icon: 'i-lucide-briefcase' },
                { title: 'Trademark & IP', desc: 'Secure your brand identity with professional trademark registration.', icon: 'i-lucide-shield-check' },
                { title: 'Corporate Legal', desc: 'Ongoing corporate filing and compliance services for your company.', icon: 'i-lucide-gavel' }
              ]" 
              :key="idx"
              class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow group"
            >
              <div class="size-12 bg-(--brand-soft) rounded-xl flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon :name="service.icon" class="size-6 text-(--brand-ink)" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ service.title }}</h3>
              <p class="text-slate-600 text-sm leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About / Attributes -->
      <section id="about" class="py-24 scroll-mt-20 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="space-y-8">
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 leading-tight">Expert Tax Solutions and Legal Advice</h2>
              <div class="space-y-6 text-lg text-slate-600 leading-relaxed">
                <p>
                  Located in the heart of Anarkali Bazaar, Lahore, <strong>{{ businessTitle }}</strong> has established itself as a trusted partner for tax and legal matters. We specialize in navigating the complexities of Pakistan's tax laws to provide you with peace of mind.
                </p>
                <p>
                  Reviewers frequently highlight our "expert handling" of difficult tax matters, transforming what is often described as a "big headache" into a simple, hassle-free process.
                </p>
              </div>
              
              <div class="grid grid-cols-2 gap-4">
                <div class="flex items-start gap-3">
                  <div class="mt-1 text-green-600"><UIcon name="i-lucide-check-circle" class="size-5" /></div>
                  <span class="text-slate-700 font-medium">Income Tax Specialist</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="mt-1 text-green-600"><UIcon name="i-lucide-check-circle" class="size-5" /></div>
                  <span class="text-slate-700 font-medium">Corporate Registration</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="mt-1 text-green-600"><UIcon name="i-lucide-check-circle" class="size-5" /></div>
                  <span class="text-slate-700 font-medium">Sales Tax Services</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="mt-1 text-green-600"><UIcon name="i-lucide-check-circle" class="size-5" /></div>
                  <span class="text-slate-700 font-medium">Trade Mark Services</span>
                </div>
              </div>
            </div>

            <div class="relative">
              <div class="aspect-square bg-slate-100 rounded-3xl flex items-center justify-center p-12 overflow-hidden">
                <UIcon name="i-lucide-landmark" class="size-48 text-slate-200" />
                <div class="absolute inset-0 bg-linear-to-tr from-(--brand)/10 to-transparent"></div>
              </div>
              <div class="absolute -bottom-8 -left-8 bg-white p-8 rounded-2xl shadow-xl border border-slate-100">
                <div class="flex items-center gap-4">
                  <div class="size-14 bg-amber-100 rounded-full flex items-center justify-center">
                    <UIcon name="i-lucide-award" class="size-8 text-amber-600" />
                  </div>
                  <div>
                    <div class="text-2xl font-bold text-slate-900">{{ b?.review_rating }}/5</div>
                    <div class="text-sm text-slate-500">From {{ b?.review_count }} Satisfied Clients</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section v-if="displayReviews.length > 0" id="reviews" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-8 mb-16">
            <div class="space-y-4">
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">Client Feedback</h2>
              <p class="text-lg text-slate-600">What our clients say about our tax and legal consultancy services.</p>
            </div>
            <UButton 
              :to="b?.link" 
              target="_blank" 
              variant="outline"
              class="border-slate-200 text-slate-700"
              icon="i-lucide-external-link"
            >
              View All Reviews
            </UButton>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <article 
              v-for="review in displayReviews" 
              :key="review.review_id"
              class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 flex flex-col h-full"
            >
              <div class="flex items-center gap-4 mb-6">
                <UAvatar 
                  :src="review.ProfilePicture" 
                  :alt="review.Name"
                  size="lg"
                  class="bg-(--brand-soft) text-(--brand-ink) font-bold"
                />
                <div>
                  <h4 class="font-bold text-slate-900">{{ review.Name || 'Verified Client' }}</h4>
                  <div class="flex text-amber-400 gap-0.5">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3 fill-current" />
                  </div>
                </div>
              </div>
              <p class="text-slate-600 text-sm leading-relaxed mb-6 italic">
                "{{ review.text_translated || review.text_original || review.Description }}"
              </p>
              <div class="mt-auto pt-4 border-t border-slate-50 flex items-center justify-between text-xs text-slate-400">
                <span>{{ review.source || 'Google Review' }}</span>
                <span>{{ review.When }}</span>
              </div>
            </article>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="hours" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Business Hours -->
            <div class="space-y-12">
              <div class="space-y-4">
                <h2 class="text-3xl font-bold text-slate-900">Office Hours</h2>
                <p class="text-slate-600">Visit us during our working hours for professional guidance.</p>
              </div>
              
              <div v-if="b?.open_hours" class="divide-y divide-slate-100 bg-slate-50 rounded-3xl p-8 border border-slate-100">
                <div 
                  v-for="(times, day) in b.open_hours" 
                  :key="day" 
                  class="flex items-center justify-between py-4 first:pt-0 last:pb-0"
                  :class="{ 'opacity-50': times?.[0] === 'Closed' }"
                >
                  <span class="font-semibold text-slate-700 flex items-center gap-2">
                    <span v-if="isToday(day as string)" class="size-2 bg-green-500 rounded-full animate-pulse"></span>
                    {{ day }}
                  </span>
                  <span 
                    class="text-sm px-4 py-1 rounded-full font-medium"
                    :class="isToday(day as string) ? 'bg-(--brand) text-white' : 'bg-white text-slate-600'"
                  >
                    {{ Array.isArray(times) ? times[0] : times || 'Closed' }}
                  </span>
                </div>
              </div>
            </div>

            <!-- Location & Map -->
            <div class="space-y-8">
              <div class="space-y-4">
                <h2 class="text-3xl font-bold text-slate-900">Location</h2>
                <div class="flex items-start gap-3 text-lg text-slate-600">
                  <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink) shrink-0 mt-1" />
                  <address class="not-italic">{{ b?.address }}</address>
                </div>
              </div>

              <div class="rounded-3xl overflow-hidden shadow-xl border border-slate-100 bg-slate-100 aspect-video relative group">
                <iframe
                  :src="mapUrl"
                  class="w-full h-full grayscale-[0.2] contrast-[1.1]"
                  style="border:0;"
                  allowfullscreen=""
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Business Location Map"
                ></iframe>
                <div class="absolute inset-0 bg-black/5 opacity-0 group-hover:opacity-100 transition-opacity pointer-events-none"></div>
                <div class="absolute bottom-4 right-4">
                  <UButton 
                    :href="directionsUrl" 
                    target="_blank"
                    class="bg-white text-slate-900 hover:bg-slate-50 font-bold shadow-lg"
                    icon="i-lucide-navigation"
                  >
                    Open in Maps
                  </UButton>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-slate-900 text-white scroll-mt-20">
        <div class="max-w-4xl mx-auto px-4 sm:px-6">
          <div class="text-center mb-16 space-y-4">
            <h2 class="text-3xl font-bold">Frequently Asked Questions</h2>
            <p class="text-slate-400">Everything you need to know about our services.</p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(faq, fIdx) in [
                { q: 'What tax services do you offer?', a: `We provide comprehensive tax filing for income tax, sales tax, and corporate tax, along with business registrations like AOP, NGOs, and firm registrations.` },
                { q: 'Do I need an appointment?', a: 'While we welcome walk-ins during office hours, we recommend calling +92 304 0028261 to ensure an expert is available for your specific case.' },
                { q: 'Where are you located?', a: `Our office is located at 12-A, Friends law firm, Lake, kapoorthala house, old road, Anarkali Bazaar, Lahore.` },
                { q: 'Can you help with business registration?', a: 'Yes, we specialize in the registration of firms, companies, trade marks, and NGOs in Pakistan.' }
              ]" 
              :key="fIdx"
              class="group bg-white/5 rounded-2xl border border-white/10 overflow-hidden"
            >
              <summary class="flex items-center justify-between p-6 cursor-pointer font-bold list-none group-open:bg-white/10">
                {{ faq.q }}
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="p-6 text-slate-300 leading-relaxed border-t border-white/10">
                {{ faq.a }}
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Contact Info -->
            <div class="space-y-12">
              <div class="space-y-4">
                <h2 class="text-3xl sm:text-4xl font-bold text-slate-900">Get in Touch</h2>
                <p class="text-lg text-slate-600">Ready to resolve your tax matters? Reach out to our experts today.</p>
              </div>

              <div class="space-y-8">
                <div class="flex items-center gap-6">
                  <div class="size-14 bg-(--brand-soft) rounded-2xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone-call" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <div class="text-sm font-semibold text-slate-500 uppercase tracking-wider">Call Us Directly</div>
                    <a :href="`tel:${b?.phone}`" class="text-xl font-bold text-slate-900 hover:text-(--brand-ink) transition-colors">{{ b?.phone }}</a>
                  </div>
                </div>

                <div v-if="b?.emails?.[0]" class="flex items-center gap-6">
                  <div class="size-14 bg-(--brand-soft) rounded-2xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-mail" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <div class="text-sm font-semibold text-slate-500 uppercase tracking-wider">Email Us</div>
                    <a :href="`mailto:${b?.emails[0]}`" class="text-xl font-bold text-slate-900 hover:text-(--brand-ink) transition-colors">{{ b?.emails[0] }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-6">
                  <div class="size-14 bg-(--brand-soft) rounded-2xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <div class="text-sm font-semibold text-slate-500 uppercase tracking-wider">Our Address</div>
                    <div class="text-xl font-bold text-slate-900">{{ b?.address }}</div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Form -->
            <div class="bg-white p-8 sm:p-12 rounded-3xl shadow-2xl shadow-slate-200/50 border border-slate-100">
              <form @submit.prevent="handleFormSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="contactForm.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="space-y-2">
                  <label for="name" class="block text-sm font-bold text-slate-700">Full Name *</label>
                  <input 
                    id="name" 
                    v-model="contactForm.name" 
                    required 
                    maxlength="100"
                    placeholder="Advocate Irfan"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all bg-slate-50 focus:bg-white"
                  />
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-bold text-slate-700">Email Address *</label>
                    <input 
                      id="email" 
                      type="email" 
                      v-model="contactForm.email" 
                      required 
                      maxlength="254"
                      placeholder="email@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all bg-slate-50 focus:bg-white"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="phone" class="block text-sm font-bold text-slate-700">Phone Number</label>
                    <input 
                      id="phone" 
                      type="tel" 
                      v-model="contactForm.phone" 
                      maxlength="30"
                      placeholder="+92 300 ..."
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all bg-slate-50 focus:bg-white"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-bold text-slate-700">Message *</label>
                  <textarea 
                    id="message" 
                    v-model="contactForm.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    placeholder="Tell us about your tax or legal query..."
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all bg-slate-50 focus:bg-white resize-none"
                  ></textarea>
                </div>

                <UButton 
                  type="submit" 
                  block 
                  size="xl" 
                  :loading="formStatus === 'sending'"
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 shadow-lg shadow-blue-900/20"
                >
                  Prepare Enquiry Email
                </UButton>

                <p class="text-xs text-center text-slate-400">
                  This form opens your email app with your message ready to send.
                </p>

                <div v-if="formStatus === 'success'" aria-live="polite" class="p-4 bg-green-50 border border-green-100 rounded-xl text-green-700 text-sm flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle" class="size-5 shrink-0" />
                  <p>Your email client should have opened. If not, please send your message directly to our office email or call us.</p>
                </div>
                
                <div v-if="formStatus === 'error'" aria-live="polite" class="p-4 bg-red-50 border border-red-100 rounded-xl text-red-700 text-sm flex items-start gap-3">
                  <UIcon name="i-lucide-alert-circle" class="size-5 shrink-0" />
                  <p>Please complete all required fields correctly.</p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-20 pb-10 border-t border-white/5">
      <div class="max-w-7xl mx-auto px-4 sm:px-6">
        <div class="grid lg:grid-cols-4 gap-12 mb-16">
          <div class="lg:col-span-2 space-y-6">
            <div class="text-2xl font-bold">{{ businessTitle }}</div>
            <p class="text-slate-400 max-w-sm">
              Your professional partner for all tax filing and legal consultancy needs in Lahore. Expert advice with a commitment to excellence and client satisfaction.
            </p>
          </div>
          
          <div>
            <h4 class="font-bold mb-6 text-slate-200">Quick Links</h4>
            <ul class="space-y-4 text-slate-400">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="hover:text-white transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold mb-6 text-slate-200">Contact</h4>
            <ul class="space-y-4 text-slate-400 text-sm">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 text-slate-600 shrink-0" />
                {{ b?.address }}
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-5 text-slate-600 shrink-0" />
                {{ b?.phone }}
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-white/5 flex flex-col md:flex-row justify-between items-center gap-4 text-sm text-slate-500">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="hover:text-white transition-colors">Google Maps</a>
            <a v-if="b?.web_site" :href="b.web_site" target="_blank" rel="noopener noreferrer" class="hover:text-white transition-colors">Official Website</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Sticky Mobile Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-slate-100 p-3 pb-[calc(12px+env(safe-area-inset-bottom))] shadow-2xl flex gap-3">
      <UButton 
        block
        size="xl"
        :to="`tel:${b?.phone}`"
        class="grow bg-(--brand) hover:bg-(--brand-dark) text-white font-bold"
        icon="i-lucide-phone"
      >
        Call
      </UButton>
      <UButton 
        block
        size="xl"
        variant="outline"
        :to="directionsUrl"
        target="_blank"
        class="grow border-slate-200 text-slate-700 font-bold"
        icon="i-lucide-map"
      >
        Directions
      </UButton>
    </div>
  </div>
</template>

<style>
/* Custom overrides for smooth typography */
body {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Ensure brand color works with Tailwind v4 var syntax */
:root {
  --brand: #1e3a8a;
  --brand-dark: #172554;
  --brand-soft: #eff6ff;
  --brand-ink: #1e3a8a;
}
</style>
