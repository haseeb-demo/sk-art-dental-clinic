<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

useSeoMeta({
  title: 'SK Art Dental Clinic | Dental clinic in Karachi',
  description: 'Professional, reliable, and affordable dental care at SK Art Dental Clinic in D.H.A Phase II Extension, Karachi. Led by Dr. Sunil Kumar.',
  ogTitle: 'SK Art Dental Clinic | Dental clinic in Karachi',
  ogDescription: 'Professional, reliable, and affordable dental care at SK Art Dental Clinic in D.H.A Phase II Extension, Karachi. Led by Dr. Sunil Kumar.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'SK Art Dental Clinic | Dental clinic in Karachi',
  twitterDescription: 'Professional, reliable, and affordable dental care at SK Art Dental Clinic in D.H.A Phase II Extension, Karachi. Led by Dr. Sunil Kumar.'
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

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const defaultData = {
  longitude: 67.0709145,
  latitude: 24.834073699999998,
  title: "SK Art Dental Clinic",
  category: "Dental clinic",
  categories: ["Dental clinic"],
  address: "12th Commercial St, D.H.A Phase II Extension Phase 2 Commercial Area Defence Housing Authority, Karachi, 75500, Pakistan",
  open_hours: {
    Friday: ["4–9 PM"],
    Monday: ["Closed"],
    Saturday: ["4–9 PM"],
    Sunday: ["Closed"],
    Thursday: ["4–9 PM"],
    Tuesday: ["Closed"],
    Wednesday: ["4–9 PM"]
  },
  phone: "+92 348 2683858",
  review_count: 40,
  review_rating: 5,
  timezone: "Asia/Karachi",
  complete_address: {
    borough: "D.H.A Phase II Extension Phase 2 Commercial Area Defence Housing Authority",
    street: "12th Commercial St",
    city: "Karachi",
    postal_code: "75500",
    state: "",
    country: "PK"
  },
  user_reviews: [
    {
      Name: "Aamina DinMuhammad",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVeRa9UM6b-79prW90uEPmcSUXoNqAh0wJmZoXCgfUNeZiawjU=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had a wonderful experience with Dr. Sunil Kumar at the SK art dental clinic throughout my teeth misalignment treatment. The consultations were detailed, professional, and easy to understand, and the clear aligner treatment was handled with great care and expertise. I truly appreciate the personalized attention and guidance at every step. The prices were also very reasonable compared to the quality of treatment provided. Highly recommended for anyone looking for professional, reliable, and affordable dental care!",
      When: "3 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT21aelpYbHJhREEyVVhOQlRtdGxiekZRV0ZCelQxRRAB",
      published_at: "2026-08-24T09:39:10.124395Z"
    },
    {
      Name: "Waseem Awan",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXR8T3zw4JjSDWq9Kfp57d9sdIf5p_V7KnvBRSdH7DDaj5RNYrGNQ=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Highly Recommended!\nDr. Sunil Kumar is an outstanding and highly professional dentist. Every time I visit his clinic, I am impressed by his expertise, professionalism, and caring attitude. I have also noticed that patients leave the clinic happy and satisfied with their treatment.\nThe clinic is clean, well-managed, and the entire team is courteous and supportive. Dr. Sunil takes the time to explain every procedure and ensures that patients feel comfortable throughout their treatment.\nI truly appreciate his dedication and excellent dental care. I highly recommend Dr. Sunil Kumar's Clinic to anyone looking for quality and trustworthy dental treatment.",
      When: "4 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT25Cb2QxWkdZa0ZrY2kwdGVubzVkbkZuUVZCcmNuYxAB",
      published_at: "2026-07-18T19:16:39.241454Z"
    },
    {
      Name: "Kamran Mustafa",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWcguebnus7B4ump-ERHS76cgRHvbe8_DJGBubGWscaoDCsMus=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had a great experience at SK Art Dental Clinic. The dentist was highly professional, friendly, and explained everything clearly before starting the treatment. The staff was polite, the clinic was clean, and the overall environment was comfortable. The treatment was painless, and I am very satisfied with the results. I highly recommend SK Art Dental Clinic to anyone looking for quality dental care.\nHighly Recommended Dr Suneel Kumar ❤",
      When: "4 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2sxR1NuVTFSRk10YkdaQ1IxTkpSRWh4V0Raa2VVRRAB",
      published_at: "2026-07-30T06:09:11.257966Z"
    },
    {
      Name: "Raja Murtaza Chaniho",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJ1f0BZrAQtltSPTUkocplIvH3KMos1XBaVjxMC0eTnaue08Q=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had an excellent experience with Dr. Suneel. He is highly experienced, professional, and attentive to every detail. He explained the treatment clearly, made me feel comfortable throughout the procedure, and delivered outstanding results. The clinic is clean, well-organized, and the staff is friendly and cooperative. I highly recommend Dr. Suneel to anyone looking for quality dental care.",
      When: "4 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT21od01YSXRTa2hRYmsxc1JUVjJZeTFGUVhabFZVRRAB",
      published_at: "2026-07-27T14:14:38.462596Z"
    }
  ]
}

const b = computed(() => {
  const source = live.value || defaultData
  return {
    title: source.title || defaultData.title,
    category: source.category || defaultData.category,
    categories: Array.isArray(source.categories) ? source.categories : defaultData.categories,
    address: source.address || defaultData.address,
    open_hours: source.open_hours || defaultData.open_hours,
    phone: source.phone || defaultData.phone,
    review_count: source.review_count ?? defaultData.review_count,
    review_rating: source.review_rating ?? defaultData.review_rating,
    latitude: source.latitude ?? defaultData.latitude,
    longitude: source.longitude ?? source.longtitude ?? defaultData.longitude,
    complete_address: source.complete_address || defaultData.complete_address,
    user_reviews: Array.isArray(source.user_reviews) ? source.user_reviews : defaultData.user_reviews,
    emails: Array.isArray(source.emails) ? source.emails : []
  }
})

const mobileMenuOpen = ref(false)
const todayName = ref('')

onMounted(() => {
  try {
    const tz = live.value?.timezone || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { timeZone: tz, weekday: 'long' })
    todayName.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayName.value = days[new Date().getDay()]
  }
})

const faqs = [
  {
    question: "What are the clinic's operating hours?",
    answer: "The clinic operates Wednesday through Saturday, and Friday from 4:00 PM to 9:00 PM. We are closed on Sunday, Monday, and Tuesday."
  },
  {
    question: "Who is the primary dentist at SK Art Dental Clinic?",
    answer: "Treatments and consultations are led by Dr. Sunil Kumar (also referred to as Dr. Suneel), noted by patients for professional care and detailed explanations."
  },
  {
    question: "Where is the clinic located?",
    answer: "We are located at 12th Commercial St, D.H.A Phase II Extension, Phase 2 Commercial Area, Defence Housing Authority, Karachi, 75500, Pakistan."
  },
  {
    question: "How can I book an appointment or consult with the clinic?",
    answer: "You can reach us directly by calling +92 348 2683858 or by using the contact form on this page to prepare an inquiry email."
  }
]

const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('') // honeypot
const formStatus = ref<'idle' | 'success'>('idle')
const formError = ref('')

function handleFormSubmit() {
  if (formWebsite.value) {
    // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  const name = formName.value.trim()
  const email = formEmail.value.trim()
  const message = formMessage.value.trim()
  const phone = formPhone.value.trim()

  if (!name || !email || !message) {
    formError.value = 'Please fill out all required fields.'
    return
  }

  if (name.length > 100 || email.length > 254 || message.length > 2000) {
    formError.value = 'One or more fields exceed the maximum length.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formError.value = 'Please enter a valid email address.'
    return
  }

  formError.value = ''

  const recipient = b.value.emails?.[0] || 'info@skartdental.example'
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`
  )

  const mailtoLink = `mailto:${recipient}?subject=${subject}&body=${body}`
  window.location.href = mailtoLink
  formStatus.value = 'success'
}

const mapEmbedUrl = computed(() => {
  const lat = b.value.latitude
  const lng = b.value.longitude
  if (lat && lng) {
    return `https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`
  }
  const addr = encodeURIComponent(b.value.address || 'SK Art Dental Clinic Karachi')
  return `https://maps.google.com/maps?q=${addr}&z=15&output=embed`
})

const mapExternalUrl = computed(() => {
  const lat = b.value.latitude
  const lng = b.value.longitude
  if (lat && lng) {
    return `https://www.google.com/maps/search/?api=1&query=${lat},${lng}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.value.address)}`
})
</script>

<template>
  <div class="min-h-dvh bg-stone-50 text-stone-900 font-sans antialiased selection:bg-teal-500 selection:text-white pb-16 md:pb-0" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-900 shadow-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 font-semibold text-lg tracking-tight text-stone-900">
          <span class="w-9 h-9 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-lg">SK</span>
          <span>{{ b?.title || 'SK Art Dental Clinic' }}</span>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-teal-700 transition-colors">About</a>
          <a href="#services" class="hover:text-teal-700 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-teal-700 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-teal-700 transition-colors">Hours</a>
          <a href="#location" class="hover:text-teal-700 transition-colors">Location</a>
          <a href="#faq" class="hover:text-teal-700 transition-colors">FAQ</a>
          <a href="#contact" class="hover:text-teal-700 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-3">
          <a 
            v-if="b?.phone" 
            :href="`tel:${b.phone}`" 
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white text-sm font-medium transition-colors shadow-xs"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4" />
            <span>Call Now</span>
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          type="button"
          class="md:hidden p-2 rounded-lg text-stone-600 hover:text-stone-900 hover:bg-stone-100"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Nav Drawer -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-menu" 
        class="md:hidden absolute top-20 left-0 w-full bg-white border-b border-stone-200 shadow-lg px-6 py-6 flex flex-col gap-4 text-stone-700 font-medium"
      >
        <a href="#about" class="py-2 border-b border-stone-100" @click="mobileMenuOpen = false">About</a>
        <a href="#services" class="py-2 border-b border-stone-100" @click="mobileMenuOpen = false">Services</a>
        <a href="#reviews" class="py-2 border-b border-stone-100" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#hours" class="py-2 border-b border-stone-100" @click="mobileMenuOpen = false">Hours</a>
        <a href="#location" class="py-2 border-b border-stone-100" @click="mobileMenuOpen = false">Location</a>
        <a href="#faq" class="py-2 border-b border-stone-100" @click="mobileMenuOpen = false">FAQ</a>
        <a href="#contact" class="py-2 border-b border-stone-100" @click="mobileMenuOpen = false">Contact</a>
        <div class="pt-2">
          <a 
            v-if="b?.phone" 
            :href="`tel:${b.phone}`" 
            class="w-full flex items-center justify-center gap-2 py-3 rounded-xl bg-(--brand) text-white font-medium text-center shadow-xs"
            @click="mobileMenuOpen = false"
          >
            <UIcon name="i-lucide-phone" class="w-5 h-5" />
            <span>Call Now: {{ b.phone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-stone-900 text-white py-24 lg:py-32">
        <div class="absolute inset-0 opacity-15 bg-[radial-gradient(#2dd4bf_1px,transparent_1px)] [background-size:16px_16px] pointer-events-none"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="max-w-3xl">
            
            <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-teal-950/80 border border-teal-800/60 text-teal-300 text-xs font-medium mb-6">
              <UIcon name="i-lucide-award" class="w-4 h-4" />
              <span>{{ b?.category || 'Dental Clinic' }} in Karachi</span>
            </div>

            <h1 class="text-4xl sm:text-6xl font-bold tracking-tight text-white mb-6 text-balance">
              {{ b?.title || 'SK Art Dental Clinic' }}
            </h1>

            <p class="text-lg sm:text-xl text-stone-300 mb-8 leading-relaxed text-pretty">
              Professional, reliable, and affordable dental care in the heart of Defence Housing Authority. Experience comfortable consultations and expert treatments led by Dr. Sunil Kumar.
            </p>

            <div class="flex flex-wrap items-center gap-4 mb-12">
              <a 
                v-if="b?.phone" 
                :href="`tel:${b.phone}`" 
                class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-teal-600 hover:bg-teal-500 text-white font-medium transition-colors shadow-sm text-base"
              >
                <UIcon name="i-lucide-phone-call" class="w-5 h-5" />
                <span>Call +92 348 2683858</span>
              </a>
              <a 
                href="#contact" 
                class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-stone-800 hover:bg-stone-700 text-white font-medium transition-colors border border-stone-700 text-base"
              >
                <UIcon name="i-lucide-mail" class="w-5 h-5" />
                <span>Send Enquiry</span>
              </a>
            </div>

            <div v-if="b?.review_count && b?.review_rating" class="flex items-center gap-4 pt-6 border-t border-stone-800">
              <div class="flex items-center gap-1 text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-amber-400" />
              </div>
              <div class="text-sm text-stone-300">
                <strong class="text-white font-semibold">{{ b.review_rating }}/5 rating</strong> across <span class="text-white font-semibold">{{ b.review_count }} verified reviews</span>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights / Trust Bar -->
      <section class="bg-white border-b border-stone-200 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 md:grid-cols-4 gap-6">
            
            <div class="flex items-start gap-4 p-4 rounded-xl bg-stone-50 border border-stone-100">
              <div class="w-10 h-10 rounded-lg bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
              </div>
              <div>
                <h3 class="text-xs font-semibold uppercase tracking-wider text-stone-500 mb-1">Location</h3>
                <p class="text-sm font-medium text-stone-900 line-clamp-2">
                  {{ b?.complete_address?.borough || b?.address || 'Karachi, Pakistan' }}
                </p>
              </div>
            </div>

            <div class="flex items-start gap-4 p-4 rounded-xl bg-stone-50 border border-stone-100">
              <div class="w-10 h-10 rounded-lg bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-clock" class="w-5 h-5" />
              </div>
              <div>
                <h3 class="text-xs font-semibold uppercase tracking-wider text-stone-500 mb-1">Today's Status</h3>
                <p class="text-sm font-medium text-stone-900">
                  {{ todayName ? (b?.open_hours?.[todayName]?.[0] ? `Open today: ${b.open_hours[todayName][0]}` : 'Closed today') : 'Hours available below' }}
                </p>
              </div>
            </div>

            <div class="flex items-start gap-4 p-4 rounded-xl bg-stone-50 border border-stone-100">
              <div class="w-10 h-10 rounded-lg bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-shield-check" class="w-5 h-5" />
              </div>
              <div>
                <h3 class="text-xs font-semibold uppercase tracking-wider text-stone-500 mb-1">Patient Satisfaction</h3>
                <p class="text-sm font-medium text-stone-900">
                  5.0 Star Rating ({{ b?.review_count || 40 }} reviews)
                </p>
              </div>
            </div>

            <div class="flex items-start gap-4 p-4 rounded-xl bg-stone-50 border border-stone-100">
              <div class="w-10 h-10 rounded-lg bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-user-check" class="w-5 h-5" />
              </div>
              <div>
                <h3 class="text-xs font-semibold uppercase tracking-wider text-stone-500 mb-1">Lead Practitioner</h3>
                <p class="text-sm font-medium text-stone-900">
                  Dr. Sunil Kumar
                </p>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <span class="text-teal-700 font-semibold text-sm tracking-wide uppercase">About Our Clinic</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900 text-balance">
                Professional, reliable, and affordable dental care in Defence Housing Authority.
              </h2>
              <p class="text-stone-600 text-base sm:text-lg leading-relaxed">
                Located on 12th Commercial St in D.H.A Phase II Extension, Karachi, SK Art Dental Clinic is dedicated to providing thorough consultations and high-standard dental procedures. Led by Dr. Sunil Kumar, our practice focuses on patient comfort, detailed explanations, and individualized treatment planning.
              </p>
              <p class="text-stone-600 text-base leading-relaxed">
                Reviewers consistently highlight our clean environment, supportive staff, and transparent pricing. Whether you require general dental maintenance, clear aligner treatments, or specialized care, we ensure you feel fully informed and comfortable at every step.
              </p>

              <div class="pt-4 grid grid-cols-2 gap-4">
                <div class="p-4 rounded-xl bg-stone-50 border border-stone-200">
                  <div class="text-2xl font-bold text-teal-800 mb-1">100%</div>
                  <div class="text-sm text-stone-600 font-medium">5-Star Patient Rating</div>
                </div>
                <div class="p-4 rounded-xl bg-stone-50 border border-stone-200">
                  <div class="text-2xl font-bold text-teal-800 mb-1">Personalized</div>
                  <div class="text-sm text-stone-600 font-medium">Care & Guidance</div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="relative rounded-3xl bg-teal-950 text-white p-8 lg:p-12 overflow-hidden shadow-xl">
                <div class="absolute -right-12 -bottom-12 w-64 h-64 rounded-full bg-teal-800/30 blur-3xl pointer-events-none"></div>
                <div class="relative z-10 space-y-6">
                  <span class="inline-block px-3 py-1 rounded-full bg-teal-900 text-teal-300 text-xs font-medium">Patient Commitment</span>
                  <h3 class="text-2xl font-bold">Why patients trust Dr. Sunil Kumar</h3>
                  <ul class="space-y-4 text-stone-300 text-sm">
                    <li class="flex items-start gap-3">
                      <UIcon name="i-lucide-check-circle-2" class="w-5 h-5 text-teal-400 shrink-0 mt-0.5" />
                      <span>Detailed and easy-to-understand consultations before any procedure.</span>
                    </li>
                    <li class="flex items-start gap-3">
                      <UIcon name="i-lucide-check-circle-2" class="w-5 h-5 text-teal-400 shrink-0 mt-0.5" />
                      <span>Clean, well-managed clinic with a courteous and supportive team.</span>
                    </li>
                    <li class="flex items-start gap-3">
                      <UIcon name="i-lucide-check-circle-2" class="w-5 h-5 text-teal-400 shrink-0 mt-0.5" />
                      <span>Comfortable treatments including specialized teeth misalignment care and clear aligners.</span>
                    </li>
                    <li class="flex items-start gap-3">
                      <UIcon name="i-lucide-check-circle-2" class="w-5 h-5 text-teal-400 shrink-0 mt-0.5" />
                      <span>Reasonable and transparent pricing structure relative to treatment quality.</span>
                    </li>
                  </ul>
                  <div class="pt-4">
                    <a 
                      href="#contact" 
                      class="inline-flex items-center justify-center gap-2 px-5 py-3 rounded-xl bg-white text-stone-900 font-medium hover:bg-stone-100 transition-colors text-sm"
                    >
                      <span>Book a Consultation</span>
                      <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
                    </a>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 lg:py-28 bg-stone-100 border-y border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <span class="text-teal-700 font-semibold text-sm tracking-wide uppercase">Our Services</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900 mt-2 mb-4">
              Comprehensive Dental Care Solutions
            </h2>
            <p class="text-stone-600 text-base">
              Expert dental treatments tailored to your oral health requirements, delivered with modern equipment and compassionate expertise.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs flex flex-col justify-between">
              <div>
                <div class="w-12 h-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-smile" class="w-6 h-6" />
                </div>
                <h3 class="text-xl font-bold text-stone-900 mb-3">Orthodontic & Aligners</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Specialized teeth misalignment treatment and clear aligners handled with expert care, ensuring precise alignment and beautiful results.
                </p>
              </div>
              <div class="mt-8 pt-6 border-t border-stone-100">
                <a href="#contact" class="inline-flex items-center gap-2 text-teal-700 font-medium text-sm hover:text-teal-800">
                  <span>Enquire about aligners</span>
                  <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
                </a>
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs flex flex-col justify-between">
              <div>
                <div class="w-12 h-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-stethoscope" class="w-6 h-6" />
                </div>
                <h3 class="text-xl font-bold text-stone-900 mb-3">Detailed Consultations</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  In-depth professional examinations where Dr. Sunil Kumar clearly explains every procedure so you feel fully comfortable and informed.
                </p>
              </div>
              <div class="mt-8 pt-6 border-t border-stone-100">
                <a href="#contact" class="inline-flex items-center gap-2 text-teal-700 font-medium text-sm hover:text-teal-800">
                  <span>Schedule examination</span>
                  <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
                </a>
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs flex flex-col justify-between">
              <div>
                <div class="w-12 h-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-heart-pulse" class="w-6 h-6" />
                </div>
                <h3 class="text-xl font-bold text-stone-900 mb-3">General & Preventive Care</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Reliable routine dental care, cleanings, and maintenance in a clean, well-managed environment designed for painless treatments.
                </p>
              </div>
              <div class="mt-8 pt-6 border-t border-stone-100">
                <a href="#contact" class="inline-flex items-center gap-2 text-teal-700 font-medium text-sm hover:text-teal-800">
                  <span>Book appointment</span>
                  <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
                </a>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand-soft) border-b border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
          <h2 class="text-2xl sm:text-3xl font-bold text-stone-900 mb-4">
            Ready to experience professional and comfortable dental care?
          </h2>
          <p class="text-stone-600 max-w-xl mx-auto mb-8 text-sm sm:text-base">
            Contact Dr. Sunil Kumar at SK Art Dental Clinic in Karachi today to arrange your consultation.
          </p>
          <div class="flex flex-wrap justify-center gap-4">
            <a 
              v-if="b?.phone" 
              :href="`tel:${b.phone}`" 
              class="inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium shadow-xs text-sm"
            >
              <UIcon name="i-lucide-phone" class="w-4 h-4" />
              <span>Call {{ b.phone }}</span>
            </a>
            <a 
              href="#contact" 
              class="inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-white hover:bg-stone-50 text-stone-900 border border-stone-300 font-medium text-sm shadow-xs"
            >
              <UIcon name="i-lucide-mail" class="w-4 h-4" />
              <span>Send Enquiry Online</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16">
            <div>
              <span class="text-teal-700 font-semibold text-sm tracking-wide uppercase">Testimonials</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900 mt-2">
                Selected reviews from verified patients
              </h2>
            </div>
            <div class="mt-6 md:mt-0 flex items-center gap-3">
              <div class="flex items-center gap-1 text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-amber-400" />
              </div>
              <span class="font-bold text-stone-900">{{ b?.review_rating || 5 }}.0 / 5.0</span>
              <span class="text-stone-500 text-sm">({{ b?.review_count || 40 }} Google reviews)</span>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div 
              v-for="(review, index) in b?.user_reviews || []" 
              :key="review.review_id || index"
              class="p-8 rounded-2xl bg-stone-50 border border-stone-200 flex flex-col justify-between shadow-xs"
            >
              <div>
                <div class="flex items-center justify-between mb-4">
                  <div class="flex items-center gap-3">
                    <img 
                      v-if="review.ProfilePicture" 
                      :src="review.ProfilePicture" 
                      :alt="review.Name || 'Patient'"
                      class="w-10 h-10 rounded-full object-cover"
                      referrerpolicy="no-referrer"
                      loading="lazy"
                      @error="($event.target as HTMLElement).style.display = 'none'"
                    />
                    <div v-else class="w-10 h-10 rounded-full bg-teal-100 text-teal-800 font-bold flex items-center justify-center text-sm">
                      {{ (review.Name || 'P').charAt(0) }}
                    </div>
                    <div>
                      <h3 class="font-semibold text-stone-900 text-sm">{{ review.Name || 'Verified Patient' }}</h3>
                      <p class="text-xs text-stone-500">{{ review.When || 'Recent review' }}</p>
                    </div>
                  </div>
                  <div class="flex items-center gap-1 text-amber-400">
                    <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-400" />
                  </div>
                </div>
                <p class="text-stone-700 text-sm leading-relaxed italic">
                  "{{ review.Description || review.text_original }}"
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-stone-100 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto">
            <div class="text-center mb-16">
              <span class="text-teal-700 font-semibold text-sm tracking-wide uppercase">Schedule</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900 mt-2 mb-4">
                Clinic Opening Hours
              </h2>
              <p class="text-stone-600 text-base">
                Plan your visit to SK Art Dental Clinic according to our weekly schedule below.
              </p>
            </div>

            <div class="bg-white rounded-2xl border border-stone-200 shadow-xs overflow-hidden">
              <div 
                v-for="(hoursList, day) in b?.open_hours || {}" 
                :key="day"
                class="flex items-center justify-between px-6 py-4 border-b border-stone-100 last:border-b-0"
                :class="{'bg-teal-50/50 font-semibold text-teal-950': todayName === day}"
              >
                <div class="flex items-center gap-3">
                  <span class="text-stone-900">{{ day }}</span>
                  <span v-if="todayName === day" class="text-xs px-2 py-0.5 rounded-full bg-teal-100 text-teal-800">Today</span>
                </div>
                <div class="text-stone-600 text-sm">
                  <span v-if="Array.isArray(hoursList) && hoursList.length">
                    {{ hoursList.join(', ') }}
                  </span>
                  <span v-else class="text-stone-400">Closed</span>
                </div>
              </div>
            </div>

            <div class="mt-8 text-center text-xs text-stone-500">
              Times are shown in local timezone ({{ b?.timezone || 'Asia/Karachi' }}).
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <span class="text-teal-700 font-semibold text-sm tracking-wide uppercase">Location & Map</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                Visit our clinic in Karachi
              </h2>
              <p class="text-stone-600 text-base leading-relaxed">
                {{ b?.address || '12th Commercial St, D.H.A Phase II Extension Phase 2 Commercial Area Defence Housing Authority, Karachi, 75500, Pakistan' }}
              </p>

              <div class="space-y-4 pt-2">
                <div v-if="b?.phone" class="flex items-center gap-3 text-stone-700">
                  <div class="w-10 h-10 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <div class="text-xs text-stone-500 font-medium">Phone Number</div>
                    <a :href="`tel:${b.phone}`" class="font-semibold text-stone-900 hover:text-teal-700">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3 text-stone-700">
                  <div class="w-10 h-10 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-navigation" class="w-5 h-5" />
                  </div>
                  <div>
                    <div class="text-xs text-stone-500 font-medium">Directions</div>
                    <a :href="mapExternalUrl" target="_blank" rel="noopener noreferrer" class="font-semibold text-teal-700 hover:underline">Open in Google Maps</a>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden border border-stone-200 shadow-md h-[400px] bg-stone-100">
                <iframe 
                  :src="mapEmbedUrl" 
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen="" 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  title="SK Art Dental Clinic Location Map"
                ></iframe>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <span class="text-teal-700 font-semibold text-sm tracking-wide uppercase">FAQ</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900 mt-2 mb-4">
              Frequently Asked Questions
            </h2>
            <p class="text-stone-600 text-base">
              Common inquiries about our dental clinic, practitioner, and services.
            </p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(faq, index) in faqs" 
              :key="index"
              class="group bg-white rounded-2xl border border-stone-200 p-6 shadow-xs open:bg-white transition-all"
            >
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-stone-900 text-base select-none">
                <span>{{ faq.question }}</span>
                <span class="ml-4 transition-transform group-open:rotate-180 text-stone-400">
                  <UIcon name="i-lucide-chevron-down" class="w-5 h-5" />
                </span>
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed border-t border-stone-100 pt-4">
                {{ faq.answer }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16">
            
            <div class="lg:col-span-5 space-y-6">
              <span class="text-teal-700 font-semibold text-sm tracking-wide uppercase">Get in Touch</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                Contact SK Art Dental Clinic
              </h2>
              <p class="text-stone-600 text-base leading-relaxed">
                Have questions about our treatments or wish to schedule an appointment? Reach out to us via phone or submit an inquiry using our online form.
              </p>

              <div class="space-y-6 pt-4">
                <div v-if="b?.phone" class="flex items-start gap-4">
                  <div class="w-12 h-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="w-6 h-6" />
                  </div>
                  <div>
                    <h3 class="text-xs font-semibold uppercase tracking-wider text-stone-500 mb-1">Phone</h3>
                    <a :href="`tel:${b.phone}`" class="text-lg font-semibold text-stone-900 hover:text-teal-700">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="w-12 h-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
                  </div>
                  <div>
                    <h3 class="text-xs font-semibold uppercase tracking-wider text-stone-500 mb-1">Address</h3>
                    <p class="text-stone-900 font-medium text-sm leading-relaxed">
                      {{ b?.address || '12th Commercial St, D.H.A Phase II Extension, Karachi' }}
                    </p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-stone-50 p-8 sm:p-10 rounded-3xl border border-stone-200 shadow-xs">
                <h3 class="text-xl font-bold text-stone-900 mb-2">Send an Enquiry</h3>
                <p class="text-stone-600 text-sm mb-6">
                  Fill out the form below to prepare an email message directly to our clinic.
                </p>

                <form @submit.prevent="handleFormSubmit" class="space-y-5" novalidate>
                  
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="formWebsite" tabindex="-1" autocomplete="off" />
                  </div>

                  <div v-if="formError" class="p-4 rounded-xl bg-red-50 text-red-700 text-sm font-medium border border-red-200">
                    {{ formError }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-teal-50 text-teal-800 text-sm font-medium border border-teal-200" aria-live="polite">
                    Your email app should have opened with your message ready to send. If it did not, please contact us directly at <a href="tel:+923482683858" class="underline">+92 348 2683858</a>.
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                    <div>
                      <label for="contact-name" class="block text-xs font-semibold uppercase tracking-wider text-stone-600 mb-2">Your Name *</label>
                      <input 
                        type="text" 
                        id="contact-name" 
                        v-model="formName" 
                        required 
                        maxlength="100"
                        autocomplete="name"
                        class="w-full px-4 py-3 rounded-xl bg-white border border-stone-300 text-stone-900 text-sm focus:outline-hidden focus:border-teal-600 focus:ring-1 focus:ring-teal-600"
                        placeholder="Aamina Khan"
                      />
                    </div>

                    <div>
                      <label for="contact-email" class="block text-xs font-semibold uppercase tracking-wider text-stone-600 mb-2">Email Address *</label>
                      <input 
                        type="email" 
                        id="contact-email" 
                        v-model="formEmail" 
                        required 
                        maxlength="254"
                        autocomplete="email"
                        class="w-full px-4 py-3 rounded-xl bg-white border border-stone-300 text-stone-900 text-sm focus:outline-hidden focus:border-teal-600 focus:ring-1 focus:ring-teal-600"
                        placeholder="aamina@example.com"
                      />
                    </div>
                  </div>

                  <div>
                    <label for="contact-phone" class="block text-xs font-semibold uppercase tracking-wider text-stone-600 mb-2">Phone Number (Optional)</label>
                    <input 
                      type="tel" 
                      id="contact-phone" 
                      v-model="formPhone" 
                      maxlength="30"
                      autocomplete="tel"
                      class="w-full px-4 py-3 rounded-xl bg-white border border-stone-300 text-stone-900 text-sm focus:outline-hidden focus:border-teal-600 focus:ring-1 focus:ring-teal-600"
                      placeholder="+92 300 1234567"
                    />
                  </div>

                  <div>
                    <label for="contact-message" class="block text-xs font-semibold uppercase tracking-wider text-stone-600 mb-2">Message *</label>
                    <textarea 
                      id="contact-message" 
                      v-model="formMessage" 
                      required 
                      maxlength="2000"
                      rows="4"
                      class="w-full px-4 py-3 rounded-xl bg-white border border-stone-300 text-stone-900 text-sm focus:outline-hidden focus:border-teal-600 focus:ring-1 focus:ring-teal-600"
                      placeholder="Please let us know how we can help you..."
                    ></textarea>
                  </div>

                  <div>
                    <button 
                      type="submit" 
                      class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-3.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium transition-colors shadow-sm text-base min-h-[44px]"
                    >
                      <UIcon name="i-lucide-send" class="w-5 h-5" />
                      <span>Open Email App to Send</span>
                    </button>
                    <p class="mt-3 text-xs text-stone-500">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>

                </form>
              </div>
            </div>

          </div>
        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-10 mb-12">
          
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-2 text-white font-bold text-lg">
              <span class="w-8 h-8 rounded-lg bg-teal-600 text-white flex items-center justify-center font-bold text-sm">SK</span>
              <span>{{ b?.title || 'SK Art Dental Clinic' }}</span>
            </div>
            <p class="text-stone-400 text-sm leading-relaxed max-w-sm">
              Professional, reliable, and affordable dental care in D.H.A Phase II Extension, Karachi. Led by Dr. Sunil Kumar.
            </p>
          </div>

          <div>
            <h3 class="text-white font-semibold text-sm mb-4">Quick Links</h3>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div>
            <h3 class="text-white font-semibold text-sm mb-4">Contact Info</h3>
            <ul class="space-y-3 text-sm">
              <li v-if="b?.phone">
                <a :href="`tel:${b.phone}`" class="hover:text-white transition-colors flex items-center gap-2">
                  <UIcon name="i-lucide-phone" class="w-4 h-4 text-teal-400" />
                  <span>{{ b.phone }}</span>
                </a>
              </li>
              <li>
                <a :href="mapExternalUrl" target="_blank" rel="noopener noreferrer" class="hover:text-white transition-colors flex items-start gap-2">
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-teal-400 mt-1 shrink-0" />
                  <span>{{ b?.address || '12th Commercial St, Karachi' }}</span>
                </a>
              </li>
            </ul>
          </div>

        </div>

        <div class="pt-8 border-t border-stone-800 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ b?.title || 'SK Art Dental Clinic' }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a href="#main-content" class="hover:text-stone-400">Back to top</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white/95 backdrop-blur-md border-t border-stone-200 px-4 py-3 z-30 flex items-center gap-3 pb-[env(safe-area-inset-bottom)] shadow-lg">
      <a 
        v-if="b?.phone" 
        :href="`tel:${b.phone}`" 
        class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-(--brand) text-white font-medium text-sm shadow-xs"
      >
        <UIcon name="i-lucide-phone" class="w-4 h-4" />
        <span>Call Now</span>
      </a>
      <a 
        :href="mapExternalUrl" 
        target="_blank" 
        rel="noopener noreferrer" 
        class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-stone-100 hover:bg-stone-200 text-stone-900 font-medium text-sm border border-stone-300"
      >
        <UIcon name="i-lucide-navigation" class="w-4 h-4" />
        <span>Directions</span>
      </a>
    </div>

  </div>
</template>
