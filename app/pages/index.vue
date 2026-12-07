<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {})

function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  if (!res || res.toLowerCase() === 'n/a') return ''
  return res
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]).filter(Boolean) : []
}

const bizTitle = computed(() => cleanString(b.value?.title) || 'Kamran Dental Hospital')
const bizCategory = computed(() => cleanString(b.value?.category) || 'Dental clinic')
const bizPhone = computed(() => cleanString(b.value?.phone) || '+92 343 2155846')
const bizAddress = computed(() => cleanString(b.value?.address) || '37 Landhi Rd, Landhi Town, Karachi, Pakistan')
const bizCity = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const bizRating = computed(() => Number(b.value?.review_rating) || 4.7)
const bizReviewCount = computed(() => Number(b.value?.review_count) || 7)

const seoTitle = computed(() => `${bizTitle.value} | ${bizCategory.value} in ${bizCity.value}`)
const seoDescription = computed(() => `${bizTitle.value} is a trusted ${bizCategory.value.toLowerCase()} located in ${bizCity.value}. View opening hours, patient reviews, and contact details.`)

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  },
  title: seoTitle.value
})

useSeoMeta({
  title: seoTitle.value,
  description: seoDescription.value,
  ogTitle: seoTitle.value,
  ogDescription: seoDescription.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle.value,
  twitterDescription: seoDescription.value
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

const navOpen = ref(false)

const reviewsList = computed(() => {
  const arr = safeArray<any>(b.value?.user_reviews)
  return arr.filter(r => cleanString(r?.Name) || cleanString(r?.Description) || cleanString(r?.text_original))
})

const hoursMap = computed(() => {
  const h = b.value?.open_hours
  if (!h || typeof h !== 'object') return {}
  return h as Record<string, string[]>
})

const todayName = ref('')
onMounted(() => {
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const tz = cleanString(b.value?.timezone) || undefined
    const now = new Date()
    const options: Intl.DateTimeFormatOptions = { weekday: 'long', timeZone: tz }
    todayName.value = new Intl.DateTimeFormat('en-US', options).format(now)
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayName.value = days[new Date().getDay()] || 'Monday'
  }
})

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: ''
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

function handleContactSubmit() {
  if (contactForm.value.website) {
    formStatus.value = 'success'
    formMessage.value = 'Thank you for your message.'
    return
  }

  const name = cleanString(contactForm.value.name)
  const email = cleanString(contactForm.value.email)
  const message = cleanString(contactForm.value.message)

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill out all required fields.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formMessage.value = 'Please enter a valid email address.'
    return
  }

  formStatus.value = 'sending'
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${cleanString(contactForm.value.phone) || 'N/A'}\n\nMessage:\n${message}`)
  
  const mailtoLink = `mailto:info@kamrandentalhospital.example?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoLink
    formStatus.value = 'success'
    formMessage.value = `Your email app should have opened. If it did not, please call us directly at ${bizPhone.value}.`
  } catch {
    formStatus.value = 'error'
    formMessage.value = 'Unable to open email client automatically. Please contact us by phone.'
  }
}
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 selection:bg-cyan-100 selection:text-cyan-900 font-sans antialiased" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:bg-white focus:p-4 focus:shadow-md focus:rounded-md">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-lg shadow-xs group-hover:bg-(--brand) group-hover:text-white transition-colors">
            {{ bizTitle.charAt(0) }}
          </div>
          <div>
            <span class="font-bold text-lg text-slate-900 tracking-tight block leading-tight">{{ bizTitle }}</span>
            <span class="text-xs text-slate-500 font-medium">{{ bizCategory }}</span>
          </div>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#hours" class="hover:text-(--brand-ink) transition-colors">Hours</a>
          <a href="#reviews" class="hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#location" class="hover:text-(--brand-ink) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand-ink) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a :href="`tel:${bizPhone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-slate-700 bg-slate-50 hover:bg-slate-100 px-4 py-2.5 rounded-xl transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand-ink)" />
            <span>{{ bizPhone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center justify-center font-semibold text-sm bg-(--brand) hover:bg-(--brand-dark) text-white px-5 py-2.5 rounded-xl shadow-xs transition-colors">
            Contact Us
          </a>
        </div>

        <button 
          @click="navOpen = !navOpen" 
          class="md:hidden p-2 rounded-xl text-slate-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          aria-label="Toggle Navigation Menu"
          :aria-expanded="navOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="navOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="navOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-100 px-4 pt-2 pb-6 space-y-3">
        <a @click="navOpen = false" href="#about" class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50">About</a>
        <a @click="navOpen = false" href="#services" class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50">Services</a>
        <a @click="navOpen = false" href="#hours" class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50">Hours</a>
        <a @click="navOpen = false" href="#reviews" class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50">Reviews</a>
        <a @click="navOpen = false" href="#location" class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50">Location</a>
        <a @click="navOpen = false" href="#faq" class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50">FAQ</a>
        <div class="pt-3 border-t border-slate-100 flex flex-col gap-2">
          <a :href="`tel:${bizPhone}`" class="flex items-center justify-center gap-2 font-semibold text-slate-700 bg-slate-50 py-3 rounded-xl">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand-ink)" />
            <span>{{ bizPhone }}</span>
          </a>
          <a @click="navOpen = false" href="#contact" class="flex items-center justify-center font-semibold bg-(--brand) text-white py-3 rounded-xl shadow-xs">
            Contact Us
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-20 lg:pt-24 lg:pb-32 bg-slate-50 border-b border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 bg-white border border-slate-200/80 px-3.5 py-1.5 rounded-full shadow-xs">
                <div class="flex items-center text-amber-500">
                  <UIcon name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <span class="text-xs font-semibold text-slate-700">{{ bizRating }} Rating ({{ bizReviewCount }} patient reviews)</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-[1.1]">
                Professional dental care in {{ bizCity }}.
              </h1>

              <p class="text-lg text-slate-600 max-w-2xl text-pretty leading-relaxed">
                Welcome to <span class="font-semibold text-slate-900">{{ bizTitle }}</span>. We provide dedicated <span class="lowercase">{{ bizCategory }}</span> services designed to support your oral health and well-being.
              </p>

              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a href="#contact" class="inline-flex items-center justify-center font-semibold text-base bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 rounded-xl shadow-sm transition-all hover:shadow-md">
                  Book an Appointment
                </a>
                <a :href="`tel:${bizPhone}`" class="inline-flex items-center justify-center font-semibold text-base bg-white hover:bg-slate-50 border border-slate-200 text-slate-700 px-8 py-4 rounded-xl shadow-xs transition-colors">
                  <UIcon name="i-lucide-phone" class="size-5 mr-2 text-(--brand-ink)" />
                  Call {{ bizPhone }}
                </a>
              </div>

              <div class="pt-6 border-t border-slate-200/60 flex items-center gap-6 text-sm text-slate-500 font-medium">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand-ink)" />
                  <span>{{ bizCity }}</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="size-4 text-(--brand-ink)" />
                  <span>Evening Hours Available</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="bg-white p-8 rounded-3xl border border-slate-200/80 shadow-xl shadow-slate-100 relative">
                <div class="absolute -top-3 -right-3 bg-(--brand-soft) text-(--brand-ink) text-xs font-bold px-3 py-1 rounded-full uppercase tracking-wider">
                  Verified Clinic
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-4">Quick Overview</h3>
                <div class="space-y-4">
                  <div class="flex items-start gap-3">
                    <div class="size-9 rounded-lg bg-slate-100 flex items-center justify-center text-slate-700 shrink-0 mt-0.5">
                      <UIcon name="i-lucide-hospital" class="size-5 text-(--brand-ink)" />
                    </div>
                    <div>
                      <h4 class="text-sm font-semibold text-slate-900">Specialization</h4>
                      <p class="text-sm text-slate-600">{{ bizCategory }}</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <div class="size-9 rounded-lg bg-slate-100 flex items-center justify-center text-slate-700 shrink-0 mt-0.5">
                      <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink)" />
                    </div>
                    <div>
                      <h4 class="text-sm font-semibold text-slate-900">Location</h4>
                      <p class="text-sm text-slate-600">{{ bizAddress }}</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <div class="size-9 rounded-lg bg-slate-100 flex items-center justify-center text-slate-700 shrink-0 mt-0.5">
                      <UIcon name="i-lucide-star" class="size-5 text-(--brand-ink)" />
                    </div>
                    <div>
                      <h4 class="text-sm font-semibold text-slate-900">Patient Satisfaction</h4>
                      <p class="text-sm text-slate-600">Rated {{ bizRating }} out of 5 based on {{ bizReviewCount }} reviews.</p>
                    </div>
                  </div>
                </div>

                <div class="mt-8 pt-6 border-t border-slate-100">
                  <a href="#location" class="w-full inline-flex items-center justify-center gap-2 text-sm font-semibold text-(--brand-ink) hover:underline">
                    <span>View on map and get directions</span>
                    <UIcon name="i-lucide-arrow-right" class="size-4" />
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="py-12 bg-white border-b border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6">
            <div class="bg-slate-50 p-6 rounded-2xl border border-slate-100 text-center">
              <div class="size-10 mx-auto mb-3 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-star" class="size-5" />
              </div>
              <div class="text-2xl font-bold text-slate-900">{{ bizRating }} / 5.0</div>
              <div class="text-xs text-slate-500 font-medium mt-1">Overall Rating</div>
            </div>

            <div class="bg-slate-50 p-6 rounded-2xl border border-slate-100 text-center">
              <div class="size-10 mx-auto mb-3 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-users" class="size-5" />
              </div>
              <div class="text-2xl font-bold text-slate-900">{{ bizReviewCount }}+</div>
              <div class="text-xs text-slate-500 font-medium mt-1">Patient Reviews</div>
            </div>

            <div class="bg-slate-50 p-6 rounded-2xl border border-slate-100 text-center">
              <div class="size-10 mx-auto mb-3 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-clock" class="size-5" />
              </div>
              <div class="text-2xl font-bold text-slate-900">Evening</div>
              <div class="text-xs text-slate-500 font-medium mt-1">Convenient Hours</div>
            </div>

            <div class="bg-slate-50 p-6 rounded-2xl border border-slate-100 text-center">
              <div class="size-10 mx-auto mb-3 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-shield-check" class="size-5" />
              </div>
              <div class="text-2xl font-bold text-slate-900">Dedicated</div>
              <div class="text-xs text-slate-500 font-medium mt-1">Dental Care</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-widest text-(--brand-ink)">About Our Practice</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">Committed to your dental health</h2>
            <p class="text-base sm:text-lg text-slate-600">
              {{ bizTitle }} is a professional {{ bizCategory.toLowerCase() }} serving patients in {{ bizCity }}. We focus on delivering attentive, quality dental services in a comfortable environment.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-100 space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-lg">
                <UIcon name="i-lucide-heart-pulse" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Patient-Centric Care</h3>
              <p class="text-slate-600 leading-relaxed text-sm">
                Our practice is focused on providing individualized attention and professional care tailored to each patient's requirements.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-100 space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-lg">
                <UIcon name="i-lucide-calendar-clock" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Accessible Schedule</h3>
              <p class="text-slate-600 leading-relaxed text-sm">
                We offer convenient evening operating hours Monday through Saturday, along with weekend morning hours on Sunday.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-100 space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-lg">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Convenient Location</h3>
              <p class="text-slate-600 leading-relaxed text-sm">
                Centrally located in {{ bizCity }}, our facility is easily accessible for local patients seeking reliable dental treatments.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-28 bg-slate-50 border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-widest text-(--brand-ink)">Our Offerings</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">Professional Dental Services</h2>
            <p class="text-base sm:text-lg text-slate-600">
              Discover the core professional categories and treatments provided at {{ bizTitle }}.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-4xl mx-auto">
            <div class="bg-white p-8 rounded-2xl border border-slate-200/80 shadow-xs space-y-4">
              <div class="flex items-center gap-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-stethoscope" class="size-6" />
                </div>
                <div>
                  <h3 class="text-xl font-bold text-slate-900">{{ bizCategory }}</h3>
                  <span class="text-xs font-medium text-emerald-600 bg-emerald-50 px-2.5 py-1 rounded-full">Available</span>
                </div>
              </div>
              <p class="text-slate-600 text-sm leading-relaxed">
                Comprehensive professional dental examinations, check-ups, and targeted oral health treatments in {{ bizCity }}.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-slate-200/80 shadow-xs space-y-4">
              <div class="flex items-center gap-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-shield-plus" class="size-6" />
                </div>
                <div>
                  <h3 class="text-xl font-bold text-slate-900">General Consultation</h3>
                  <span class="text-xs font-medium text-emerald-600 bg-emerald-50 px-2.5 py-1 rounded-full">Available</span>
                </div>
              </div>
              <p class="text-slate-600 text-sm leading-relaxed">
                Expert dental consultations to assess your symptoms, discuss treatment plans, and maintain optimal long-term dental hygiene.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-bold uppercase tracking-widest text-(--brand-ink)">Why Patients Choose Us</span>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">Dedicated to patient comfort and quality care</h2>
              <p class="text-slate-600 leading-relaxed">
                Patients in {{ bizCity }} rely on {{ bizTitle }} for consistent, professional dental care backed by positive community feedback and a strong rating.
              </p>
              <div>
                <a href="#contact" class="inline-flex items-center justify-center font-semibold text-sm bg-(--brand) hover:bg-(--brand-dark) text-white px-6 py-3 rounded-xl shadow-xs transition-colors">
                  Schedule Your Visit
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="bg-slate-50 p-6 rounded-2xl border border-slate-100 space-y-3">
                <div class="size-10 rounded-lg bg-white text-(--brand-ink) flex items-center justify-center shadow-xs">
                  <UIcon name="i-lucide-star" class="size-5" />
                </div>
                <h3 class="font-bold text-slate-900 text-lg">Top Rated</h3>
                <p class="text-sm text-slate-600">Maintains a strong {{ bizRating }} star rating from verified patient experiences.</p>
              </div>

              <div class="bg-slate-50 p-6 rounded-2xl border border-slate-100 space-y-3">
                <div class="size-10 rounded-lg bg-white text-(--brand-ink) flex items-center justify-center shadow-xs">
                  <UIcon name="i-lucide-clock" class="size-5" />
                </div>
                <h3 class="font-bold text-slate-900 text-lg">Flexible Hours</h3>
                <p class="text-sm text-slate-600">Evening and weekend availability to accommodate your busy schedule.</p>
              </div>

              <div class="bg-slate-50 p-6 rounded-2xl border border-slate-100 space-y-3">
                <div class="size-10 rounded-lg bg-white text-(--brand-ink) flex items-center justify-center shadow-xs">
                  <UIcon name="i-lucide-map-pin" class="size-5" />
                </div>
                <h3 class="font-bold text-slate-900 text-lg">Local Access</h3>
                <p class="text-sm text-slate-600">Conveniently situated in {{ bizCity }} with straightforward local directions.</p>
              </div>

              <div class="bg-slate-50 p-6 rounded-2xl border border-slate-100 space-y-3">
                <div class="size-10 rounded-lg bg-white text-(--brand-ink) flex items-center justify-center shadow-xs">
                  <UIcon name="i-lucide-phone-call" class="size-5" />
                </div>
                <h3 class="font-bold text-slate-900 text-lg">Direct Communication</h3>
                <p class="text-sm text-slate-600">Easy phone access for appointments and urgent inquiries.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand) text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">Ready to prioritize your dental health?</h2>
          <p class="text-cyan-50 max-w-2xl mx-auto text-base sm:text-lg">
            Contact {{ bizTitle }} today to schedule your consultation or appointment with our team.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-2">
            <a :href="`tel:${bizPhone}`" class="w-full sm:w-auto inline-flex items-center justify-center font-semibold bg-white text-(--brand-ink) hover:bg-cyan-50 px-8 py-3.5 rounded-xl shadow-sm transition-colors">
              <UIcon name="i-lucide-phone" class="size-5 mr-2" />
              Call {{ bizPhone }}
            </a>
            <a href="#contact" class="w-full sm:w-auto inline-flex items-center justify-center font-semibold bg-cyan-900/30 hover:bg-cyan-900/50 text-white border border-cyan-300/40 px-8 py-3.5 rounded-xl transition-colors">
              Send an Enquiry
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-slate-50 border-b border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-widest text-(--brand-ink)">Patient Feedback</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">Selected reviews</h2>
            <p class="text-base sm:text-lg text-slate-600">
              Read what patients have shared about their experience with {{ bizTitle }}.
            </p>
            <div class="inline-flex items-center gap-2 bg-white px-4 py-2 rounded-xl border border-slate-200/80 shadow-xs mt-2">
              <div class="flex text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <span class="text-sm font-bold text-slate-900">{{ bizRating }} out of 5.0 ({{ bizReviewCount }} total reviews)</span>
            </div>
          </div>

          <div v-if="reviewsList.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(review, index) in reviewsList.slice(0, 6)" :key="review.review_id || index" class="bg-white p-6 rounded-2xl border border-slate-200/80 shadow-xs flex flex-col justify-between space-y-4">
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <UAvatar :src="review.ProfilePicture" :alt="review.Name || 'Patient'" size="md" />
                    <div>
                      <h4 class="font-bold text-slate-900 text-sm">{{ review.Name || 'Verified Patient' }}</h4>
                      <span class="text-xs text-slate-500">{{ review.When || 'Recent review' }}</span>
                    </div>
                  </div>
                  <div class="flex items-center text-amber-500">
                    <UIcon name="i-lucide-star" class="size-4 fill-current" />
                    <span class="text-xs font-bold ml-1 text-slate-700">{{ review.Rating || 5 }}</span>
                  </div>
                </div>

                <p v-if="review.text_original || review.Description" class="text-slate-600 text-sm italic">
                  "{{ review.text_original || review.Description }}"
                </p>
                <p v-else class="text-slate-500 text-sm italic">
                  Rated {{ review.Rating || 5 }} stars on Google.
                </p>
              </div>

              <div class="pt-4 border-t border-slate-100 flex items-center justify-between text-xs text-slate-500">
                <span>Google Review</span>
                <a v-if="review.author_url" :href="review.author_url" target="_blank" rel="noopener noreferrer" class="text-(--brand-ink) hover:underline font-medium">
                  View source
                </a>
              </div>
            </div>
          </div>
          <div v-else class="text-center text-slate-500 py-8">
            No reviews available at the moment.
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-widest text-(--brand-ink)">Schedule</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">Operating Hours</h2>
            <p class="text-base sm:text-lg text-slate-600">
              Plan your visit according to our weekly schedule.
            </p>
          </div>

          <div class="max-w-xl mx-auto bg-slate-50 border border-slate-200/80 rounded-2xl overflow-hidden shadow-xs">
            <div class="divide-y divide-slate-200/60">
              <div 
                v-for="(times, day) in hoursMap" 
                :key="day"
                :class="['px-6 py-4 flex items-center justify-between text-sm', day === todayName ? 'bg-(--brand-soft) font-semibold text-(--brand-ink)' : 'text-slate-700']"
              >
                <div class="flex items-center gap-2">
                  <span>{{ day }}</span>
                  <span v-if="day === todayName" class="text-[10px] uppercase tracking-wider bg-(--brand) text-white px-2 py-0.5 rounded-full font-bold">Today</span>
                </div>
                <div class="text-right">
                  <span v-for="(t, i) in times" :key="i" class="block">{{ t }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-slate-50 border-t border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-widest text-(--brand-ink)">Visit Us</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">Our Location</h2>
            <p class="text-base sm:text-lg text-slate-600">
              {{ bizAddress }}
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 bg-white p-8 rounded-2xl border border-slate-200/80 shadow-xs space-y-6">
              <h3 class="text-xl font-bold text-slate-900">Contact & Address</h3>
              
              <div class="space-y-4">
                <div class="flex items-start gap-3">
                  <div class="size-9 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h4 class="text-sm font-semibold text-slate-900">Address</h4>
                    <p class="text-sm text-slate-600">{{ bizAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-9 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h4 class="text-sm font-semibold text-slate-900">Phone</h4>
                    <a :href="`tel:${bizPhone}`" class="text-sm text-(--brand-ink) hover:underline font-medium">{{ bizPhone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-4 border-t border-slate-100">
                <a 
                  :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(bizTitle + ' ' + bizAddress)}`" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center gap-2 font-semibold text-sm bg-(--brand) hover:bg-(--brand-dark) text-white px-5 py-3 rounded-xl shadow-xs transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 h-[450px] rounded-2xl overflow-hidden border border-slate-200/80 shadow-xs bg-white">
              <iframe
                title="Google Maps Location"
                class="w-full h-full border-0"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://www.google.com/maps/embed/v1/place?key=&q=${encodeURIComponent(bizTitle + ' ' + bizAddress)}`"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-widest text-(--brand-ink)">Questions & Answers</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">Frequently Asked Questions</h2>
            <p class="text-base sm:text-lg text-slate-600">
              Find answers to common questions about visiting {{ bizTitle }}.
            </p>
          </div>

          <div class="max-w-3xl mx-auto space-y-4">
            <div class="bg-slate-50 border border-slate-200/80 rounded-2xl p-6">
              <h3 class="text-lg font-bold text-slate-900 mb-2">What are your operating hours?</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                We are open Monday through Saturday during evening hours (5:00 PM – 9:00 PM) and Sunday mornings (10:00 AM – 1:00 PM). Friday is closed.
              </p>
            </div>

            <div class="bg-slate-50 border border-slate-200/80 rounded-2xl p-6">
              <h3 class="text-lg font-bold text-slate-900 mb-2">How can I book an appointment?</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                You can easily reach us by phone at {{ bizPhone }} or use our contact form on this page to send an enquiry.
              </p>
            </div>

            <div class="bg-slate-50 border border-slate-200/80 rounded-2xl p-6">
              <h3 class="text-lg font-bold text-slate-900 mb-2">Where is the clinic located?</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Our clinic is located at {{ bizAddress }}. You can use the map in our location section for precise directions.
              </p>
            </div>

            <div class="bg-slate-50 border border-slate-200/80 rounded-2xl p-6">
              <h3 class="text-lg font-bold text-slate-900 mb-2">What services do you provide?</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                We specialize in professional dental clinic services and consultations to support your oral health.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-slate-50 border-t border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-widest text-(--brand-ink)">Get in Touch</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">Contact Us</h2>
            <p class="text-base sm:text-lg text-slate-600">
              Reach out to our team with any questions or to schedule your visit.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 max-w-6xl mx-auto">
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-white p-8 rounded-2xl border border-slate-200/80 shadow-xs space-y-6">
                <h3 class="text-xl font-bold text-slate-900">Direct Contact</h3>

                <div class="space-y-4">
                  <div class="flex items-start gap-3">
                    <div class="size-9 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <h4 class="text-sm font-semibold text-slate-900">Phone</h4>
                      <a :href="`tel:${bizPhone}`" class="text-sm text-(--brand-ink) hover:underline font-medium">{{ bizPhone }}</a>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <div class="size-9 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <h4 class="text-sm font-semibold text-slate-900">Address</h4>
                      <p class="text-sm text-slate-600">{{ bizAddress }}</p>
                    </div>
                  </div>
                </div>

                <div class="pt-6 border-t border-slate-100">
                  <h4 class="text-xs font-bold uppercase tracking-wider text-slate-400 mb-3">Operating Hours Summary</h4>
                  <p class="text-sm text-slate-600">Monday – Saturday: 5:00 PM – 9:00 PM</p>
                  <p class="text-sm text-slate-600">Sunday: 10:00 AM – 1:00 PM</p>
                  <p class="text-sm text-slate-600">Friday: Closed</p>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-white p-8 sm:p-10 rounded-2xl border border-slate-200/80 shadow-xs">
                <h3 class="text-xl font-bold text-slate-900 mb-6">Send an Enquiry</h3>

                <form @submit.prevent="handleContactSubmit" class="space-y-4">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website-input">Website</label>
                    <input id="website-input" v-model="contactForm.website" type="text" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div class="space-y-1.5">
                      <label for="name" class="block text-xs font-bold text-slate-700 uppercase tracking-wider">Your Name *</label>
                      <input 
                        id="name"
                        v-model="contactForm.name"
                        type="text"
                        required
                        maxlength="100"
                        autocomplete="name"
                        class="w-full px-4 py-3 rounded-xl border border-slate-200 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                        placeholder="John Doe"
                      />
                    </div>

                    <div class="space-y-1.5">
                      <label for="email" class="block text-xs font-bold text-slate-700 uppercase tracking-wider">Email Address *</label>
                      <input 
                        id="email"
                        v-model="contactForm.email"
                        type="email"
                        required
                        maxlength="254"
                        autocomplete="email"
                        class="w-full px-4 py-3 rounded-xl border border-slate-200 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                        placeholder="john@example.com"
                      />
                    </div>
                  </div>

                  <div class="space-y-1.5">
                    <label for="phone" class="block text-xs font-bold text-slate-700 uppercase tracking-wider">Phone Number (Optional)</label>
                    <input 
                      id="phone"
                      v-model="contactForm.phone"
                      type="tel"
                      maxlength="30"
                      autocomplete="tel"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                      placeholder="+92..."
                    />
                  </div>

                  <div class="space-y-1.5">
                    <label for="message" class="block text-xs font-bold text-slate-700 uppercase tracking-wider">Message *</label>
                    <textarea 
                      id="message"
                      v-model="contactForm.message"
                      required
                      rows="4"
                      maxlength="2000"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                      placeholder="How can we help you?"
                    ></textarea>
                  </div>

                  <button 
                    type="submit"
                    class="w-full h-12 inline-flex items-center justify-center font-semibold text-sm bg-(--brand) hover:bg-(--brand-dark) text-white rounded-xl shadow-xs transition-colors"
                  >
                    Send Message
                  </button>

                  <p class="text-xs text-slate-500 text-center pt-2">
                    This form opens your email app with your message ready to send.
                  </p>

                  <div v-if="formMessage" aria-live="polite" :class="['p-4 rounded-xl text-sm font-medium', formStatus === 'error' ? 'bg-red-50 text-red-700' : 'bg-emerald-50 text-emerald-700']">
                    {{ formMessage }}
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-16 pb-24 lg:pb-16 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-12 pb-12 border-b border-slate-800">
          <div class="md:col-span-5 space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-10 rounded-xl bg-(--brand) text-white flex items-center justify-center font-bold text-lg">
                {{ bizTitle.charAt(0) }}
              </div>
              <span class="font-bold text-lg text-white tracking-tight">{{ bizTitle }}</span>
            </div>
            <p class="text-slate-400 text-sm max-w-sm leading-relaxed">
              Professional {{ bizCategory.toLowerCase() }} dedicated to patient care and oral health in {{ bizCity }}.
            </p>
          </div>

          <div class="md:col-span-3 space-y-4">
            <h4 class="text-xs font-bold uppercase tracking-widest text-slate-300">Navigation</h4>
            <ul class="space-y-2.5 text-sm text-slate-400">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
            </ul>
          </div>

          <div class="md:col-span-4 space-y-4">
            <h4 class="text-xs font-bold uppercase tracking-widest text-slate-300">Contact Information</h4>
            <ul class="space-y-3 text-sm text-slate-400">
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand) shrink-0 mt-0.5" />
                <span>{{ bizAddress }}</span>
              </li>
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4 text-(--brand) shrink-0" />
                <a :href="`tel:${bizPhone}`" class="hover:text-white transition-colors">{{ bizPhone }}</a>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ bizTitle }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <span>{{ bizCategory }}</span>
            <span>{{ bizCity }}</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3">
      <a :href="`tel:${bizPhone}`" class="flex-1 inline-flex items-center justify-center gap-2 font-semibold text-sm bg-slate-100 hover:bg-slate-200 text-slate-900 py-3 rounded-xl transition-colors">
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand-ink)" />
        <span>Call Now</span>
      </a>
      <a href="#contact" class="flex-1 inline-flex items-center justify-center font-semibold text-sm bg-(--brand) hover:bg-(--brand-dark) text-white py-3 rounded-xl shadow-xs transition-colors">
        Contact Us
      </a>
    </div>
  </div>
</template>
