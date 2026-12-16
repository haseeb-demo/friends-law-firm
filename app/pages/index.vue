<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

// Standard landscape OG image
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

// Square WhatsApp image
defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO & Head
const businessName = computed(() => b.value?.title || 'Friends Law Firm')
const category = computed(() => b.value?.category || 'Tax Consultant')
const city = computed(() => b.value?.complete_address?.city || 'Lahore')
const title = `${businessName.value} | ${category.value} in ${city.value}`
const description = `Professional tax consultancy and legal services in ${city.value}. Expert assistance with tax filing, corporate registration, and business compliance.`

useSeoMeta({
  title,
  description,
  ogTitle: title,
  ogDescription: description,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: title,
  twitterDescription: description,
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// Schema
useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    image: b.value?.thumbnail || '',
    address: {
      addressLocality: city.value,
      addressCountry: b.value?.complete_address?.country || 'PK',
      streetAddress: b.value?.complete_address?.street || '',
    },
    telephone: b.value?.phone || '',
    priceRange: '$$',
  })
])

// Helpers
const cleanString = (value: unknown): string => typeof value === 'string' ? value.trim() : ''
const isDayClosed = (hours: string[] | undefined) => !hours || hours.length === 0 || hours[0].toLowerCase().includes('closed')

// Contact Form State
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (form.value.website) return // Honeypot
  status.value = 'sending'
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via website`)
  const body = encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone || 'N/A'}\n\nMessage:\n${form.value.message}`)
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@friendslawfirm.com'}?subject=${subject}&body=${body}`
  
  window.location.href = mailto
  status.value = 'success'
}

