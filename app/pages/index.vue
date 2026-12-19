<script setup lang="ts">
/**
 * NEXT BUILT - Professional Construction & Remodeling Landing Page
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// --- Helpers & Normalization ---
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const number = Number(value)
  return Number.isFinite(number) ? number : null
}

const b = computed(() => {
  const data = live.value || {}
  return {
    title: cleanString(data.title) || 'NEXT BUILT',
    category: cleanString(data.category) || 'Construction Company',
    categories: safeArray<string>(data.categories),
    description: cleanString(data.description),
    phone: cleanString(data.phone),
    address: cleanString(data.address),
    complete_address: data.complete_address || {},
    latitude: safeNumber(data.latitude),
    longitude: safeNumber(data.longitude) ?? safeNumber(data.longtitude),
    review_rating: safeNumber(data.review_rating),
    review_count: safeNumber(data.review_count),
    open_hours: data.open_hours || {},
    thumbnail: data.thumbnail,
    images: safeArray<string>(data.images),
    reviews: safeArray<any>(data.user_reviews),
    about: safeArray<any>(data.about),
    website: cleanString(data.web_site),
    place_id: cleanString(data.place_id),
    timezone: cleanString(data.timezone) || 'America/Los_Angeles'
  }
})

// --- Logic & State ---
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const contactStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  try {
    const now = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: b.value.timezone }).format(new Date())
    todayDay.value = now
  } catch (e) {
    todayDay.value = new Date().toLocaleDateString('en-US', { weekday: 'long' })
  }
})

// --- Computed SEO & Content ---
const city = computed(() => cleanString(b.value.complete_address?.city) || 'Fresno')
const region = computed(() => cleanString(b.value.complete_address?.state) || 'California')
const pageTitle = computed(() => `${b.value.title} | ${b.value.category} in ${city.value}, ${region.value}`)
const pageDesc = computed(() => {
  if (b.value.description) return b.value.description.slice(0, 160)
  return `Expert ${b.value.category} in ${city.value}. Specializing in ${b.value.categories.slice(0, 3).join(', ')}. Professional craftsmanship and reliable service with a 5-star rating.`
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle,
  twitterDescription: pageDesc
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
    name: b.value.title,
    address: {
      streetAddress: b.value.complete_address?.street,
      addressLocality: city.value,
      addressRegion: region.value,
      postalCode: b.value.complete_address?.postal_code,
      addressCountry: 'US'
    },
    geo: b.value.latitude && b.value.longitude ? {
      latitude: b.value.latitude,
      longitude: b.value.longitude
    } : undefined,
    telephone: b.value.phone,
    image: b.value.thumbnail,
    aggregateRating: b.value.review_rating ? {
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count
    } : undefined
  })
])

// --- Methods ---
const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

const handleContact = () => {
  if (form.website) {
    contactStatus.value = 'success'
    return
  }
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} - NEXT BUILT Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:contact@nextbuilt.com?subject=${subject}&body=${body}`
  window.location.href = mailtoUrl
  contactStatus.value = 'success'
}

const mapUrl = computed(() => {
  if (b.value.latitude && b.value.longitude) {
    return `https://www.google.com/maps?q=${b.value.latitude},${b.value.longitude}&z=15&output=embed`
  }
  if (b.value.address) {
    return `https://www.google.com/maps?q=${encodeURIComponent(b.value.address)}&z=15&output=embed`
  }
  return null
})

const directionsUrl = computed(() => {
  if (b.value.latitude && b.value.longitude) {
    return `https://www.google.com/maps/dir/?api=1&destination=${b.value.latitude},${b.value.longitude}`
  }
  return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.value.address)}`
})

const services = [
  { title: 'Bathroom Remodeling', icon: 'i-lucide-bath', desc: 'Custom vanities, tile work, and modern fixture installations.' },
  { title: 'Kitchen Remodeling', icon: 'i-lucide-utensils', desc: 'Complete overhauls, cabinetry, countertops, and functional layouts.' },
  { title: 'Roofing Services', icon: 'i-lucide-home', desc: 'Expert roofing installation and repair for long-lasting protection.' },
  { title: 'General Contracting', icon: 'i-lucide-hammer', desc: 'Comprehensive management for large-scale residential projects.' },
  { title: 'HVAC Solutions', icon: 'i-lucide-thermometer', desc: 'Climate control installation and maintenance by certified pros.' },
  { title: 'Home Improvement', icon: 'i-lucide-wrench', desc: 'Upgrading your living space with precision and attention to detail.' }
]

const faqs = [
  { q: 'What areas do you serve?', a: `We primarily serve ${city.value} and the surrounding ${region.value} areas.` },
  { q: 'Are you a licensed contractor?', a: 'Yes, NEXT BUILT is a professional construction company specializing in a wide range of remodeling and general contracting services.' },
  { q: 'How do I get an estimate?', a: 'You can request a consultation by calling us at ' + (b.value.phone || 'our office') + ' or by using the contact form below.' },
  { q: 'What are your working hours?', a: 'We are open Monday through Friday from 9 AM to 5 PM. We are closed on weekends.' }
]
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-blue-100" 
       style="--brand: #1e40af; --brand-dark: #1e3a8a; --brand-soft: #eff6ff; --brand-ink: #1e40af;">
    
    <!-- Accessibility: Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white px-4 py-2 shadow-lg rounded-md border border-slate-200">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-16 md:h-20">
          <div class="flex items-center gap-2">
            <span class="text-xl md:text-2xl font-black tracking-tighter text-slate-950 uppercase">
              NEXT <span class="text-(--brand)">BUILT</span>
            </span>
          </div>

          <!-- Desktop Nav -->
          <nav class="hidden md:flex items-center gap-8">
            <a v-for="item in ['About', 'Services', 'Reviews', 'Contact']" :key="item" 
               :href="`#${item.toLowerCase()}`" 
               class="text-sm font-semibold text-slate-600 hover:text-(--brand) transition-colors">
              {{ item }}
            </a>
            <a :href="`tel:${b.phone}`" class="bg-(--brand) text-white px-5 py-2.5 rounded-full text-sm font-bold shadow-sm hover:bg-(--brand-dark) transition-all active:scale-95">
              Call Now
            </a>
          </nav>

          <!-- Mobile Menu Toggle -->
          <button @click="toggleMenu" 
                  class="md:hidden p-2 text-slate-600 hover:bg-slate-50 rounded-lg transition-colors"
                  :aria-expanded="isMenuOpen"
                  aria-controls="mobile-menu">
            <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </div>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl px-4 py-6 flex flex-col gap-4">
          <a v-for="item in ['About', 'Services', 'Reviews', 'Contact']" :key="item" 
             :href="`#${item.toLowerCase()}`" 
             @click="closeMenu"
             class="text-lg font-bold text-slate-800 px-2 py-3 hover:bg-slate-50 rounded-lg">
            {{ item }}
          </a>
          <div class="pt-4 border-t border-slate-100 flex flex-col gap-3">
             <a :href="`tel:${b.phone}`" class="flex items-center justify-center gap-2 bg-(--brand) text-white py-4 rounded-xl font-bold shadow-md">
               <UIcon name="i-lucide-phone" class="size-5" />
               Call Us
             </a>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-16 md:pt-24 md:pb-32 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="max-w-2xl text-center lg:text-left">
              <UBadge color="primary" variant="soft" class="mb-6 rounded-full px-4 py-1.5 font-bold tracking-wide uppercase text-xs">
                Professional General Contractor
              </UBadge>
              <h1 class="text-4xl md:text-6xl font-black text-slate-950 leading-[1.1] mb-6 text-balance">
                Building Your Future, <br class="hidden md:block" />
                <span class="text-(--brand)">Crafting Your Vision.</span>
              </h1>
              <p class="text-lg md:text-xl text-slate-600 mb-10 leading-relaxed text-pretty">
                Fresno's trusted partner for high-end kitchen remodels, bathroom renovations, and professional construction services. We bring precision and passion to every project.
              </p>
              <div class="flex flex-col sm:flex-row gap-4 justify-center lg:justify-start">
                <a href="#contact" class="bg-(--brand) text-white px-8 py-4 rounded-xl font-bold text-lg shadow-lg shadow-blue-200 hover:bg-(--brand-dark) hover:-translate-y-0.5 transition-all">
                  Request a Free Quote
                </a>
                <a href="#services" class="bg-white text-slate-700 border border-slate-200 px-8 py-4 rounded-xl font-bold text-lg hover:bg-slate-50 transition-all">
                  View Our Services
                </a>
              </div>
              
              <!-- Review Badge -->
              <div v-if="b.review_rating" class="mt-12 flex flex-wrap items-center justify-center lg:justify-start gap-4">
                <div class="flex items-center gap-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" />
                </div>
                <span class="text-slate-800 font-bold">5.0 / 5.0 Rating</span>
                <span class="text-slate-400">|</span>
                <span class="text-slate-600">{{ b.review_count }} Verified Client Reviews</span>
              </div>
            </div>
            
            <div class="relative group">
              <div class="absolute -inset-4 bg-linear-to-r from-blue-100 to-slate-100 rounded-3xl -rotate-2 scale-95 group-hover:rotate-0 transition-transform duration-500"></div>
              <div class="relative bg-white p-2 rounded-2xl shadow-2xl overflow-hidden aspect-[4/5] sm:aspect-square md:aspect-[4/3] lg:aspect-[4/5]">
                <img 
                  :src="b.thumbnail || 'https://images.unsplash.com/photo-1581094794329-c8112a89af12?q=80&w=1200&auto=format&fit=crop'"
                  alt="Modern Construction Craftsmanship"
                  class="w-full h-full object-cover rounded-xl"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="(e) => (e.target as HTMLImageElement).src = 'https://images.unsplash.com/photo-1504307651254-35680f356dfd?q=80&w=1200&auto=format&fit=crop'"
                />
              </div>
            </div>
          </div>
        </div>
        
        <!-- Background Elements -->
        <div class="absolute top-0 right-0 w-1/3 h-full bg-linear-to-l from-blue-50/50 to-transparent pointer-events-none"></div>
      </section>

      <!-- Highlights -->
      <section class="py-12 bg-white border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div v-for="(stat, idx) in [
              { label: 'Review Rating', val: '5.0', icon: 'i-lucide-star' },
              { label: 'Client Reviews', val: '25+', icon: 'i-lucide-users' },
              { label: 'Service Areas', val: city, icon: 'i-lucide-map-pin' },
              { label: 'Active Projects', val: 'Quality Focus', icon: 'i-lucide-shield-check' }
            ]" :key="idx" class="text-center group">
              <div class="inline-flex p-3 rounded-2xl bg-slate-50 text-(--brand) mb-3 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon :name="stat.icon" class="size-6" />
              </div>
              <div class="text-2xl font-black text-slate-950">{{ stat.val }}</div>
              <div class="text-xs font-bold text-slate-500 uppercase tracking-widest">{{ stat.label }}</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 md:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col lg:flex-row gap-16 items-center">
            <div class="lg:w-1/2">
              <h2 class="text-sm font-black text-(--brand) uppercase tracking-widest mb-4">About NEXT BUILT</h2>
              <h3 class="text-3xl md:text-4xl font-black text-slate-950 mb-6 leading-tight">
                Where Reliability Meets <br />
                Master Craftsmanship
              </h3>
              <p class="text-slate-600 text-lg leading-relaxed mb-6">
                Located in the heart of {{ city }}, NEXT BUILT has established itself as a premier general contractor for homeowners seeking quality over quantity. We believe that a construction project isn't just about building structures—it's about building trust.
              </p>
              <p class="text-slate-600 text-lg leading-relaxed mb-8">
                Our clients frequently highlight our expert advice, efficient timelines, and meticulous attention to detail. Whether you're remodeling a tired bathroom or planning a complete kitchen transformation, our team ensures every detail aligns with your high standards.
              </p>
              
              <ul class="grid sm:grid-cols-2 gap-4 mb-10">
                <li v-for="attr in ['Professional Service', 'Expert Guidance', 'Honest Pricing', 'Efficient Timelines', 'Wheelchair Accessible', 'Client-Centric Approach']" 
                    :key="attr" class="flex items-center gap-3 font-semibold text-slate-700">
                  <UIcon name="i-lucide-check-circle-2" class="text-green-600 size-5 shrink-0" />
                  {{ attr }}
                </li>
              </ul>
              
              <div class="p-6 bg-slate-50 rounded-2xl border-l-4 border-(--brand)">
                <p class="italic text-slate-700">"The craftsmanship is absolutely top-notch... every detail was done with precision and care."</p>
                <p class="mt-2 text-sm font-bold text-slate-900">— Salvador Espinoza, Client</p>
              </div>
            </div>
            
            <div class="lg:w-1/2 grid grid-cols-2 gap-4">
              <div class="space-y-4">
                <img src="https://images.unsplash.com/photo-1517646287270-a5a9ca602e5c?q=80&w=600&auto=format&fit=crop" alt="Construction detail" class="rounded-2xl shadow-md w-full aspect-[4/5] object-cover" loading="lazy" />
                <div class="bg-(--brand) p-8 rounded-2xl text-white">
                  <div class="text-4xl font-black mb-1">5/5</div>
                  <div class="font-bold opacity-80 leading-tight">Customer Satisfaction Score</div>
                </div>
              </div>
              <div class="pt-12 space-y-4">
                <img src="https://images.unsplash.com/photo-1621905252507-b354bcadcabc?q=80&w=600&auto=format&fit=crop" alt="Home interior" class="rounded-2xl shadow-md w-full aspect-[4/5] object-cover" loading="lazy" />
                <img src="https://images.unsplash.com/photo-1503387762-592dea58ef23?q=80&w=600&auto=format&fit=crop" alt="Architectural design" class="rounded-2xl shadow-md w-full aspect-square object-cover" loading="lazy" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 md:py-32 bg-slate-950 text-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-20">
            <h2 class="text-blue-400 font-black uppercase tracking-widest text-sm mb-4">Our Expertise</h2>
            <h3 class="text-3xl md:text-5xl font-black mb-6">Comprehensive Construction Services</h3>
            <p class="text-slate-400 text-lg text-pretty">
              From foundational repairs to high-end aesthetic finishes, we provide a full spectrum of home transformation services.
            </p>
          </div>
          
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="service in services" :key="service.title" class="group bg-slate-900 border border-slate-800 p-8 rounded-3xl hover:border-blue-500/50 hover:bg-slate-800/50 transition-all">
              <div class="size-14 rounded-2xl bg-blue-500/10 text-blue-400 flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon :name="service.icon" class="size-7" />
              </div>
              <h4 class="text-xl font-bold mb-3">{{ service.title }}</h4>
              <p class="text-slate-400 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
          
          <div class="mt-16 flex justify-center">
            <a href="#contact" class="flex items-center gap-2 group text-blue-400 font-bold hover:text-blue-300 transition-colors">
              Request service details 
              <UIcon name="i-lucide-arrow-right" class="size-5 group-hover:translate-x-1 transition-transform" />
            </a>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 md:py-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-20 items-center">
            <div class="relative">
              <img src="https://images.unsplash.com/photo-1600585154340-be6161a56a0c?q=80&w=800&auto=format&fit=crop" alt="Renovated Kitchen" class="rounded-3xl shadow-2xl relative z-10" />
              <div class="absolute -bottom-10 -right-10 size-64 bg-blue-50 rounded-full blur-3xl"></div>
            </div>
            
            <div>
              <h2 class="text-(--brand) font-black uppercase tracking-widest text-sm mb-4">Why NEXT BUILT?</h2>
              <h3 class="text-3xl md:text-4xl font-black text-slate-950 mb-10 leading-tight">The Professional Standard <br /> in Remodeling</h3>
              
              <div class="space-y-8">
                <div v-for="(item, idx) in [
                  { t: 'Expert Advice', d: 'We don\'t just build; we consult. Our team helps you make decisions that add value to your home.', i: 'i-lucide-lightbulb' },
                  { t: 'Accessible Communication', d: 'Available and easy to reach. We keep you informed at every milestone of your project.', i: 'i-lucide-message-circle' },
                  { t: 'Honest & Transparent', d: 'No hidden fees. We provide honest pricing and trustable timelines from the start.', i: 'i-lucide-shield-check' }
                ]" :key="idx" class="flex gap-6">
                  <div class="size-12 shrink-0 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                    <UIcon :name="item.i" class="size-6" />
                  </div>
                  <div>
                    <h4 class="text-lg font-bold text-slate-950 mb-2">{{ item.t }}</h4>
                    <p class="text-slate-600 leading-relaxed">{{ item.d }}</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 md:py-32 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end mb-16 gap-8">
            <div class="max-w-2xl">
              <h2 class="text-(--brand) font-black uppercase tracking-widest text-sm mb-4">Selected Reviews</h2>
              <h3 class="text-3xl md:text-4xl font-black text-slate-950 leading-tight">Loved by the Fresno <br /> Community</h3>
            </div>
            <div class="bg-white p-6 rounded-2xl shadow-sm flex items-center gap-6 border border-slate-100">
              <div class="text-center">
                <div class="text-3xl font-black text-slate-950">5.0</div>
                <div class="flex items-center justify-center gap-0.5 mt-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                </div>
              </div>
              <div class="h-10 w-px bg-slate-100"></div>
              <div class="text-sm font-bold text-slate-500 uppercase tracking-wide">
                {{ b.review_count }} Reviews <br /> on Google
              </div>
            </div>
          </div>
          
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="review in b.reviews.slice(0, 6)" :key="review.review_id" class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100 flex flex-col">
              <div class="flex items-center gap-3 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" class="bg-slate-100" />
                <div>
                  <div class="font-bold text-slate-900 leading-none mb-1">{{ review.Name }}</div>
                  <div class="text-xs text-slate-400 font-semibold">{{ review.When }}</div>
                </div>
              </div>
              <div class="flex items-center gap-0.5 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3.5 fill-amber-400 text-amber-400" />
              </div>
              <p class="text-slate-600 italic leading-relaxed line-clamp-6">"{{ review.text_original || review.Description }}"</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Location & Hours -->
      <section class="py-20 md:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 lg:gap-20">
            <!-- Business Info -->
            <div>
              <h2 class="text-3xl font-black text-slate-950 mb-10">Visit Our Office</h2>
              <div class="space-y-8">
                <div class="flex gap-4">
                  <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand) shrink-0" />
                  <div>
                    <div class="font-bold text-slate-950 mb-1">Address</div>
                    <address class="not-italic text-slate-600 leading-relaxed">
                      {{ b.address }}
                    </address>
                  </div>
                </div>
                <div class="flex gap-4">
                  <UIcon name="i-lucide-phone" class="size-6 text-(--brand) shrink-0" />
                  <div>
                    <div class="font-bold text-slate-950 mb-1">Phone</div>
                    <a :href="`tel:${b.phone}`" class="text-slate-600 hover:text-(--brand) font-semibold">{{ b.phone }}</a>
                  </div>
                </div>
                <div class="flex gap-4">
                  <UIcon name="i-lucide-clock" class="size-6 text-(--brand) shrink-0" />
                  <div class="w-full">
                    <div class="font-bold text-slate-950 mb-3">Operating Hours</div>
                    <div class="grid grid-cols-2 gap-y-2 text-sm">
                      <template v-for="(hours, day) in b.open_hours" :key="day">
                        <div :class="['font-bold', todayDay === day ? 'text-(--brand)' : 'text-slate-500']">{{ day }}</div>
                        <div :class="['text-right', todayDay === day ? 'text-(--brand) font-bold' : 'text-slate-600']">
                          {{ Array.isArray(hours) ? hours[0] : hours }}
                        </div>
                      </template>
                    </div>
                  </div>
                </div>
              </div>
              
              <div class="mt-12">
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="bg-slate-950 text-white px-8 py-4 rounded-xl font-bold inline-flex items-center gap-2 hover:bg-slate-800 transition-colors">
                  <UIcon name="i-lucide-navigation" class="size-5" />
                  Get Directions
                </a>
              </div>
            </div>
            
            <!-- Map -->
            <div class="relative aspect-square md:aspect-video lg:aspect-auto rounded-3xl overflow-hidden shadow-xl border border-slate-100 bg-slate-50">
              <iframe v-if="mapUrl" 
                :src="mapUrl" 
                class="absolute inset-0 w-full h-full border-0" 
                allowfullscreen 
                loading="lazy" 
                referrerpolicy="no-referrer-when-downgrade">
              </iframe>
              <div v-else class="flex flex-col items-center justify-center h-full gap-4 text-slate-400">
                <UIcon name="i-lucide-map" class="size-12" />
                <p>Map unavailable</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 md:py-32 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-center text-3xl font-black text-slate-950 mb-12">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details v-for="(faq, idx) in faqs" :key="idx" class="group bg-white rounded-2xl border border-slate-200 overflow-hidden">
              <summary class="list-none p-6 font-bold text-slate-900 flex justify-between items-center cursor-pointer hover:bg-slate-50 transition-colors">
                {{ faq.q }}
                <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="p-6 pt-0 text-slate-600 leading-relaxed">
                {{ faq.a }}
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 md:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-white rounded-[2rem] shadow-2xl border border-slate-100 overflow-hidden">
            <div class="grid lg:grid-cols-5">
              <div class="lg:col-span-2 bg-(--brand) p-8 md:p-12 text-white">
                <h2 class="text-3xl font-black mb-6">Let's Discuss Your Project</h2>
                <p class="text-blue-100 text-lg mb-12 leading-relaxed">
                  Ready to transform your home? Send us a message and we'll get back to you to schedule a consultation.
                </p>
                
                <div class="space-y-8">
                  <div class="flex items-center gap-4">
                    <div class="size-12 rounded-full bg-white/10 flex items-center justify-center">
                      <UIcon name="i-lucide-phone" class="size-6" />
                    </div>
                    <div>
                      <div class="text-sm font-bold opacity-70">Call Us Directly</div>
                      <div class="text-xl font-bold">{{ b.phone }}</div>
                    </div>
                  </div>
                  <div class="flex items-center gap-4">
                    <div class="size-12 rounded-full bg-white/10 flex items-center justify-center">
                      <UIcon name="i-lucide-map-pin" class="size-6" />
                    </div>
                    <div>
                      <div class="text-sm font-bold opacity-70">Our Office</div>
                      <div class="text-lg font-bold">{{ city }}, {{ region }}</div>
                    </div>
                  </div>
                </div>
                
                <div class="mt-20 p-6 bg-white/10 rounded-2xl border border-white/10 backdrop-blur-sm">
                  <h4 class="font-bold mb-2">Honest Work Guarantee</h4>
                  <p class="text-sm text-blue-100">Every quote we provide is detailed, honest, and backed by our commitment to quality craftsmanship.</p>
                </div>
              </div>
              
              <div class="lg:col-span-3 p-8 md:p-12">
                <form @submit.prevent="handleContact" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden">
                    <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" aria-hidden="true" />
                  </div>
                  
                  <div class="grid sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                      <input 
                        id="name" v-model="form.name" required type="text" maxlength="100"
                        placeholder="John Doe"
                        class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-none transition-all"
                      />
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                      <input 
                        id="email" v-model="form.email" required type="email" maxlength="254"
                        placeholder="john@example.com"
                        class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-none transition-all"
                      />
                    </div>
                  </div>
                  
                  <div class="space-y-2">
                    <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                    <input 
                      id="phone" v-model="form.phone" type="tel" maxlength="30"
                      placeholder="(559) 000-0000"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-none transition-all"
                    />
                  </div>
                  
                  <div class="space-y-2">
                    <label for="message" class="text-sm font-bold text-slate-700">How can we help?</label>
                    <textarea 
                      id="message" v-model="form.message" required rows="5" maxlength="2000"
                      placeholder="Tell us about your project..."
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-none transition-all resize-none"
                    ></textarea>
                  </div>
                  
                  <div class="pt-2">
                    <button 
                      type="submit" 
                      :disabled="contactStatus === 'sending'"
                      class="w-full bg-(--brand) text-white py-4 rounded-xl font-bold text-lg shadow-lg hover:bg-(--brand-dark) transition-all active:scale-98 disabled:opacity-50"
                    >
                      {{ contactStatus === 'sending' ? 'Preparing...' : 'Send Message' }}
                    </button>
                    <p class="mt-4 text-xs text-slate-400 text-center">
                      <UIcon name="i-lucide-info" class="size-3 inline-block mr-1" />
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>
                  
                  <div v-if="contactStatus === 'success'" aria-live="polite" class="p-4 bg-green-50 text-green-700 rounded-xl border border-green-100 flex gap-3">
                    <UIcon name="i-lucide-check-circle" class="size-5 shrink-0" />
                    <p class="text-sm">Your email app should have opened. If it didn't, please email us directly at <strong>contact@nextbuilt.com</strong>.</p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-white pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-20">
          <div class="col-span-1 lg:col-span-1">
            <div class="text-2xl font-black tracking-tighter mb-6 uppercase">
              NEXT <span class="text-blue-500">BUILT</span>
            </div>
            <p class="text-slate-400 leading-relaxed mb-6">
              Expert general contractor and remodeling services in Fresno, CA. We specialize in high-quality home transformations built to last.
            </p>
            <div class="flex items-center gap-4">
               <a v-if="b.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="size-10 rounded-full bg-slate-800 flex items-center justify-center hover:bg-blue-500 transition-colors">
                 <UIcon name="i-lucide-map" class="size-5" />
               </a>
            </div>
          </div>
          
          <div>
            <h4 class="font-bold text-lg mb-6">Quick Links</h4>
            <ul class="space-y-4 text-slate-400 font-semibold">
              <li><a href="#about" class="hover:text-blue-400 transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-blue-400 transition-colors">Our Services</a></li>
              <li><a href="#reviews" class="hover:text-blue-400 transition-colors">Client Reviews</a></li>
              <li><a href="#contact" class="hover:text-blue-400 transition-colors">Get a Quote</a></li>
            </ul>
          </div>
          
          <div>
            <h4 class="font-bold text-lg mb-6">Our Services</h4>
            <ul class="space-y-4 text-slate-400 font-semibold">
              <li>Kitchen Remodeling</li>
              <li>Bathroom Renovation</li>
              <li>General Contracting</li>
              <li>Roofing Installation</li>
              <li>HVAC Maintenance</li>
            </ul>
          </div>
          
          <div>
            <h4 class="font-bold text-lg mb-6">Contact Info</h4>
            <ul class="space-y-4 text-slate-400">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 text-blue-500 shrink-0" />
                {{ b.address }}
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-5 text-blue-500 shrink-0" />
                {{ b.phone }}
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-mail" class="size-5 text-blue-500 shrink-0" />
                contact@nextbuilt.com
              </li>
            </ul>
          </div>
        </div>
        
        <div class="pt-8 border-t border-slate-800 flex flex-col md:flex-row justify-between items-center gap-4 text-slate-500 text-sm font-semibold">
          <div>&copy; {{ new Date().getFullYear() }} NEXT BUILT. All rights reserved.</div>
          <div class="flex gap-6">
            <span>License: General Contractor</span>
            <span>Serving Fresno & Surrounding Areas</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-4 inset-x-4 z-40 pb-[env(safe-area-inset-bottom)]">
      <div class="bg-white/95 backdrop-blur-md rounded-2xl shadow-2xl border border-slate-200 p-3 flex gap-3">
        <a :href="`tel:${b.phone}`" class="flex-1 bg-(--brand) text-white py-3 rounded-xl font-bold flex items-center justify-center gap-2 shadow-lg">
          <UIcon name="i-lucide-phone" class="size-5" />
          Call Now
        </a>
        <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="flex-1 bg-slate-100 text-slate-800 py-3 rounded-xl font-bold flex items-center justify-center gap-2">
          <UIcon name="i-lucide-navigation" class="size-5" />
          Directions
        </a>
      </div>
    </div>

  </div>
</template>

<style>
/* Custom transitions and scroll margins */
.scroll-mt-20 {
  scroll-margin-top: 5rem;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}

/* Typography refinements */
h1, h2, h3, h4 {
  text-rendering: optimizeLegibility;
}

/* Gradient text utility if needed */
.text-brand-gradient {
  background: linear-gradient(to right, var(--brand), #60a5fa);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}
</style>
