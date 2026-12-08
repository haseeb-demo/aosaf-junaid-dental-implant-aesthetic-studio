<script setup lang="ts">
import { ref, computed, onMounted } from '#imports'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single business data source fallback
const b = computed(() => live.value || {
  title: "Aosaf & Junaid Dental Implant & Aesthetic Studio",
  category: "Dental clinic",
  categories: ["Dental clinic"],
  address: "7 D2, Aosaf & Junaid Dental Implant & Aesthetic Studio, D.H.A. Phase 7 Phase 2 Commercial Area Defence Housing Authority, Karachi, 75500, Pakistan",
  open_hours: {
    Friday: ["3–9 PM"],
    Monday: ["3–9 PM"],
    Saturday: ["3–9 PM"],
    Sunday: ["Closed"],
    Thursday: ["3–9 PM"],
    Tuesday: ["3–9 PM"],
    Wednesday: ["3–9 PM"]
  },
  phone: "+92 313 3650800",
  review_count: 2,
  review_rating: 5,
  latitude: 24.8303747,
  longitude: 67.07395319999999,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLf63YaWCR2lxbLmPlW0-G_JNZFQj0WADVlRV8stIvOH80snw-IMuhhXQKSSFJ7YFIiZnUX7Q5_MNu_z-1QanS_cBbfgfVSVPNHKAn4i4wUvzBc7UXesJvHIzzbdgTi2qgQ7CM4K2aE6JrU-=w408-h720-k-no",
  timezone: "Asia/Karachi",
  complete_address: {
    borough: "D.H.A. Phase 7 Phase 2 Commercial Area Defence Housing Authority",
    street: "7 D2",
    city: "Karachi",
    postal_code: "75500",
    country: "PK"
  },
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [{ name: "Wheelchair accessible seating", enabled: true }]
    }
  ],
  user_reviews: [
    {
      Name: "Anjum Shah",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWMwFkD1V3Mgyr47TrlpZi8r9qKldRMmu7YMoL0tRRY-GXWCYiu=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "One of the finest dental implant studio, highly recommend to those who are seeking the best place for their dental health and their routine checkup",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLfByWr1iyafZge5cnNhujfdd0uHV8ZrzNb9BuTE6nGnS9d1KJtG3fdlO81ic8wLqFrL1W3hJzkPJVPtjsl-hRnwqOsMyQf4flI8lGlWaSuCJLacGe7Aq8RhjQarNKPAc2Wu7olpBQ=k-no"
      ],
      When: "3 years ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSUNoaGFPR2tnRRAB",
      published_at: "2023-02-17T15:30:12.10742Z"
    },
    {
      Name: "Fahad Raza",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUSKZzS40foS0Kjdcpxrcv_ds5Fk6iezGlxzpSjCmg6mtb1mV0=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Had a very good experience. Doctors are very professional and polite they tell you each and everything about the procedure and address the patient's concerns. I really recommend to those who need dental and aesthetic services for them and their family.",
      Images: null,
      When: "3 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSURKcXQtSlVREAE",
      published_at: "2023-07-14T22:16:39.589483Z"
    }
  ]
})

// SEO & Metadata
const title = computed(() => `${b.value?.title || 'Dental Clinic'} | ${b.value?.category || 'Dental Care'} in ${b.value?.complete_address?.city || 'Karachi'}`)
const description = computed(() => `Professional dental implant and aesthetic studio located in ${b.value?.complete_address?.borough || 'Karachi'}. Offering personalized dental care, professional consultations, and treatments.`)

useSeoMeta({
  title: title,
  description: description,
  ogTitle: title,
  ogDescription: description,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: title,
  twitterDescription: description
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory Open Graph Images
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
  defineWebPage({
    name: title
  }),
  defineWebSite({
    name: title
  }),
  defineLocalBusiness({
    name: b.value?.title,
    image: b.value?.thumbnail,
    telephone: b.value?.phone,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    priceRange: b.value?.price_range || '$$',
    aggregateRating: b.value?.review_count ? {
      ratingValue: b.value?.review_rating,
      reviewCount: b.value?.review_count
    } : undefined
  })
])

// Mobile Menu State
const mobileMenuOpen = ref(false)
const closeMobileMenu = () => { mobileMenuOpen.value = false }

