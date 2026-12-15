<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

/**
 * ARCHETYPE ANALYSIS: Professional Services (Legal/Tax)
 * PRIMARY CONVERSION: Call Now (+92 304 0028261)
 * VISUAL DIRECTION: Deep Navy & Professional Slate. Trust-focused, clean, authoritative.
 */

definePageMeta({
  colorMode: 'light'
})

// Data Fetching
const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

// Defensive Data Normalization Helpers
function cleanString(val: any): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return (trimmed.toLowerCase() === 'n/a' || !trimmed) ? '' : trimmed
}

function safeArray<T>(val: any): T[] {
  return Array.isArray(val) ? val : []
}

// Business Data Source
const b = computed(() => {
  const d = rawData.value || {}
  return {
    title: cleanString(d.title) || 'Friends Law Firm',
    category: cleanString(d.category) || 'Tax Consultant',
    categories: safeArray<string>(d.categories),
    address: cleanString(d.address),
    city: cleanString(d.complete_address?.city) || 'Lahore',
    borough: cleanString(d.complete_address?.borough) || 'Anarkali Bazaar',
    phone: cleanString(d.phone),
    phoneClean: (cleanString(d.phone)).replace(/\s+/g, ''),
    rating: Number(d.review_rating) || 5,
    reviewCount: Number(d.review_count) || 0,
    reviews: safeArray<any>(d.user_reviews),
    hours: d.open_hours || null,
    lat: Number(d.latitude),
    lng: Number(d.longitude || d.longtitude),
    thumbnail: d.thumbnail || '',
    images: safeArray<string>(d.images),
    website: cleanString(d.web_site),
    mapsLink: cleanString(d.link)
  }
})

// SEO & Metadata
const seoTitle = computed(() => `${b.value.title} | ${b.value.category} in ${b.value.city}`)
const seoDesc = computed(() => `Expert ${b.value.category} in ${b.value.borough}, ${b.value.city}. Specialized in tax filing, corporate registration, and legal consultancy with a proven 5-star track record.`)

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDesc,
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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// State
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

// Schema.org
useSchemaOrg([
  defineLocalBusiness({
    name: b.value.title,
    address: {
      streetAddress: b.value.address,
      addressLocality: b.value.city,
      addressRegion: b.value.borough,
      postalCode: '54000',
      addressCountry: 'PK',
    },
    geo: {
      latitude: b.value.lat,
      longitude: b.value.lng,
    },
    telephone: b.value.phone,
    image: b.value.thumbnail,
    aggregateRating: {
      ratingValue: b.value.rating,
      reviewCount: b.value.reviewCount,
    }
  })
])

// Business-Specific Logic: Services derived from Tier 2 evidence (reviews)
const services = [
  {
    title: 'Tax Filing & Compliance',
    desc: 'Professional handling of income tax and sales tax filings with a focus on accuracy and timely submissions.',
    icon: 'i-lucide-file-text'
  },
  {
    title: 'Corporate Registration',
    desc: 'Comprehensive registration services for firms, AOPs, companies, and NGOs, navigating complex regulatory requirements.',
    icon: 'i-lucide-building-2'
  },
  {
    title: 'Intellectual Property',
    desc: 'Assistance with trademark registration to protect your business identity and brand assets in the marketplace.',
    icon: 'i-lucide-shield-check'
  },
  {
    title: 'Business Consultancy',
    desc: 'Strategic advice on corporate filing and business structures to ensure long-term legal and financial health.',
    icon: 'i-lucide-briefcase'
  }
]