const isMobileMenuOpen = ref(false)
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900" style="--brand: #1e3a8a; --brand-dark: #1e40af; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;">
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-(--brand) text-white px-4 py-2 rounded-md">Skip to content</a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-6 h-20 flex items-center justify-between">
        <a href="#" class="text-xl font-bold text-(--brand)">{{ businessName }}</a>
        
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium hover:text-(--brand)">About</a>
          <a href="#services" class="text-sm font-medium hover:text-(--brand)">Services</a>
          <a href="#reviews" class="text-sm font-medium hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="bg-(--brand) text-white px-5 py-2.5 rounded-lg text-sm font-semibold hover:bg-(--brand-dark)">Contact Us</a>
        </div>

        <button @click="isMobileMenuOpen = !isMobileMenuOpen" class="md:hidden" aria-label="Menu" aria-controls="mobile-menu" :aria-expanded="isMobileMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>

      <div v-if="isMobileMenuOpen" id="mobile-menu" class="md:hidden border-t bg-gray-50 p-6 flex flex-col gap-4">
        <a href="#about" @click="isMobileMenuOpen = false">About</a>
        <a href="#services" @click="isMobileMenuOpen = false">Services</a>
        <a href="#reviews" @click="isMobileMenuOpen = false">Reviews</a>
        <a href="#contact" @click="isMobileMenuOpen = false" class="text-(--brand) font-bold">Contact Us</a>
      </div>
    </header>

    <main id="main">
      <!-- Hero -->
      <section class="py-20 md:py-32 bg-gray-50">
        <div class="max-w-7xl mx-auto px-6 grid md:grid-cols-2 gap-12 items-center">
          <div>
            <UBadge color="blue" variant="soft" class="mb-4">Professional Tax Legal Services</UBadge>
            <h1 class="text-5xl md:text-6xl font-extrabold text-gray-900 tracking-tight mb-6">Expert Tax & Corporate Legal Counsel</h1>
            <p class="text-lg text-gray-600 mb-8 max-w-lg leading-relaxed">Handling complex tax matters, corporate filings, and business registration with professional precision in {{ city }}.</p>
            <div class="flex gap-4">
              <a href="#contact" class="bg-(--brand) text-white px-8 py-4 rounded-lg font-semibold hover:bg-(--brand-dark)">Get Consultation</a>
              <a :href="`tel:${b?.phone}`" class="border border-gray-300 px-8 py-4 rounded-lg font-semibold hover:bg-gray-100 flex items-center gap-2">
                <UIcon name="i-lucide-phone" /> Call Now
              </a>
            </div>
            <div v-if="b?.review_rating" class="mt-8 flex items-center gap-2 text-sm text-gray-600">
              <div class="flex text-yellow-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" />
              </div>
              <span>{{ b.review_rating }} rated based on {{ b.review_count }} reviews</span>
            </div>
          </div>
          <div class="relative h-96 rounded-2xl overflow-hidden shadow-2xl">
            <img :src="b?.thumbnail || 'https://images.unsplash.com/photo-1454165804606-c3d57bc86b40?q=80&w=1200&auto=format&fit=crop'" alt="Professional workspace" class="w-full h-full object-cover" referrerpolicy="no-referrer" />
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-24 max-w-4xl mx-auto px-6 scroll-mt-24">
        <h2 class="text-3xl font-bold mb-8">Comprehensive Legal & Tax Expertise</h2>
        <div class="prose prose-lg text-gray-600">
          <p class="mb-6">At Friends Law Firm, we specialize in navigating the intricate landscape of tax and corporate law in Pakistan. With a focus on accuracy and compliance, our team assists individuals and business entities in managing complex regulatory requirements with ease.</p>
          <p>We pride ourselves on our meticulous attention to detail and a client-centric approach. Whether you are seeking assistance with tax filing, firm registration, or corporate compliance, our goal is to deliver excellent service that ensures your business stays compliant and efficient.</p>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 bg-gray-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-6">
          <h2 class="text-3xl font-bold mb-12">Our Specialized Services</h2>
          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-xl border border-gray-100 shadow-sm">
              <UIcon name="i-lucide-calculator" class="size-10 text-(--brand) mb-4" />
              <h3 class="text-xl font-semibold mb-3">Tax Consultancy</h3>
              <p class="text-gray-600">Expert guidance on income tax and sales tax compliance, ensuring your filings are precise and timely.</p>
            </div>
            <div class="bg-white p-8 rounded-xl border border-gray-100 shadow-sm">
              <UIcon name="i-lucide-building" class="size-10 text-(--brand) mb-4" />
              <h3 class="text-xl font-semibold mb-3">Corporate Registration</h3>
              <p class="text-gray-600">Streamlined support for registering businesses, firms, AOP companies, and NGOs.</p>
            </div>
            <div class="bg-white p-8 rounded-xl border border-gray-100 shadow-sm">
              <UIcon name="i-lucide-shield-check" class="size-10 text-(--brand) mb-4" />
              <h3 class="text-xl font-semibold mb-3">Business Compliance</h3>
              <p class="text-gray-600">Comprehensive legal support for trademarks and business entity maintenance to keep you protected.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-6">
          <h2 class="text-3xl font-bold mb-12 text-center">Selected Client Reviews</h2>
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in (b?.user_reviews || []).slice(0, 6)" :key="review.review_id" class="p-6 border border-gray-100 rounded-xl bg-white shadow-sm">
              <div class="flex items-center gap-3 mb-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <p class="font-semibold">{{ review.Name }}</p>
                  <div class="flex text-yellow-400 text-xs">
                    <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" />
                  </div>
                </div>
              </div>
              <p class="text-gray-600 text-sm italic">{{ review.text_translated || review.text_original }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-5xl mx-auto px-6 grid md:grid-cols-2 gap-16">
          <div>
            <h2 class="text-3xl font-bold mb-6">Let's Discuss Your Legal Needs</h2>
            <p class="text-gray-600 mb-8">Our team is ready to assist you with your tax and corporate legal matters. Reach out to schedule a consultation or ask a specific question.</p>
            <div class="space-y-4">
              <div class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="text-(--brand)" />
                <span>{{ b?.phone }}</span>
              </div>
              <div class="flex items-center gap-3">
                <UIcon name="i-lucide-map-pin" class="text-(--brand)" />
                <span>{{ b?.complete_address?.street }}, {{ b?.complete_address?.city }}</span>
              </div>
            </div>
          </div>
          
          <form @submit.prevent="submitForm" class="bg-gray-50 p-8 rounded-xl border border-gray-100">
            <input type="hidden" name="website" v-model="form.website" tabindex="-1" aria-hidden="true" autocomplete="off" />
            <div class="mb-4">
              <label class="block text-sm font-medium mb-1" for="name">Name</label>
              <input v-model="form.name" required id="name" class="w-full border rounded-lg p-2.5" />
            </div>
            <div class="mb-4">
              <label class="block text-sm font-medium mb-1" for="email">Email</label>
              <input v-model="form.email" type="email" required id="email" class="w-full border rounded-lg p-2.5" />
            </div>
            <div class="mb-4">
              <label class="block text-sm font-medium mb-1" for="message">Message</label>
              <textarea v-model="form.message" required id="message" rows="4" class="w-full border rounded-lg p-2.5"></textarea>
            </div>
            <button type="submit" :disabled="status === 'sending'" class="w-full bg-(--brand) text-white font-semibold py-3 rounded-lg hover:bg-(--brand-dark)">
              {{ status === 'sending' ? 'Opening email...' : 'Send Enquiry' }}
            </button>
            <p class="text-xs text-gray-500 mt-4 text-center">This form opens your email app with your message ready to send.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-12 bg-gray-900 text-gray-400">
      <div class="max-w-7xl mx-auto px-6 text-center">
        <p class="font-bold text-white mb-2">{{ businessName }}</p>
        <p class="text-sm">Professional tax consultancy and corporate legal services.</p>
        <p class="text-xs mt-8">&copy; {{ new Date().getFullYear() }} All rights reserved.</p>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <a :href="`tel:${b?.phone}`" class="flex-1 bg-gray-100 text-center py-3 rounded-lg font-semibold">Call</a>
      <a href="#contact" class="flex-1 bg-(--brand) text-white text-center py-3 rounded-lg font-semibold">Message</a>
    </div>
  </div>
</template>

<style>
.prose { max-width: 65ch; }
</style>