// Today's Day state
const currentDay = ref('')
onMounted(() => {
  try {
    const tz = b.value?.timezone || 'Asia/Karachi'
    currentDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz }).format(new Date())
  } catch {
    currentDay.value = new Date().toLocaleDateString('en-US', { weekday: 'long' })
  }
})

// Contact Form State
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

const handleContactSubmit = () => {
  if (form.value.website) {
    // Honeypot triggered silently
    formStatus.value = 'success'
    formMessage.value = 'Your message has been prepared.'
    return
  }

  const name = form.value.name.trim()
  const email = form.value.email.trim()
  const message = form.value.message.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formMessage.value = 'Please complete all required fields.'
    return
  }

  const recipient = 'info@aosafjunaiddental.com' 
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${form.value.phone.trim() || 'N/A'}\n\nMessage:\n${message}`)

  formStatus.value = 'success'
  formMessage.value = `Your email app should have opened. If it did not, contact us directly at ${recipient}.`

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
}

// Gallery Images
const galleryImages = computed(() => {
  const imgs: string[] = []
  if (b.value?.thumbnail) imgs.push(b.value.thumbnail)
  if (Array.isArray(b.value?.images)) {
    b.value.images.forEach(img => { if (img) imgs.push(img) })
  }
  if (Array.isArray(b.value?.user_reviews)) {
    b.value.user_reviews.forEach(rev => {
      if (Array.isArray(rev?.Images)) {
        rev.Images.forEach(img => { if (img) imgs.push(img) })
      }
    })
  }
  return Array.from(new Set(imgs)).slice(0, 9)
})

// Reviews List
const reviewsList = computed(() => {
  const list: any[] = []
  if (Array.isArray(b.value?.user_reviews)) {
    b.value.user_reviews.forEach(r => {
      const text = r?.text_original || r?.Description || r?.text_translated
      if (text) list.push(r)
    })
  }
  return list.slice(0, 6)
})

// Map URL
const mapEmbedUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) {
    return `https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`
  }
  const addr = encodeURIComponent(b.value?.address || '')
  return addr ? `https://maps.google.com/maps?q=${addr}&z=15&output=embed` : ''
})

const directionsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) {
    return `https://www.google.com/maps/search/?api=1&query=${lat},${lng}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.value?.address || '')}`
})

