<script setup>
import { ref } from 'vue'

const toolkitActive = ref('traffic')
const testimonialIndex = ref(0)

const toolkits = [
  { id: 'traffic', name: 'Traffic & Market', desc: 'Analyze traffic on any website, track competitors, gain audience data', color: '#ff6b35' },
  { id: 'seo', name: 'SEO', desc: 'Find keywords with AI, analyze backlinks, run audits and track rankings', color: '#5c6bc0' },
  { id: 'local', name: 'Local', desc: 'Optimize Google Business Profile, get listed in directories, respond with AI', color: '#26a69a' },
  { id: 'content', name: 'Content', desc: 'Create SEO-ready content with AI, get content ideas, score in real time', color: '#ab47bc' },
  { id: 'ai', name: 'AI Visibility', desc: 'Analyze how LLMs feature your brand, track competitors\' AI visibility', color: '#7e57c2' },
  { id: 'social', name: 'Social', desc: 'Create and schedule posts with AI, monitor mentions, find influencers', color: '#ef5350' },
  { id: 'advertising', name: 'Advertising', desc: 'Launch AI-powered Google and Meta ads, optimize PPC, uncover competitors', color: '#ec407a' },
  { id: 'pr', name: 'AI PR', desc: 'Find media trusted by LLMs, launch outreach campaigns, monitor presence', color: '#42a5f5' }
]

const brands = ['Shopify', 'Decathlon', 'Procter & Gamble', 'Samsung', 'LaLiga', 'FedEx', 'Amazon', 'Quora', 'General Electric', 'Vodafone', 'Booking']

const stats = [
  { value: '10M', label: 'marketing professionals have already used Semrush' },
  { value: '35%', label: 'Fortune 500 companies use Semrush' },
  { value: '21', label: 'international awards as best SEO software suite' }
]

const testimonials = [
  { text: "I've been using Semrush for 7+ years and rely on it to help me move whatever site I'm working on to the top of Google.", author: 'Casey Camilleri Marx', role: 'Digital Marketing Director, Nlyte Software' },
  { text: "What I appreciate most is that Semrush covers all areas of search with its tools, so I can have a 360-degree view of my projects.", author: 'Esther Giménez', role: 'Senior SEO & UX Consultant, Annalect' },
  { text: "When it comes to pure value, Semrush wins. You get a fully-featured SEO software suite AND Google Ads software for the same monthly price.", author: 'Brian Dean', role: 'Founder, Backlinko' }
]
</script>

