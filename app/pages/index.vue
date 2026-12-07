<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

const { data: rawData } = await useFetch('/api/info.json', { default: () => null })
const b = computed(() => rawData.value)

const title = computed(() => b.value?.title || 'Dental Clinic')
const description = computed(() => `${title.value} - Professional dental care services located in Karachi.`)

useSeoMeta({
  title: `${title.value} | Dental Clinic in Karachi`,
  description: description.value,
  ogTitle: `${title.value} | Dental Clinic in Karachi`,
  ogDescription: description.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${title.value} | Dental Clinic in Karachi`,
  twitterDescription: description.value,
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

useHead({ htmlAttrs: { lang: 'en', class: 'scroll-smooth' } })

const isMobileMenuOpen = ref(false)

const sections = computed(() => [
  { id: 'about', name: 'About' },
  { id: 'contact', name: 'Contact' }
])

const contactForm = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (contactForm.value.website) return
  if (!contactForm.value.name || !contactForm.value.email || !contactForm.value.message) return

  const subject = encodeURIComponent(`Enquiry from ${contactForm.value.name} via the website`)
  const body = encodeURIComponent(`Name: ${contactForm.value.name}\nEmail: ${contactForm.value.email}\nPhone: ${contactForm.value.phone}\n\nMessage:\n${contactForm.value.message}`)
  
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@dentalclinic.example.com'}?subject=${subject}&body=${body}`
  status.value = 'success'
}

const cleanAddress = computed(() => {
  const addr = b.value?.complete_address
  if (!addr) return b.value?.address || ''
  return [addr.street, addr.borough, addr.city].filter(Boolean).join(', ')
})
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0c4a6e;">
    <header class="sticky top-0 z-50 bg-white border-b border-slate-200">
      <nav class="mx-auto flex max-w-7xl items-center justify-between p-4" aria-label="Global">
        <div class="font-bold text-xl text-(--brand)">{{ title }}</div>
        <div class="hidden md:flex gap-6">
          <a v-for="s in sections" :key="s.id" :href="`#${s.id}`" class="hover:text-(--brand)">{{ s.name }}</a>
        </div>
        <UButton to="#contact" class="bg-(--brand)">Contact Us</UButton>
      </nav>
    </header>

    <main>
      <section class="py-20 px-4 text-center">
        <h1 class="text-4xl md:text-6xl font-extrabold mb-6">{{ title }}</h1>
        <p class="text-xl text-slate-600 mb-8 max-w-2xl mx-auto">Providing professional dental care services in the heart of Karachi.</p>
        <UButton to="#contact" size="xl" class="bg-(--brand)">Get an Appointment</UButton>
      </section>

      <section id="about" class="py-20 px-4 bg-(--brand-soft)">
        <div class="max-w-4xl mx-auto">
          <h2 class="text-3xl font-bold mb-6">About Our Clinic</h2>
          <p class="text-lg leading-relaxed">We provide high-quality dental services. Our team is dedicated to ensuring you have a comfortable and effective treatment experience. Conveniently located on Tariq Road, Karachi.</p>
        </div>
      </section>

      <section id="contact" class="py-20 px-4">
        <div class="max-w-5xl mx-auto grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
            <div class="space-y-4">
              <p v-if="b?.phone"><strong>Phone:</strong> {{ b.phone }}</p>
              <p v-if="cleanAddress"><strong>Address:</strong> {{ cleanAddress }}</p>
            </div>
          </div>
          <form @submit.prevent="submitForm" class="bg-white p-6 border rounded-xl shadow-sm">
            <input v-model="contactForm.website" type="text" tabindex="-1" aria-hidden="true" class="hidden">
            <div class="mb-4">
              <label class="block mb-1">Name</label>
              <input v-model="contactForm.name" required class="w-full p-2 border rounded" placeholder="Your Name">
            </div>
            <div class="mb-4">
              <label class="block mb-1">Email</label>
              <input v-model="contactForm.email" type="email" required class="w-full p-2 border rounded" placeholder="Your Email">
            </div>
            <div class="mb-4">
              <label class="block mb-1">Message</label>
              <textarea v-model="contactForm.message" required class="w-full p-2 border rounded" rows="4" placeholder="Your Message"></textarea>
            </div>
            <UButton type="submit" class="w-full bg-(--brand)" :disabled="status === 'success'">Send Enquiry</UButton>
            <p v-if="status === 'success'" class="mt-4 text-sm text-green-700">Your email app should have opened with your message ready to send.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-10 border-t text-center text-slate-500">
      <p>&copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
    </footer>

    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton v-if="b?.phone" :to="`tel:${b.phone}`" class="flex-1 bg-(--brand)">Call Now</UButton>
      <UButton to="#contact" class="flex-1 bg-(--brand)">Enquiry</UButton>
    </div>
  </div>
</template>

<style>
  html { scroll-behavior: smooth; }
</style>