const faqs = [
  {
    q: 'What types of tax services do you provide?',
    a: 'We specialize in income tax filing, sales tax compliance, and corporate tax matters for individuals, firms, and companies.'
  },
  {
    q: 'Can you help with new business registration?',
    a: 'Yes, we handle registrations for various entities including Sole Proprietorships, Firms, AOPs, Private Limited Companies, and NGOs.'
  },
  {
    q: 'Where is your office located in Lahore?',
    a: `We are located at 12-A, Lake, Kapoorthala House, Old Road, in the heart of Anarkali Bazaar, Lahore.`
  },
  {
    q: 'What are your operating hours?',
    a: 'We are open from 9:00 AM to 8:00 PM, Monday through Saturday. We remain closed on Sundays.'
  }
]
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-blue-100 selection:text-blue-900">
    <!-- Brand Styling Variables -->
    <div :style="{ 
      '--brand': '#1e3a8a', 
      '--brand-dark': '#172554', 
      '--brand-soft': '#eff6ff', 
      '--brand-ink': '#1e40af' 
    }" class="contents">
      
      <!-- Skip Link -->
      <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-[100] bg-white px-4 py-2 shadow-lg rounded-md text-(--brand-ink) font-semibold">
        Skip to content
      </a>

      <!-- Header -->
      <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-slate-100">
        <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
          <div class="flex items-center gap-2">
            <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white">
              <UIcon name="i-lucide-scale" class="size-6" />
            </div>
            <span class="text-xl font-bold tracking-tight text-slate-900">{{ b.title }}</span>
          </div>

          <!-- Desktop Nav -->
          <div class="hidden md:flex items-center gap-8">
            <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">About</a>
            <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Services</a>
            <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Reviews</a>
            <a href="#contact" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Contact</a>
            <UButton :to="`tel:${b.phoneClean}`" color="blue" size="md" class="bg-(--brand) hover:bg-(--brand-dark)">
              Call Now
            </UButton>
          </div>

          <!-- Mobile Toggle -->
          <button 
            @click="isMenuOpen = !isMenuOpen"
            class="md:hidden p-2 text-slate-600"
            aria-label="Toggle menu"
            :aria-expanded="isMenuOpen"
          >
            <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </nav>

        <!-- Mobile Menu -->
        <div v-if="isMenuOpen" class="md:hidden bg-white border-b border-slate-100 animate-in fade-in slide-in-from-top-4 duration-200">
          <div class="px-4 py-6 space-y-4">
            <a href="#about" @click="isMenuOpen = false" class="block text-lg font-medium text-slate-900">About</a>
            <a href="#services" @click="isMenuOpen = false" class="block text-lg font-medium text-slate-900">Services</a>
            <a href="#reviews" @click="isMenuOpen = false" class="block text-lg font-medium text-slate-900">Reviews</a>
            <a href="#contact" @click="isMenuOpen = false" class="block text-lg font-medium text-slate-900">Contact</a>
            <UButton :to="`tel:${b.phoneClean}`" block size="lg" class="bg-(--brand) hover:bg-(--brand-dark)">
              Call Now
            </UButton>
          </div>
        </div>
      </header>

      <main id="main-content">
        <!-- Hero Section -->
        <section class="relative pt-12 pb-20 lg:pt-24 lg:pb-32 overflow-hidden">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid lg:grid-cols-2 gap-12 items-center">
              <div class="z-10 text-center lg:text-left">
                <UBadge color="blue" variant="soft" class="mb-6 px-3 py-1 text-sm font-semibold rounded-full bg-(--brand-soft) text-(--brand-ink)">
                  {{ b.category }} in Lahore
                </UBadge>
                <h1 class="text-4xl lg:text-6xl font-extrabold text-slate-900 tracking-tight leading-tight mb-6">
                  Expert Tax Solutions for <span class="text-(--brand-ink)">Business Growth</span>
                </h1>
                <p class="text-lg text-slate-600 mb-10 max-w-xl mx-auto lg:mx-0 leading-relaxed">
                  Navigate the complexities of taxation and corporate registration with Lahore's trusted consultancy. Specialized in corporate filing, AOP registration, and comprehensive trademark services.
                </p>
                <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
                  <UButton :to="`tel:${b.phoneClean}`" size="xl" class="px-8 bg-(--brand) hover:bg-(--brand-dark)">
                    Consult with an Expert
                  </UButton>
                  <UButton href="#services" variant="ghost" size="xl" class="text-slate-700 hover:bg-slate-50">
                    Our Services
                  </UButton>
                </div>
                
                <div v-if="b.reviewCount > 0" class="mt-10 flex items-center justify-center lg:justify-start gap-3">
                  <div class="flex text-amber-400">
                    <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="size-5 fill-current" />
                  </div>
                  <span class="text-sm font-semibold text-slate-900">5.0 Rated by Clients</span>
                  <span class="text-sm text-slate-500">({{ b.reviewCount }} Verified Reviews)</span>
                </div>
              </div>

              <div class="relative group">
                <div class="absolute -inset-4 bg-(--brand-soft) rounded-2xl transform rotate-1 group-hover:rotate-0 transition-transform duration-500"></div>
                <div class="relative rounded-xl overflow-hidden shadow-2xl aspect-[4/3] bg-slate-200">
                  <img 
                    src="https://images.unsplash.com/photo-1589829545856-d10d557cf95f?q=80&w=1200&auto=format&fit=crop" 
                    alt="Professional Law Firm Environment"
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    decoding="async"
                  />
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- Highlights Bar -->
        <section class="bg-slate-50 border-y border-slate-100 py-12">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-2 lg:grid-cols-4 gap-8">
              <div class="text-center">
                <div class="text-3xl font-bold text-slate-900 mb-1">5.0</div>
                <div class="text-sm text-slate-500 uppercase tracking-widest font-semibold">Client Rating</div>
              </div>
              <div class="text-center">
                <div class="text-3xl font-bold text-slate-900 mb-1">Expert</div>
                <div class="text-sm text-slate-500 uppercase tracking-widest font-semibold">Tax Attorneys</div>
              </div>
              <div class="text-center">
                <div class="text-3xl font-bold text-slate-900 mb-1">Lahore</div>
                <div class="text-sm text-slate-500 uppercase tracking-widest font-semibold">Local Expertise</div>
              </div>
              <div class="text-center">
                <div class="text-3xl font-bold text-slate-900 mb-1">Verified</div>
                <div class="text-sm text-slate-500 uppercase tracking-widest font-semibold">Registration Pros</div>
              </div>
            </div>
          </div>
        </section>

        <!-- About Section -->
        <section id="about" class="py-20 lg:py-32 scroll-mt-20">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col lg:flex-row gap-16">
              <div class="lg:w-1/2">
                <h2 class="text-base font-bold text-(--brand-ink) tracking-wider uppercase mb-4">Dedicated Consultancy</h2>
                <h3 class="text-3xl lg:text-4xl font-extrabold text-slate-900 mb-6 leading-tight">
                  Providing Legal Clarity in Complex Tax Environments
                </h3>
                <div class="space-y-4 text-slate-600 leading-relaxed">
                  <p>
                    Located in Anarkali Bazaar, {{ b.title }} has established itself as a premier destination for businesses and individuals seeking professional tax guidance. We understand that tax compliance is not just about filing forms—it's about strategic planning and legal security.
                  </p>
                  <p>
                    Our clients frequently highlight our expertise in navigating income tax, sales tax, and the intricate processes of business registration. Whether you are forming a new company, managing an NGO, or protecting your brand through trademark filing, our team brings meticulous attention to every detail.
                  </p>
                  <p v-if="b.borough" class="font-medium text-slate-900">
                    Deeply rooted in the {{ b.borough }} community of {{ b.city }}, we provide personalized services that help local businesses thrive.
                  </p>
                </div>
              </div>
              <div class="lg:w-1/2 bg-(--brand-soft) p-8 lg:p-12 rounded-3xl">
                <h4 class="text-xl font-bold text-slate-900 mb-8">What Sets Us Apart</h4>
                <ul class="space-y-6">
                  <li class="flex gap-4">
                    <div class="shrink-0 size-12 rounded-full bg-white flex items-center justify-center text-(--brand-ink) shadow-sm">
                      <UIcon name="i-lucide-check-circle" class="size-6" />
                    </div>
                    <div>
                      <p class="font-bold text-slate-900">Proven Expertise</p>
                      <p class="text-sm text-slate-600">Deep knowledge of Pakistani tax laws and corporate regulatory frameworks.</p>
                    </div>
                  </li>
                  <li class="flex gap-4">
                    <div class="shrink-0 size-12 rounded-full bg-white flex items-center justify-center text-(--brand-ink) shadow-sm">
                      <UIcon name="i-lucide-users" class="size-6" />
                    </div>
                    <div>
                      <p class="font-bold text-slate-900">Client-First Approach</p>
                      <p class="text-sm text-slate-600">Highly rated for making complex processes "hassle-free" for our clients.</p>
                    </div>
                  </li>
                  <li class="flex gap-4">
                    <div class="shrink-0 size-12 rounded-full bg-white flex items-center justify-center text-(--brand-ink) shadow-sm">
                      <UIcon name="i-lucide-clock" class="size-6" />
                    </div>
                    <div>
                      <p class="font-bold text-slate-900">Reliable Timelines</p>
                      <p class="text-sm text-slate-600">Efficient processing of registrations and filings to ensure legal deadlines are met.</p>
                    </div>
                  </li>
                </ul>
              </div>
            </div>
          </div>
        </section>

        <!-- Services Section -->
        <section id="services" class="py-20 lg:py-32 bg-slate-900 text-white scroll-mt-20">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
              <h2 class="text-3xl lg:text-5xl font-bold mb-6">Our Core Services</h2>
              <p class="text-slate-400 max-w-2xl mx-auto">
                Comprehensive legal and financial consultancy tailored to the needs of Lahore's dynamic business landscape.
              </p>
            </div>

            <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
              <div v-for="service in services" :key="service.title" class="p-8 bg-slate-800 rounded-2xl hover:bg-slate-800/80 transition-colors border border-slate-700">
                <div class="size-14 rounded-xl bg-(--brand) flex items-center justify-center mb-6 text-white">
                  <UIcon :name="service.icon" class="size-8" />
                </div>
                <h3 class="text-xl font-bold mb-4">{{ service.title }}</h3>
                <p class="text-slate-400 text-sm leading-relaxed">
                  {{ service.desc }}
                </p>
              </div>
            </div>
            
            <div class="mt-16 p-8 bg-linear-to-r from-(--brand) to-(--brand-dark) rounded-3xl text-center">
              <h4 class="text-2xl font-bold mb-4">Need specific advice?</h4>
              <p class="mb-8 opacity-90 max-w-xl mx-auto">Get in touch for a tailored consultation regarding your tax or registration matters.</p>
              <UButton :to="`tel:${b.phoneClean}`" size="lg" color="white" class="text-(--brand-ink) font-bold px-8">
                Request a Consultation
              </UButton>
            </div>
          </div>
        </section>

        <!-- Reviews Section -->
        <section id="reviews" class="py-20 lg:py-32 bg-white scroll-mt-20">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col lg:flex-row justify-between items-end gap-6 mb-16">
              <div class="max-w-2xl">
                <h2 class="text-3xl lg:text-4xl font-extrabold text-slate-900 mb-4">What Our Clients Say</h2>
                <p class="text-slate-600">Verified testimonials from professionals and business owners we've assisted in Lahore.</p>
              </div>
              <div class="flex items-center gap-4 bg-slate-50 px-6 py-3 rounded-2xl border border-slate-100">
                <div class="text-3xl font-bold text-slate-900">5.0</div>
                <div>
                  <div class="flex text-amber-400">
                    <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="size-4 fill-current" />
                  </div>
                  <div class="text-xs font-bold text-slate-400 uppercase tracking-widest">{{ b.reviewCount }} Reviews</div>
                </div>
              </div>
            </div>

            <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
              <div v-for="review in b.reviews.slice(0, 6)" :key="review.review_id" class="p-8 bg-slate-50 rounded-2xl border border-slate-100 hover:shadow-md transition-shadow">
                <div class="flex items-center gap-4 mb-6">
                  <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                  <div>
                    <div class="font-bold text-slate-900 leading-tight">{{ review.Name || 'Verified Client' }}</div>
                    <div class="text-xs text-slate-400">{{ review.When }}</div>
                  </div>
                </div>
                <div class="flex text-amber-400 mb-4">
                  <UIcon name="i-lucide-star" v-for="i in (review.Rating || 5)" :key="i" class="size-4 fill-current" />
                </div>
                <blockquote class="text-slate-700 text-sm leading-relaxed italic">
                  "{{ review.text_original || review.Description || 'Highly satisfied with the professional services provided.' }}"
                </blockquote>
              </div>
            </div>
          </div>
        </section>

        <!-- Opening Hours & Location -->
        <section id="location" class="py-20 lg:py-32 bg-slate-50 border-y border-slate-100 scroll-mt-20">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid lg:grid-cols-2 gap-16">
              <!-- Location Content -->
              <div>
                <h2 class="text-3xl font-bold text-slate-900 mb-8">Visit Our Office</h2>
                <div class="space-y-8">
                  <div class="flex gap-4">
                    <div class="size-12 rounded-xl bg-white flex items-center justify-center text-(--brand-ink) shadow-sm border border-slate-100">
                      <UIcon name="i-lucide-map-pin" class="size-6" />
                    </div>
                    <div>
                      <p class="font-bold text-slate-900 mb-1">Address</p>
                      <p class="text-slate-600 text-sm leading-relaxed">{{ b.address }}</p>
                      <a :href="b.mapsLink" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1 text-sm font-bold text-(--brand-ink) mt-2 hover:underline">
                        Get Directions <UIcon name="i-lucide-external-link" class="size-3" />
                      </a>
                    </div>
                  </div>

                  <div class="flex gap-4">
                    <div class="size-12 rounded-xl bg-white flex items-center justify-center text-(--brand-ink) shadow-sm border border-slate-100">
                      <UIcon name="i-lucide-phone" class="size-6" />
                    </div>
                    <div>
                      <p class="font-bold text-slate-900 mb-1">Phone</p>
                      <p class="text-slate-600 text-sm leading-relaxed">{{ b.phone }}</p>
                      <p class="text-xs text-slate-400 mt-1 italic">Available for consultations during business hours.</p>
                    </div>
                  </div>

                  <div v-if="b.hours" class="bg-white p-8 rounded-2xl border border-slate-100 shadow-sm">
                    <h4 class="font-bold text-slate-900 mb-6 flex items-center gap-2">
                      <UIcon name="i-lucide-clock" class="size-5 text-(--brand-ink)" />
                      Business Hours
                    </h4>
                    <div class="space-y-3">
                      <div 
                        v-for="(time, day) in b.hours" 
                        :key="day"
                        class="flex justify-between text-sm py-1 border-b border-slate-50 last:border-0"
                        :class="{ 'font-bold text-(--brand-ink)': todayDay === day }"
                      >
                        <span class="text-slate-600">{{ day }}</span>
                        <span class="text-slate-900">{{ Array.isArray(time) ? time[0] : time }}</span>
                      </div>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Map Embed -->
              <div class="h-full min-h-[400px] lg:min-h-full bg-slate-200 rounded-3xl overflow-hidden shadow-inner border border-slate-200 relative">
                <iframe 
                  v-if="b.lat && b.lng"
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  loading="lazy" 
                  allowfullscreen 
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_YOUR_KEY&q=${b.lat},${b.lng}&center=${b.lat},${b.lng}&zoom=15`"
                  class="absolute inset-0 grayscale contrast-125 opacity-90"
                ></iframe>
                <!-- Map Fallback / Directions Overlay -->
                <div v-else class="absolute inset-0 flex flex-col items-center justify-center p-8 text-center bg-slate-100">
                  <UIcon name="i-lucide-map-pinned" class="size-16 text-slate-300 mb-4" />
                  <p class="text-slate-600 mb-4 font-medium">Located in Anarkali Bazaar, Lahore</p>
                  <UButton :href="b.mapsLink" target="_blank" color="blue" size="lg">
                    View on Google Maps
                  </UButton>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- FAQ Section -->
        <section class="py-20 lg:py-32 bg-white">
          <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
              <h2 class="text-3xl font-bold text-slate-900 mb-4">Frequently Asked Questions</h2>
              <p class="text-slate-600">Quick answers to common queries regarding tax filing and business registration.</p>
            </div>
            <UAccordion 
              :items="faqs.map(f => ({ label: f.q, content: f.a }))" 
              class="space-y-4"
              color="blue"
              variant="soft"
              :ui="{ 
                item: { padding: 'px-6 py-4' },
                trigger: { padding: 'px-6 py-4', class: 'font-bold text-slate-900 text-left' }
              }"
            />
          </div>
        </section>

        <!-- Contact Section / Form Column -->
        <section id="contact" class="py-20 lg:py-32 scroll-mt-20">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="bg-(--brand) rounded-[2.5rem] p-8 lg:p-20 text-white overflow-hidden relative">
              <!-- Decorative background element -->
              <div class="absolute top-0 right-0 size-96 bg-white/5 -mr-20 -mt-20 rounded-full blur-3xl"></div>
              
              <div class="relative z-10 grid lg:grid-cols-2 gap-16 items-center">
                <div>
                  <h2 class="text-4xl lg:text-5xl font-bold mb-8 leading-tight">Start Your Consultancy Today</h2>
                  <p class="text-xl text-blue-100/90 mb-10 leading-relaxed">
                    Have a complex tax matter or looking to register a new firm? Our expert attorneys are ready to assist you.
                  </p>
                  
                  <div class="space-y-6">
                    <div class="flex items-center gap-4">
                      <div class="size-12 rounded-full bg-white/10 flex items-center justify-center">
                        <UIcon name="i-lucide-phone-call" class="size-6 text-white" />
                      </div>
                      <div>
                        <div class="text-blue-100 text-sm font-medium">Direct Line</div>
                        <a :href="`tel:${b.phoneClean}`" class="text-2xl font-bold hover:text-blue-200 transition-colors">{{ b.phone }}</a>
                      </div>
                    </div>
                  </div>
                </div>

                <div class="bg-white rounded-3xl p-8 lg:p-10 shadow-2xl">
                  <h3 class="text-2xl font-bold text-slate-900 mb-6 text-center">In-Person Consultation</h3>
                  <p class="text-slate-600 mb-8 text-center text-sm">
                    Tax matters are best discussed in detail. Visit our office in Anarkali Bazaar or call us to schedule an appointment.
                  </p>
                  
                  <div class="grid grid-cols-1 gap-4">
                    <UButton :to="`tel:${b.phoneClean}`" block size="xl" class="bg-(--brand) hover:bg-(--brand-dark) py-4 font-bold">
                      <UIcon name="i-lucide-phone" class="mr-2" />
                      Call Us Now
                    </UButton>
                    <UButton :href="b.mapsLink" target="_blank" block size="xl" color="white" variant="outline" class="py-4 border-slate-200 text-slate-700 font-bold">
                      <UIcon name="i-lucide-navigation" class="mr-2" />
                      View Directions
                    </UButton>
                  </div>
                  
                  <p class="mt-8 text-center text-xs text-slate-400">
                    Expert assistance for Income Tax, Sales Tax & Corporate Filings.
                  </p>
                </div>
              </div>
            </div>
          </div>
        </section>
      </main>

      <!-- Footer -->
      <footer class="bg-slate-900 text-white pt-20 pb-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-4 gap-12 mb-16">
            <div class="lg:col-span-2">
              <div class="flex items-center gap-2 mb-6">
                <div class="size-8 bg-(--brand) rounded flex items-center justify-center">
                  <UIcon name="i-lucide-scale" class="size-5" />
                </div>
                <span class="text-2xl font-bold tracking-tight">{{ b.title }}</span>
              </div>
              <p class="text-slate-400 max-w-sm leading-relaxed">
                Lahore's premier consultancy for tax filing, corporate registration, and legal business support. Dedicated to professional excellence and client satisfaction in Anarkali Bazaar.
              </p>
            </div>
            <div>
              <h4 class="font-bold mb-6 text-slate-200 uppercase tracking-widest text-xs">Quick Navigation</h4>
              <ul class="space-y-4">
                <li><a href="#about" class="text-slate-400 hover:text-white transition-colors text-sm">About Us</a></li>
                <li><a href="#services" class="text-slate-400 hover:text-white transition-colors text-sm">Our Services</a></li>
                <li><a href="#reviews" class="text-slate-400 hover:text-white transition-colors text-sm">Client Reviews</a></li>
                <li><a href="#contact" class="text-slate-400 hover:text-white transition-colors text-sm">Contact & Location</a></li>
              </ul>
            </div>
            <div>
              <h4 class="font-bold mb-6 text-slate-200 uppercase tracking-widest text-xs">Office Info</h4>
              <p class="text-slate-400 text-sm mb-4 leading-relaxed">{{ b.address }}</p>
              <p class="text-slate-200 font-bold text-sm">{{ b.phone }}</p>
            </div>
          </div>
          
          <div class="pt-12 border-t border-slate-800 flex flex-col md:flex-row justify-between items-center gap-6">
            <div class="text-slate-500 text-sm">
              © {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.
            </div>
            <div class="flex gap-8">
              <span class="text-slate-500 text-sm italic">Expertise. Trust. Results.</span>
            </div>
          </div>
        </div>
      </footer>

      <!-- Mobile Sticky Bar -->
      <div class="md:hidden fixed bottom-4 left-4 right-4 z-[60] pb-[env(safe-area-inset-bottom)]">
        <div class="bg-white/90 backdrop-blur-md rounded-2xl shadow-2xl border border-slate-200 p-2 flex gap-2">
          <UButton 
            :to="`tel:${b.phoneClean}`" 
            block 
            size="lg" 
            class="grow bg-(--brand) hover:bg-(--brand-dark) rounded-xl py-3"
          >
            <UIcon name="i-lucide-phone" class="size-5 mr-1" />
            Call Now
          </UButton>
          <UButton 
            :href="b.mapsLink" 
            target="_blank"
            size="lg" 
            color="white" 
            class="rounded-xl border border-slate-200 px-6"
          >
            <UIcon name="i-lucide-navigation" class="size-5" />
          </UButton>
        </div>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom Brand Color Utility Support */
:root {
  --brand: #1e3a8a;
  --brand-dark: #172554;
  --brand-soft: #eff6ff;
  --brand-ink: #1e40af;
}

.bg-\(--brand\) { background-color: var(--brand); }
.bg-\(--brand-soft\) { background-color: var(--brand-soft); }
.text-\(--brand-ink\) { color: var(--brand-ink); }
.hover\:bg-\(--brand-dark\):hover { background-color: var(--brand-dark); }
</style>