<template>
  <div class="w-full max-w-full bg-white text-[#1a1a2e] box-border font-sans">
    <!-- Header -->
    <header class="sticky top-0 z-[100] bg-white shadow-[0_1px_0_rgba(0,0,0,.08)]">
      <div class="max-w-[1200px] mx-auto px-6 py-4 flex items-center justify-between">
        <a href="#" class="text-2xl font-bold text-[#ff6b35] no-underline">Semrush</a>
        <nav class="hidden md:flex gap-7">
          <a href="#" class="text-[#1a1a2e] no-underline text-[0.95rem] hover:text-[#ff6b35]">Products</a>
          <a href="#" class="text-[#1a1a2e] no-underline text-[0.95rem] hover:text-[#ff6b35]">Pricing</a>
          <a href="#" class="text-[#1a1a2e] no-underline text-[0.95rem] hover:text-[#ff6b35]">Resources</a>
          <a href="#" class="text-[#1a1a2e] no-underline text-[0.95rem] hover:text-[#ff6b35]">Company</a>
          <a href="#" class="text-[#1a1a2e] no-underline text-[0.95rem] hover:text-[#ff6b35]">App Center</a>
          <a href="#" class="text-[#1a1a2e] no-underline text-[0.95rem] hover:text-[#ff6b35]">Enterprise</a>
        </nav>
        <div class="flex gap-3">
          <a href="#" class="py-2 px-4 text-[#1a1a2e] no-underline font-medium">Log In</a>
          <a href="#" class="py-2.5 px-5 bg-[#ff6b35] text-white no-underline rounded-md font-semibold hover:bg-[#e55a2b]">Sign Up</a>
        </div>
      </div>
    </header>

    <!-- Hero -->
    <section class="bg-gradient-to-br from-[#fff5f0] via-[#ffe8e0] to-white py-20 px-6 pb-24 text-center md:py-12 md:px-4 md:pb-16">
      <div>
        <h1 class="text-4xl md:text-5xl lg:text-6xl font-extrabold text-[#1a1a2e] mb-2">Semrush One</h1>
        <p class="text-xl md:text-2xl lg:text-3xl text-[#333] mb-3">Win digital brand visibility</p>
        <p class="text-[0.95rem] text-gray-500 mb-7">Google · Chat GPT · Perplexity · Gemini & more</p>
        <a href="#" class="inline-block py-3.5 px-8 bg-[#ff6b35] text-white no-underline rounded-lg font-semibold transition-colors hover:bg-[#e55a2b]">Get insights</a>
      </div>
    </section>

    <!-- One solution -->
    <section class="py-16 md:py-10 text-center bg-gray-50">
      <div class="max-w-[1200px] mx-auto px-6">
        <h2 class="text-2xl md:text-3xl lg:text-4xl font-bold text-center mb-8 text-[#1a1a2e]">One solution to win every search</h2>
        <ul class="list-none p-0 mb-6 text-left max-w-[560px] mx-auto">
          <li class="mb-3 text-gray-600 text-[1.05rem]">Uniting our leading traditional <strong>SEO tools</strong> with powerful <strong>AI search + GEO capabilities</strong></li>
          <li class="mb-3 text-gray-600 text-[1.05rem]"><strong>Measure and grow</strong> everywhere you're discovered</li>
        </ul>
        <a href="#" class="inline-block py-3.5 px-8 bg-[#ff6b35] text-white no-underline rounded-lg font-semibold hover:bg-[#e55a2b]">Try for free</a>
      </div>
    </section>

    <!-- Toolkits -->
    <section class="py-16 md:py-10 bg-white">
      <div class="max-w-[1200px] mx-auto px-6">
        <h2 class="text-2xl md:text-3xl lg:text-4xl font-bold text-center mb-8 text-[#1a1a2e]">Toolkits to make your brand seen, trusted and unstoppable</h2>
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5">
          <article
            v-for="tk in toolkits"
            :key="tk.id"
            class="border-2 border-gray-200 rounded-xl overflow-hidden transition-all duration-200 hover:shadow-lg"
            :class="{ 'shadow-lg': toolkitActive === tk.id }"
            :style="toolkitActive === tk.id ? { borderColor: tk.color, boxShadow: '0 8px 24px rgba(0,0,0,.08)' } : {}"
            @mouseenter="toolkitActive = tk.id"
          >
            <div class="p-6 h-full">
              <h3 class="text-lg mb-2" :style="{ color: tk.color }">{{ tk.name }}</h3>
              <p class="text-sm text-gray-600 mb-4 leading-normal">{{ tk.desc }}</p>
              <a href="#" class="font-semibold no-underline" :style="{ color: tk.color }">Try for free</a>
            </div>
          </article>
        </div>
      </div>
    </section>

    <!-- Trusted by -->
    <section class="py-16 md:py-10 bg-gray-100 text-center">
      <div class="max-w-[1200px] mx-auto px-6">
        <h2 class="text-2xl md:text-3xl font-bold text-center mb-8 text-[#1a1a2e]">Trusted by the world's leading brands</h2>
        <div class="flex flex-wrap justify-center gap-x-10 gap-y-6 mb-4">
          <span v-for="brand in brands" :key="brand" class="text-[0.95rem] font-semibold text-gray-600">{{ brand }}</span>
        </div>
        <p class="text-sm text-gray-500">Semrush Enterprise</p>
      </div>
    </section>

    <!-- Enterprise -->
    <section class="py-16 md:py-10 text-center bg-[#1a1a2e] text-white">
      <div class="max-w-[1200px] mx-auto px-6">
        <h2 class="text-2xl md:text-3xl font-bold text-center mb-8 text-white">The growth engine for Enterprises</h2>
        <ul class="list-none p-0 mb-6 text-left max-w-[560px] mx-auto">
          <li class="mb-3 text-gray-200">Automate SEO and content</li>
          <li class="mb-3 text-gray-200">Forecast traffic, revenue, and ROI</li>
          <li class="mb-3 text-gray-200">Optimize for AI search</li>
        </ul>
        <a href="#" class="inline-block py-3.5 px-8 bg-[#ff6b35] text-white no-underline rounded-lg font-semibold hover:bg-[#e55a2b]">Discover more</a>
      </div>
    </section>

    <!-- Stats -->
    <section class="py-16 md:py-10 bg-white">
      <div class="max-w-[1200px] mx-auto px-6">
        <h2 class="text-2xl md:text-3xl font-bold text-center mb-8 text-[#1a1a2e]">Your competitors' favorite marketing platform</h2>
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-8 text-center">
          <div v-for="(stat, i) in stats" :key="i" class="p-6">
            <span class="block text-4xl font-extrabold text-[#ff6b35] mb-2">{{ stat.value }}</span>
            <span class="text-[0.95rem] text-gray-600">{{ stat.label }}</span>
          </div>
        </div>
      </div>
    </section>

    <!-- More data -->
    <section class="py-16 md:py-10 bg-gray-50 text-center">
      <div class="max-w-[1200px] mx-auto px-6">
        <h2 class="text-2xl md:text-3xl font-bold text-center mb-8 text-[#1a1a2e]">More data. Smarter insights</h2>
        <div class="flex flex-wrap justify-center gap-8 gap-y-12 mb-5">
          <div class="text-base text-gray-600"><span class="block text-3xl font-extrabold text-[#ff6b35]">27B</span> keywords</div>
          <div class="text-base text-gray-600"><span class="block text-3xl font-extrabold text-[#ff6b35]">43T</span> backlinks</div>
          <div class="text-base text-gray-600"><span class="block text-3xl font-extrabold text-[#ff6b35]">808M</span> domain profiles</div>
          <div class="text-base text-gray-600"><span class="block text-3xl font-extrabold text-[#ff6b35]">142</span> geo databases</div>
        </div>
        <p class="text-gray-600 mb-4">Powered by one of the world's largest AI-driven marketing databases.</p>
        <a href="#" class="text-[#ff6b35] font-semibold no-underline">Learn more</a>
      </div>
    </section>

    <!-- Testimonials -->
    <section class="py-16 md:py-10 bg-white">
      <div class="max-w-[1200px] mx-auto px-6">
        <h2 class="text-2xl md:text-3xl font-bold text-center mb-8 text-[#1a1a2e]">Here's why marketers love Semrush</h2>
        <div class="max-w-[720px] mx-auto p-10 bg-gray-100 rounded-2xl text-center">
          <p class="text-xl leading-relaxed text-gray-700 mb-5">"{{ testimonials[testimonialIndex].text }}"</p>
          <p class="font-bold text-[#1a1a2e] mb-1">{{ testimonials[testimonialIndex].author }}</p>
          <p class="text-sm text-gray-600 mb-6">{{ testimonials[testimonialIndex].role }}</p>
          <div class="flex justify-center gap-2">
            <button
              v-for="(t, i) in testimonials"
              :key="i"
              type="button"
              class="w-2.5 h-2.5 rounded-full border-0 cursor-pointer p-0 transition-transform"
              :class="i === testimonialIndex ? 'bg-[#ff6b35] scale-125' : 'bg-gray-300'"
              @click="testimonialIndex = i"
            />
          </div>
        </div>
      </div>
    </section>

    <!-- CTA -->
    <section class="py-16 md:py-10 text-center bg-gradient-to-br from-[#ff6b35] to-[#e55a2b] text-white">
      <div class="max-w-[1200px] mx-auto px-6">
        <h2 class="text-2xl md:text-3xl font-bold text-center mb-8 text-white">Get started with Semrush today</h2>
        <p class="mb-6 text-lg opacity-95">Try Semrush toolkits for 7 days. Cancel anytime.</p>
        <a href="#" class="inline-block py-4 px-10 bg-white text-[#ff6b35] no-underline rounded-lg font-semibold text-lg hover:bg-gray-100">Start your free trial</a>
      </div>
    </section>

    <!-- Footer -->
    <footer class="bg-[#1a1a2e] text-gray-400 py-12 px-6 pb-8 text-center">
      <div class="max-w-[1200px] mx-auto">
        <p class="text-sm mb-6">USA, 800 Boylston Street, Suite 2475, Boston, MA 02199</p>
        <div class="flex flex-wrap justify-center gap-6 mb-6">
          <a href="#" class="text-gray-400 no-underline text-sm hover:text-white">Features</a>
          <a href="#" class="text-gray-400 no-underline text-sm hover:text-white">Pricing</a>
          <a href="#" class="text-gray-400 no-underline text-sm hover:text-white">Free Trial</a>
          <a href="#" class="text-gray-400 no-underline text-sm hover:text-white">Compare Semrush</a>
          <a href="#" class="text-gray-400 no-underline text-sm hover:text-white">Success Stories</a>
          <a href="#" class="text-gray-400 no-underline text-sm hover:text-white">Blog</a>
          <a href="#" class="text-gray-400 no-underline text-sm hover:text-white">Help Center</a>
          <a href="#" class="text-gray-400 no-underline text-sm hover:text-white">Academy</a>
          <a href="#" class="text-gray-400 no-underline text-sm hover:text-white">Contact Us</a>
        </div>
        <p class="text-xs m-0 opacity-80">© 2008 - 2026 Semrush. All rights reserved.</p>
      </div>
    </footer>
  </div>
</template>