// FAQs
const faqs = computed(() => [
  {
    q: "What are your opening hours?",
    a: `We are open Monday through Saturday from 3:00 PM to 9:00 PM. We are closed on Sundays.`
  },
  {
    q: "Where is the clinic located?",
    a: `Our studio is located at ${b.value?.address || '7 D2, D.H.A. Phase 7 Phase 2 Commercial Area, Karachi, Pakistan'}.`
  },
  {
    q: "How can I book an appointment or consultation?",
    a: `You can reach us directly via phone at ${b.value?.phone || '+92 313 3650800'} or send an enquiry using our contact form.`
  },
  {
    q: "Is wheelchair access available?",
    a: `Yes, wheelchair accessible seating and amenities are available at our studio.`
  }
])
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 font-sans antialiased selection:bg-teal-100 selection:text-teal-900" style="--brand: #0f766e; --brand-dark: #115e59; --brand-soft: #f0fdfa; --brand-ink: #134e4a;">
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-900">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#hero" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold text-lg shadow-xs group-hover:bg-(--brand) group-hover:text-white transition-colors">
            {{ (b?.title || 'A').charAt(0) }}
          </div>
          <div class="flex flex-col">
            <span class="font-semibold text-slate-900 text-sm sm:text-base tracking-tight line-clamp-1 max-w-[240px] sm:max-w-xs">
              {{ b?.title || 'Dental Studio' }}
            </span>
            <span class="text-xs text-slate-500">
              {{ b?.category || 'Dental Clinic' }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#gallery" class="hover:text-(--brand) transition-colors" v-if="galleryImages.length">Gallery</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors" v-if="reviewsList.length">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <!-- Header CTA -->
        <div class="hidden sm:flex items-center gap-4">
          <a 
            v-if="b?.phone" 
            :href="`tel:${b.phone}`"
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-(--brand) text-white font-medium text-sm hover:bg-(--brand-dark) transition-all shadow-xs"
          >
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call Now</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          type="button"
          class="md:hidden p-2 rounded-xl text-slate-700 hover:bg-slate-100 transition-colors"
          @click="mobileMenuOpen = !mobileMenuOpen"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div 
        id="mobile-menu"
        v-if="mobileMenuOpen" 
        class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl py-6 px-6 flex flex-col gap-4 animate-in fade-in slide-in-from-top-2 duration-200"
      >
        <a href="#about" class="text-base font-medium text-slate-800 hover:text-(--brand)" @click="closeMobileMenu">About</a>
        <a href="#services" class="text-base font-medium text-slate-800 hover:text-(--brand)" @click="closeMobileMenu">Services</a>
        <a href="#gallery" class="text-base font-medium text-slate-800 hover:text-(--brand)" @click="closeMobileMenu" v-if="galleryImages.length">Gallery</a>
        <a href="#reviews" class="text-base font-medium text-slate-800 hover:text-(--brand)" @click="closeMobileMenu" v-if="reviewsList.length">Reviews</a>
        <a href="#hours" class="text-base font-medium text-slate-800 hover:text-(--brand)" @click="closeMobileMenu">Hours</a>
        <a href="#contact" class="text-base font-medium text-slate-800 hover:text-(--brand)" @click="closeMobileMenu">Contact</a>
        <div class="pt-4 border-t border-slate-100 flex flex-col gap-3" v-if="b?.phone">
          <a 
            :href="`tel:${b.phone}`"
            class="w-full inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl bg-(--brand) text-white font-medium text-sm hover:bg-(--brand-dark) transition-colors shadow-xs"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call {{ b.phone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section id="hero" class="relative overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-32 bg-linear-to-b from-teal-50/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 flex flex-col items-start gap-6">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs sm:text-sm font-semibold border border-teal-100 shadow-2xs">
                <UIcon name="i-lucide-shield-check" class="size-4 text-(--brand)" />
                <span>Professional {{ b?.category || 'Dental Studio' }}</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-slate-900 text-balance leading-tight">
                {{ b?.title || 'Advanced Dental Care & Aesthetic Studio' }}
              </h1>

              <p class="text-lg text-slate-600 text-pretty max-w-2xl leading-relaxed">
                Dedicated dental implant and aesthetic studio providing routine checkups, professional procedures, and comprehensive oral health care in {{ b?.complete_address?.borough || b?.complete_address?.city || 'Karachi' }}.
              </p>

              <!-- Ratings Badge -->
              <div class="flex items-center gap-4 py-1" v-if="b?.review_count && b?.review_count > 0">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <span class="text-sm font-semibold text-slate-800">
                  {{ b.review_rating }} out of 5 stars ({{ b.review_count }} {{ b.review_count === 1 ? 'review' : 'reviews' }})
                </span>
              </div>

              <!-- CTAs -->
              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a 
                  v-if="b?.phone"
                  :href="`tel:${b.phone}`"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-(--brand) text-white font-semibold text-base hover:bg-(--brand-dark) transition-all shadow-md shadow-teal-900/10 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5" />
                  <span>Call {{ b.phone }}</span>
                </a>
                <a 
                  href="#contact"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-white text-slate-800 font-semibold text-base border border-slate-200 hover:bg-slate-50 transition-all focus:outline-hidden focus:ring-2 focus:ring-slate-400 focus:ring-offset-2"
                >
                  <UIcon name="i-lucide-mail" class="size-5 text-slate-500" />
                  <span>Send Enquiry</span>
                </a>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-linear-to-tr from-teal-200/50 to-emerald-100/50 rounded-3xl blur-2xl -z-10"></div>
                <div class="relative rounded-3xl overflow-hidden border border-slate-200/80 shadow-2xl bg-white aspect-4/5">
                  <img 
                    v-if="b?.thumbnail"
                    :src="b.thumbnail"
                    :alt="b?.title || 'Clinic Thumbnail'"
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center bg-slate-100 text-slate-400 p-8 text-center">
                    <UIcon name="i-lucide-stethoscope" class="size-16 text-(--brand) mb-3" />
                    <span class="font-semibold text-slate-700 text-lg">{{ b?.title }}</span>
                    <span class="text-sm mt-1">Professional Clinical Environment</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-slate-200 bg-slate-50 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="flex flex-col items-center p-4 bg-white rounded-2xl border border-slate-200/60 shadow-2xs">
              <div class="size-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center mb-3">
                <UIcon name="i-lucide-award" class="size-5" />
              </div>
              <span class="text-xs uppercase tracking-wider font-semibold text-slate-500">Rating</span>
              <span class="text-lg font-bold text-slate-900 mt-0.5">{{ b?.review_rating ? `${b.review_rating} / 5.0` : 'Top Rated' }}</span>
            </div>

            <div class="flex flex-col items-center p-4 bg-white rounded-2xl border border-slate-200/60 shadow-2xs">
              <div class="size-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center mb-3">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </div>
              <span class="text-xs uppercase tracking-wider font-semibold text-slate-500">Location</span>
              <span class="text-sm font-bold text-slate-900 mt-1 line-clamp-1">{{ b?.complete_address?.city || 'Karachi' }}</span>
            </div>

            <div class="flex flex-col items-center p-4 bg-white rounded-2xl border border-slate-200/60 shadow-2xs">
              <div class="size-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center mb-3">
                <UIcon name="i-lucide-clock" class="size-5" />
              </div>
              <span class="text-xs uppercase tracking-wider font-semibold text-slate-500">Open Hours</span>
              <span class="text-sm font-bold text-slate-900 mt-1">Mon–Sat: 3–9 PM</span>
            </div>

            <div class="flex flex-col items-center p-4 bg-white rounded-2xl border border-slate-200/60 shadow-2xs">
              <div class="size-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center mb-3">
                <UIcon name="i-lucide-accessibility" class="size-5" />
              </div>
              <span class="text-xs uppercase tracking-wider font-semibold text-slate-500">Accessibility</span>
              <span class="text-sm font-bold text-slate-900 mt-1">Wheelchair Accessible</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-(--brand)">
                About Our Studio
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 text-balance">
                Committed to Exceptional Dental Health & Aesthetics
              </h2>
              <p class="text-base sm:text-lg text-slate-600 leading-relaxed">
                Located in the commercial hub of {{ b?.complete_address?.borough || 'Karachi' }}, our studio provides comprehensive dental care ranging from routine health checkups to advanced dental implants. Patient comfort, professional precision, and transparent communication are at the heart of our practice.
              </p>
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-slate-900">Professional Dental Implants</h3>
                    <p class="text-sm text-slate-600">State-of-the-art implant solutions tailored to your individual restorative needs.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-slate-900">Routine Checkups & Aesthetic Care</h3>
                    <p class="text-sm text-slate-600">Comprehensive examinations and aesthetic dental services for you and your family.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-slate-900">Patient-Centric Approach</h3>
                    <p class="text-sm text-slate-600">Our polite and experienced team thoroughly explains every procedure to address your concerns.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4">
                  <div class="rounded-2xl overflow-hidden shadow-lg border border-slate-200 aspect-square bg-slate-100">
                    <img 
                      v-if="galleryImages[0]" 
                      :src="galleryImages[0]" 
                      alt="Clinic preview" 
                      class="w-full h-full object-cover" 
                      loading="lazy" 
                      referrerpolicy="no-referrer"
                      @error="($event.target as HTMLElement).style.display = 'none'"
                    />
                  </div>
                  <div class="p-6 rounded-2xl bg-(--brand-soft) border border-teal-100 flex flex-col justify-center">
                    <span class="text-3xl font-bold text-(--brand)">5.0</span>
                    <span class="text-sm font-medium text-slate-700 mt-1">Highly rated by our patients for attentive care.</span>
                  </div>
                </div>
                <div class="space-y-4 pt-8">
                  <div class="p-6 rounded-2xl bg-slate-900 text-white flex flex-col justify-center">
                    <span class="text-sm uppercase tracking-wider text-teal-400 font-semibold">Hours</span>
                    <span class="text-lg font-bold mt-1">Mon–Sat: 3–9 PM</span>
                    <span class="text-xs text-slate-400 mt-2">Convenient afternoon and evening slots available.</span>
                  </div>
                  <div class="rounded-2xl overflow-hidden shadow-lg border border-slate-200 aspect-square bg-slate-100" v-if="galleryImages[1]">
                    <img 
                      :src="galleryImages[1]" 
                      alt="Dental studio interior" 
                      class="w-full h-full object-cover" 
                      loading="lazy" 
                      referrerpolicy="no-referrer"
                      @error="($event.target as HTMLElement).style.display = 'none'"
                    />
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 lg:py-28 bg-slate-50 border-y border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand)">Our Offerings</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 mt-2 text-balance">
              Specialized Dental & Aesthetic Treatments
            </h2>
            <p class="text-base sm:text-lg text-slate-600 mt-4 text-pretty">
              Comprehensive care delivered with professional expertise to protect your oral health and enhance your smile.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-slate-200/80 shadow-2xs flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-activity" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-3">Dental Implants</h3>
                <p class="text-slate-600 leading-relaxed text-sm">
                  One of the finest dental implant studios. Durable, natural-looking tooth replacement solutions designed for longevity and comfort.
                </p>
              </div>
              <div class="pt-6 border-t border-slate-100 mt-6 flex items-center gap-2 text-sm font-semibold text-(--brand)">
                <span>Professional procedure</span>
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-slate-200/80 shadow-2xs flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-smile" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-3">Aesthetic Services</h3>
                <p class="text-slate-600 leading-relaxed text-sm">
                  Enhance your smile and facial aesthetics with expert dental aesthetic treatments tailored to your personal goals.
                </p>
              </div>
              <div class="pt-6 border-t border-slate-100 mt-6 flex items-center gap-2 text-sm font-semibold text-(--brand)">
                <span>Personalized care</span>
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-slate-200/80 shadow-2xs flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-clipboard-check" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-3">Routine Health Checkups</h3>
                <p class="text-slate-600 leading-relaxed text-sm">
                  Preventive cleanings, diagnostic examinations, and routine checkups to maintain optimal dental health for you and your family.
                </p>
              </div>
              <div class="pt-6 border-t border-slate-100 mt-6 flex items-center gap-2 text-sm font-semibold text-(--brand)">
                <span>Family friendly</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section id="gallery" class="py-20 lg:py-28 bg-white scroll-mt-24" v-if="galleryImages.length >= 2">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand)">Visual Tour</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 mt-2 text-balance">
              Studio & Patient Gallery
            </h2>
            <p class="text-base sm:text-lg text-slate-600 mt-4 text-pretty">
              A glimpse into our professional studio environment and shared patient experiences.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(img, idx) in galleryImages" 
              :key="idx" 
              class="rounded-2xl overflow-hidden border border-slate-200/80 shadow-sm aspect-4/3 bg-slate-100 group"
            >
              <img 
                :src="img" 
                :alt="`Studio image ${idx + 1}`" 
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500" 
                loading="lazy" 
                referrerpolicy="no-referrer"
                @error="($event.target as HTMLElement).style.display = 'none'"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-slate-50 border-y border-slate-200/80 scroll-mt-24" v-if="reviewsList.length">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand)">Patient Feedback</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 mt-2 text-balance">
              Selected Reviews
            </h2>
            <p class="text-base sm:text-lg text-slate-600 mt-4 text-pretty">
              Read what our patients say about their experience at our dental implant and aesthetic studio.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div 
              v-for="(review, index) in reviewsList" 
              :key="review?.review_id || index"
              class="bg-white p-8 rounded-2xl border border-slate-200/80 shadow-2xs flex flex-col justify-between"
            >
              <div>
                <div class="flex items-center justify-between mb-4">
                  <div class="flex items-center gap-1 text-amber-500">
                    <UIcon v-for="i in (review?.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span class="text-xs text-slate-400" v-if="review?.When">{{ review.When }}</span>
                </div>
                <p class="text-slate-700 text-base leading-relaxed italic mb-6">
                  "{{ review?.text_original || review?.Description }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-slate-100">
                <div class="size-10 rounded-full bg-teal-100 text-(--brand) font-semibold flex items-center justify-center overflow-hidden shrink-0">
                  <img 
                    v-if="review?.ProfilePicture" 
                    :src="review.ProfilePicture" 
                    :alt="review?.Name || 'Reviewer'" 
                    class="w-full h-full object-cover" 
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <span v-else>{{ (review?.Name || 'P').charAt(0) }}</span>
                </div>
                <div>
                  <h3 class="font-semibold text-slate-900 text-sm">{{ review?.Name || 'Verified Patient' }}</h3>
                  <span class="text-xs text-slate-500">Google Review</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-white scroll-mt-24">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-bold uppercase tracking-wider text-(--brand)">Schedule</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 text-balance">
                Opening Hours
              </h2>
              <p class="text-base text-slate-600 leading-relaxed">
                We are open six days a week for scheduled visits and consultations. Please contact us in advance to schedule your appointment.
              </p>
              <div v-if="b?.phone" class="pt-2">
                <a 
                  :href="`tel:${b.phone}`"
                  class="inline-flex items-center gap-2 px-5 py-3 rounded-xl bg-(--brand) text-white font-medium text-sm hover:bg-(--brand-dark) transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-phone" class="size-4" />
                  <span>Call to Schedule: {{ b.phone }}</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-slate-50 rounded-3xl p-6 sm:p-8 border border-slate-200/80 shadow-xs">
                <div class="divide-y divide-slate-200">
                  <div 
                    v-for="(times, day) in (b?.open_hours || {})" 
                    :key="day"
                    class="py-4 flex items-center justify-between text-sm sm:text-base first:pt-0 last:pb-0"
                    :class="{ 'font-semibold text-(--brand)': currentDay === day }"
                  >
                    <div class="flex items-center gap-2">
                      <span>{{ day }}</span>
                      <span v-if="currentDay === day" class="text-xs bg-(--brand-soft) text-(--brand-ink) px-2 py-0.5 rounded-full font-medium">Today</span>
                    </div>
                    <span :class="{ 'text-rose-600 font-medium': Array.isArray(times) && times.includes('Closed'), 'text-slate-700': !(Array.isArray(times) && times.includes('Closed')) }">
                      {{ Array.isArray(times) ? times.join(', ') : times }}
                    </span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-slate-50 border-y border-slate-200/80 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand)">Questions & Answers</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 mt-2 text-balance">
              Frequently Asked Questions
            </h2>
            <p class="text-base text-slate-600 mt-4 text-pretty">
              Find answers to common questions about our studio, hours, and services.
            </p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(faq, idx) in faqs" 
              :key="idx"
              class="group bg-white rounded-2xl border border-slate-200/80 p-6 shadow-2xs open:border-(--brand) transition-all"
            >
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-slate-900 text-base sm:text-lg list-none">
                <span>{{ faq.q }}</span>
                <span class="size-8 rounded-full bg-slate-100 flex items-center justify-center text-slate-600 group-open:bg-(--brand-soft) group-open:text-(--brand) transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-base leading-relaxed">
                {{ faq.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-white scroll-mt-24" v-if="b?.address">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-bold uppercase tracking-wider text-(--brand)">Find Us</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 text-balance">
                Our Location
              </h2>
              <p class="text-base text-slate-600 leading-relaxed">
                {{ b.address }}
              </p>
              <div class="flex flex-col gap-3 pt-2">
                <a 
                  v-if="b?.phone"
                  :href="`tel:${b.phone}`"
                  class="inline-flex items-center gap-3 text-slate-800 hover:text-(--brand) font-medium text-base transition-colors"
                >
                  <div class="size-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <span>{{ b.phone }}</span>
                </a>
                <a 
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-3 text-slate-800 hover:text-(--brand) font-medium text-base transition-colors"
                >
                  <div class="size-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-3xl overflow-hidden border border-slate-200 shadow-xl h-[400px] bg-slate-100">
                <iframe 
                  v-if="mapEmbedUrl"
                  :src="mapEmbedUrl" 
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen="" 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Studio Location Map"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-slate-50 border-t border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-bold uppercase tracking-wider text-(--brand)">Get In Touch</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 text-balance">
                Contact Our Studio
              </h2>
              <p class="text-base text-slate-600 leading-relaxed">
                Have questions about our dental services, implants, or consultations? Reach out via phone or send us a direct enquiry using the form.
              </p>

              <div class="space-y-4 pt-4">
                <div v-if="b?.phone" class="flex items-center gap-4">
                  <div class="size-12 rounded-xl bg-white shadow-xs border border-slate-200 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-slate-500 font-medium block">Phone</span>
                    <a :href="`tel:${b.phone}`" class="font-semibold text-slate-900 hover:text-(--brand) transition-colors">{{ b.phone }}</a>
                  </div>
                </div>

                <div v-if="b?.address" class="flex items-center gap-4">
                  <div class="size-12 rounded-xl bg-white shadow-xs border border-slate-200 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-slate-500 font-medium block">Address</span>
                    <span class="font-semibold text-slate-900 text-sm">{{ b.address }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="lg:col-span-7">
              <div class="bg-white rounded-3xl p-8 sm:p-10 border border-slate-200/80 shadow-xl">
                <h3 class="text-xl font-bold text-slate-900 mb-2">Send an Enquiry</h3>
                <p class="text-sm text-slate-600 mb-6">Complete the form below to prepare an email directly to our practice.</p>

                <form @submit.prevent="handleContactSubmit" class="space-y-5">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="form.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                    <div class="space-y-2">
                      <label for="name" class="block text-sm font-semibold text-slate-700">Name <span class="text-rose-500">*</span></label>
                      <input 
                        type="text" 
                        id="name" 
                        v-model="form.name" 
                        required 
                        maxlength="100"
                        autocomplete="name"
                        placeholder="Your full name"
                        class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm bg-slate-50/50"
                      />
                    </div>

                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-semibold text-slate-700">Email <span class="text-rose-500">*</span></label>
                      <input 
                        type="email" 
                        id="email" 
                        v-model="form.email" 
                        required 
                        maxlength="254"
                        autocomplete="email"
                        placeholder="your.email@example.com"
                        class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm bg-slate-50/50"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="block text-sm font-semibold text-slate-700">Phone (Optional)</label>
                    <input 
                      type="tel" 
                      id="phone" 
                      v-model="form.phone" 
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 XXX XXXXXXX"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm bg-slate-50/50"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-semibold text-slate-700">Message <span class="text-rose-500">*</span></label>
                    <textarea 
                      id="message" 
                      v-model="form.message" 
                      required 
                      rows="4" 
                      maxlength="2000"
                      placeholder="How can we help you with your dental care?"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm bg-slate-50/50 resize-none"
                    ></textarea>
                  </div>

                  <div v-if="formMessage" :class="{'text-emerald-700 bg-emerald-50 border-emerald-200': formStatus === 'success', 'text-rose-700 bg-rose-50 border-rose-200': formStatus === 'error'}" class="p-4 rounded-xl border text-sm font-medium" aria-live="polite">
                    {{ formMessage }}
                  </div>

                  <div class="pt-2 flex flex-col gap-3">
                    <button 
                      type="submit" 
                      class="w-full h-12 inline-flex items-center justify-center gap-2 px-6 rounded-xl bg-(--brand) text-white font-semibold text-base hover:bg-(--brand-dark) transition-all shadow-md shadow-teal-900/10 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2 cursor-pointer"
                    >
                      <UIcon name="i-lucide-send" class="size-5" />
                      <span>Send Message</span>
                    </button>
                    <span class="text-xs text-slate-500 text-center">
                      This form opens your email app with your message ready to send.
                    </span>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-16 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-10 mb-12">
          <div class="space-y-4">
            <span class="text-white font-bold text-lg block">{{ b?.title || 'Dental Studio' }}</span>
            <p class="text-sm text-slate-400 leading-relaxed">
              Professional dental implant and aesthetic studio dedicated to exceptional patient care and oral health.
            </p>
          </div>

          <div class="space-y-4">
            <span class="text-white font-semibold text-sm block">Quick Links</span>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <span class="text-white font-semibold text-sm block">Hours</span>
            <p class="text-sm text-slate-400">
              Monday – Saturday<br />
              3:00 PM – 9:00 PM<br />
              Sunday: Closed
            </p>
          </div>

          <div class="space-y-4">
            <span class="text-white font-semibold text-sm block">Contact</span>
            <p class="text-sm text-slate-400" v-if="b?.phone">
              Phone: <a :href="`tel:${b.phone}`" class="text-teal-400 hover:underline">{{ b.phone }}</a>
            </p>
            <p class="text-sm text-slate-400">
              {{ b?.address }}
            </p>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs">
          <span>&copy; {{ new Date().getFullYear() }} {{ b?.title || 'Dental Studio' }}. All rights reserved.</span>
          <span>Professional Dental Care</span>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white/95 backdrop-blur-md border-t border-slate-200 p-4 z-30 pb-[env(safe-area-inset-bottom)] flex items-center gap-3">
      <a 
        v-if="b?.phone"
        :href="`tel:${b.phone}`"
        class="flex-1 inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl bg-(--brand) text-white font-semibold text-sm shadow-sm"
      >
        <UIcon name="i-lucide-phone" class="size-4" />
        <span>Call Now</span>
      </a>
      <a 
        href="#contact"
        class="flex-1 inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl bg-slate-100 text-slate-800 font-semibold text-sm border border-slate-200"
      >
        <UIcon name="i-lucide-mail" class="size-4 text-slate-600" />
        <span>Enquire</span>
      </a>
    </div>
  </div>
</template>
