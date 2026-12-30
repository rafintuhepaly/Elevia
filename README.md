<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Elevia Group — Elevate Your Modern Living</title>

  <!-- Google Fonts: Plus Jakarta Sans -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS via CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Plus Jakarta Sans"', 'system-ui', 'sans-serif'],
          },
          colors: {
            gold: {
              DEFAULT: '#CAAB75',
              hover: '#B59660',
              ink: '#8C6D3A',
            },
            ink: {
              DEFAULT: '#232323',
              muted: '#595959',
              light: '#767676',
            },
            surface: {
              DEFAULT: '#FFFFFF',
              subtle: '#F6F6F5',
              border: 'rgba(35, 35, 35, 0.08)',
            }
          }
        }
      }
    }
  </script>

  <style>
    body {
      font-family: 'Plus Jakarta Sans', system-ui, sans-serif;
      color: #232323;
      background-color: #FFFFFF;
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
    }
  </style>
</head>
<body class="bg-surface text-ink overflow-x-hidden">

  <!-- ================= NAVBAR ================= -->
  <header class="sticky top-0 z-50 bg-surface/95 backdrop-blur-sm border-b border-surface-border">
    <div class="max-w-7xl mx-auto px-6 h-16 md:h-20 flex items-center justify-between gap-6">
      <!-- Brand / Logo -->
      <a href="#home" class="flex items-center gap-2.5 shrink-0 focus:outline-none focus-visible:ring-2 focus-visible:ring-gold rounded-[4px]" aria-label="Beranda Elevia Group">
        <span class="text-lg font-semibold tracking-[-0.02em] text-ink">Elevia<span class="text-gold-ink">.</span></span>
      </a>

      <!-- Desktop Navigation -->
      <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-ink-muted" aria-label="Navigasi Utama">
        <a href="#home" class="hover:text-ink transition-colors duration-200">Home</a>
        <a href="#why-us" class="hover:text-ink transition-colors duration-200">About us</a>
        <a href="#business-line" class="hover:text-ink transition-colors duration-200">Services</a>
        <a href="#products" class="hover:text-ink transition-colors duration-200">Products</a>
      </nav>

      <!-- CTA & Mobile Toggle -->
      <div class="flex items-center gap-3">
        <a
          href="#contact"
          class="hidden sm:inline-flex items-center justify-center bg-ink hover:bg-gold hover:text-ink text-white text-sm font-medium px-5 py-2.5 rounded-[8px] transition-colors duration-200 whitespace-nowrap"
        >
          Contact us
        </a>
        <button
          id="mobile-menu-btn"
          type="button"
          class="md:hidden inline-flex items-center justify-center p-2 rounded-[8px] border border-surface-border text-ink hover:bg-surface-subtle transition-colors duration-200"
          aria-label="Buka menu navigasi"
          aria-expanded="false"
        >
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
        </button>
      </div>
    </div>

    <!-- Mobile Menu -->
    <div id="mobile-menu" class="hidden md:hidden border-t border-surface-border bg-surface">
      <nav class="max-w-7xl mx-auto px-6 py-4 flex flex-col gap-1 text-sm font-medium text-ink-muted">
        <a href="#home" class="mobile-link py-3 border-b border-surface-border hover:text-ink">Home</a>
        <a href="#why-us" class="mobile-link py-3 border-b border-surface-border hover:text-ink">About us</a>
        <a href="#business-line" class="mobile-link py-3 border-b border-surface-border hover:text-ink">Services</a>
        <a href="#products" class="mobile-link py-3 border-b border-surface-border hover:text-ink">Products</a>
        <a
          href="#contact"
          class="mobile-link mt-3 inline-flex items-center justify-center bg-ink text-white font-medium px-5 py-3 rounded-[8px]"
        >
          Contact us
        </a>
      </nav>
    </div>
  </header>

  <main>
    <!-- ================= HERO SECTION ================= -->
    <section id="home" class="pt-12 pb-12 lg:pt-20 lg:pb-16 bg-surface">
      <div class="max-w-7xl mx-auto px-6">
        <div class="max-w-3xl space-y-6">
          <p class="inline-flex items-center gap-2 text-sm font-medium text-ink-light">
            <span class="w-1.5 h-1.5 rounded-full bg-gold" aria-hidden="true"></span>
            Property development &amp; investment group
          </p>
          <h1 class="text-4xl sm:text-5xl lg:text-[56px] font-medium leading-[1.1] tracking-[-0.025em] text-ink">
            Elevate your <span class="text-gold-ink">modern living</span>
          </h1>
          <p class="text-base sm:text-lg text-ink-muted leading-relaxed max-w-2xl">
            Rapid urban development often leads to housing and property assets that prioritize quantity over quality. Elevia Group stands apart by taking a different approach—one centered on tranquility, meticulous planning, and long-term value.
          </p>
          <div class="flex flex-wrap items-center gap-5 pt-2">
            <a
              href="#products"
              class="inline-flex items-center justify-center bg-gold hover:bg-gold-hover text-ink text-sm font-medium px-7 py-3.5 rounded-[8px] transition-colors duration-200"
            >
              Explore projects
            </a>
            <a
              href="#why-us"
              class="text-sm font-medium text-ink underline underline-offset-4 decoration-surface-border hover:decoration-gold hover:text-gold-ink transition-colors duration-200"
            >
              About Elevia Group
            </a>
          </div>
        </div>
      </div>
    </section>

    <!-- ================= ABOUT / WHY US SECTION ================= -->
    <section id="why-us" class="py-12 lg:py-20 bg-surface-subtle border-y border-surface-border">
      <div class="max-w-7xl mx-auto px-6 grid lg:grid-cols-12 gap-10 lg:gap-14 items-center">
        <!-- Left Carousel -->
        <div class="lg:col-span-6">
          <div class="relative rounded-[12px] overflow-hidden border border-surface-border bg-surface aspect-[4/3]">
            <img id="carousel-img" src="Artboard-4.jpg" alt="Elevia Group Property" class="w-full h-full object-cover transition-opacity duration-300" />
            <!-- Controls -->
            <div class="absolute inset-x-0 bottom-0 p-4 flex items-center justify-between bg-gradient-to-t from-black/40 to-transparent">
              <div class="flex items-center gap-1.5" id="carousel-dots">
                <button type="button" onclick="setSlide(0)" class="w-2 h-2 rounded-full bg-white" aria-label="Slide 1"></button>
                <button type="button" onclick="setSlide(1)" class="w-2 h-2 rounded-full bg-white/50" aria-label="Slide 2"></button>
                <button type="button" onclick="setSlide(2)" class="w-2 h-2 rounded-full bg-white/50" aria-label="Slide 3"></button>
                <button type="button" onclick="setSlide(3)" class="w-2 h-2 rounded-full bg-white/50" aria-label="Slide 4"></button>
              </div>
              <div class="flex items-center gap-2">
                <button type="button" onclick="prevSlide()" class="w-8 h-8 rounded-[6px] bg-surface/90 text-ink flex items-center justify-center hover:bg-surface transition-colors" aria-label="Sebelumnya">
                  <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15.75 19.5 8.25 12l7.5-7.5" /></svg>
                </button>
                <button type="button" onclick="nextSlide()" class="w-8 h-8 rounded-[6px] bg-surface/90 text-ink flex items-center justify-center hover:bg-surface transition-colors" aria-label="Berikutnya">
                  <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="m8.25 4.5 7.5 7.5-7.5 7.5" /></svg>
                </button>
              </div>
            </div>
          </div>
        </div>

        <!-- Right Text -->
        <div class="lg:col-span-6 space-y-6">
          <p class="text-sm font-medium text-gold-ink">About us</p>
          <h2 class="text-3xl lg:text-[36px] font-medium text-ink leading-[1.2] tracking-[-0.02em]">
            Elevia Group
          </h2>

          <!-- Core Values -->
          <div class="flex flex-wrap gap-2">
            <span class="px-3.5 py-1.5 rounded-[6px] bg-surface border border-surface-border text-xs font-medium text-ink">Integrity</span>
            <span class="px-3.5 py-1.5 rounded-[6px] bg-surface border border-surface-border text-xs font-medium text-ink">Quality</span>
            <span class="px-3.5 py-1.5 rounded-[6px] bg-surface border border-surface-border text-xs font-medium text-ink">Functionality</span>
          </div>

          <p class="text-base text-ink-muted leading-relaxed">
            Elevia Group is a property development group focusing on modern housing, rental-based residential assets, land development, as well as realty services and property listings.
          </p>
          <p class="text-base text-ink-muted leading-relaxed">
            With over a decade of experience in premium housing and luxury rental units (rukost), we prioritize impeccable legality, functional design, and rigorous construction supervision—ensuring every project stands on a solid foundation legally, technically, and in market value.
          </p>
        </div>
      </div>
    </section>

    <!-- ================= BUSINESS LINE / SERVICES ================= -->
    <section id="business-line" class="py-16 lg:py-24 bg-surface">
      <div class="max-w-7xl mx-auto px-6">
        <div class="max-w-2xl mb-12 space-y-3">
          <p class="text-sm font-medium text-gold-ink">Business line</p>
          <h2 class="text-3xl lg:text-[36px] font-medium text-ink tracking-[-0.02em]">
            Integrated property business lines
          </h2>
          <p class="text-base text-ink-muted leading-relaxed">
            Whether as a place to call home or as a strategic investment instrument, our services are built for enduring relevance.
          </p>
        </div>

        <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-5">
          <!-- Residence -->
          <article class="p-6 rounded-[12px] border border-surface-border bg-surface hover:border-gold transition-colors duration-200 flex flex-col gap-4">
            <div class="w-10 h-10 rounded-[8px] bg-surface-subtle border border-surface-border flex items-center justify-center text-gold-ink">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="m2.25 12 8.954-8.955c.44-.439 1.152-.439 1.591 0L21.75 12M4.5 9.75v10.125c0 .621.504 1.125 1.125 1.125H9.75v-4.875c0-.621.504-1.125 1.125-1.125h2.25c.621 0 1.125.504 1.125 1.125V21h4.125c.621 0 1.125-.504 1.125-1.125V9.75" />
              </svg>
            </div>
            <div>
              <h3 class="font-medium text-base text-ink mb-2">Residence</h3>
              <p class="text-sm text-ink-muted leading-relaxed">Developing limited, functional, low-density modern housing focused on family comfort and sustainable locations.</p>
            </div>
          </article>

          <!-- Rukost & Rental Assets -->
          <article class="p-6 rounded-[12px] border border-surface-border bg-surface hover:border-gold transition-colors duration-200 flex flex-col gap-4">
            <div class="w-10 h-10 rounded-[8px] bg-surface-subtle border border-surface-border flex items-center justify-center text-gold-ink">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M2.25 21h19.5m-18-18v18m10.5-18v18m6-13.5V21M6.75 6.75h.75m-.75 3h.75m-.75 3h.75m3-6h.75m-.75 3h.75m-.75 3h.75M6.75 21v-3.375c0-.621.504-1.125 1.125-1.125h2.25c.621 0 1.125.504 1.125 1.125V21" />
              </svg>
            </div>
            <div>
              <h3 class="font-medium text-base text-ink mb-2">Rukost &amp; rental assets</h3>
              <p class="text-sm text-ink-muted leading-relaxed">Managing premium long-stay residences for passive income, featuring private designs for mid-to-long-term rental markets.</p>
            </div>
          </article>

          <!-- Land -->
          <article class="p-6 rounded-[12px] border border-surface-border bg-surface hover:border-gold transition-colors duration-200 flex flex-col gap-4">
            <div class="w-10 h-10 rounded-[8px] bg-surface-subtle border border-surface-border flex items-center justify-center text-gold-ink">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M15 10.5a3 3 0 1 1-6 0 3 3 0 0 1 6 0Z" />
                <path stroke-linecap="round" stroke-linejoin="round" d="M19.5 10.5c0 7.142-7.5 11.25-7.5 11.25S4.5 17.642 4.5 10.5a7.5 7.5 0 1 1 15 0Z" />
              </svg>
            </div>
            <div>
              <h3 class="font-medium text-base text-ink mb-2">Land</h3>
              <p class="text-sm text-ink-muted leading-relaxed">Developing strategic land plots with high growth potential in high-demand areas, such as educational and emerging zones.</p>
            </div>
          </article>

          <!-- Realty Services -->
          <article class="p-6 rounded-[12px] border border-surface-border bg-surface hover:border-gold transition-colors duration-200 flex flex-col gap-4">
            <div class="w-10 h-10 rounded-[8px] bg-surface-subtle border border-surface-border flex items-center justify-center text-gold-ink">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M15 19.128a9.38 9.38 0 0 0 2.625.372 9.337 9.337 0 0 0 4.121-.952 4.125 4.125 0 0 0-7.533-2.493M15 19.128v-.003c0-1.113-.285-2.16-.786-3.07M15 19.128v.106A12.318 12.318 0 0 1 8.624 21c-2.331 0-4.512-.645-6.374-1.766l-.001-.109a6.375 6.375 0 0 1 11.964-3.07M12 6.375a3.375 3.375 0 1 1-6.75 0 3.375 3.375 0 0 1 6.75 0Zm8.25 2.25a2.625 2.625 0 1 1-5.25 0 2.625 2.625 0 0 1 5.25 0Z" />
              </svg>
            </div>
            <div>
              <h3 class="font-medium text-base text-ink mb-2">Realty services</h3>
              <p class="text-sm text-ink-muted leading-relaxed">Providing trusted property brokerage, listing management, and investment advisory tailored to your goals.</p>
            </div>
          </article>
        </div>
      </div>
    </section>

    <!-- ================= PRODUCTS / FEATURED PROJECT ================= -->
    <section id="products" class="py-16 lg:py-24 bg-surface-subtle border-t border-surface-border">
      <div class="max-w-7xl mx-auto px-6">
        <div class="max-w-2xl mb-10 space-y-3">
          <p class="text-sm font-medium text-gold-ink">Products</p>
          <h2 class="text-3xl lg:text-[36px] font-medium text-ink tracking-[-0.02em]">
            Featured developments
          </h2>
        </div>

        <div class="grid md:grid-cols-2 gap-6">
          <!-- Studia Living Card -->
          <div class="bg-surface rounded-[12px] border border-surface-border overflow-hidden flex flex-col justify-between p-8">
            <div class="space-y-4">
              <div class="flex items-center justify-between gap-4">
                <span class="text-xs font-medium text-gold-ink">Rukost &amp; rental assets</span>
                <span class="inline-flex items-center gap-1.5 text-xs font-medium text-emerald-700"><span class="w-1.5 h-1.5 rounded-full bg-emerald-600"></span>Available</span>
              </div>
              <h3 class="text-2xl font-medium text-ink tracking-[-0.02em]">Studia Living Jatinangor</h3>
              <p class="text-sm text-ink-muted leading-relaxed">
                Premium 3-story student residence with 8 en-suite rooms, 1.5 km from UNPAD Jatinangor. Designed for high occupancy and steady annual rental yield.
              </p>
            </div>
            <div class="mt-8 pt-6 border-t border-surface-border flex items-center justify-between gap-4">
              <div>
                <p class="text-xs text-ink-light">Starting from</p>
                <p class="text-lg font-medium text-ink">Rp2,9 Miliar</p>
              </div>
              <a
                href="https://studialiving.elevia.id"
                class="inline-flex items-center justify-center bg-gold hover:bg-gold-hover text-ink text-sm font-medium px-5 py-2.5 rounded-[8px] transition-colors duration-200 whitespace-nowrap"
              >
                View project
              </a>
            </div>
          </div>

          <!-- Placeholder for Next Project -->
          <div class="bg-surface rounded-[12px] border border-dashed border-surface-border p-8 flex flex-col items-start justify-center space-y-3">
            <p class="text-xs font-medium text-ink-light">Coming soon</p>
            <h3 class="text-xl font-medium text-ink">More residential &amp; land projects</h3>
            <p class="text-sm text-ink-muted leading-relaxed max-w-md">
              We are constantly curating strategic locations in West Java for low-density housing and investment-grade land plots.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- ================= FINAL CTA SECTION ================= -->
    <section id="contact" class="bg-ink text-white py-16 lg:py-20">
      <div class="max-w-7xl mx-auto px-6 flex flex-col md:flex-row items-center justify-between gap-8">
        <div class="max-w-xl space-y-3 text-center md:text-left">
          <p class="text-sm font-medium text-gold">Get in touch</p>
          <h2 class="text-3xl lg:text-[36px] font-medium leading-[1.2] tracking-[-0.02em]">
            Start a conversation with Elevia Group
          </h2>
          <p class="text-base text-white/70 leading-relaxed">
            Reach out to our team for project brochures, property listings, or investment consultations.
          </p>
        </div>
        <div class="shrink-0">
          <a
            href="https://wa.me/62853040278?text=Halo%20Elevia%20Group,%20saya%20ingin%20berkonsultasi%20mengenai%20properti."
            target="_blank"
            rel="noopener noreferrer"
            class="inline-flex items-center justify-center bg-gold hover:bg-gold-hover text-ink font-medium text-sm px-8 py-3.5 rounded-[8px] transition-colors duration-200 whitespace-nowrap"
          >
            Contact via WhatsApp
          </a>
        </div>
      </div>
    </section>
  </main>

  <!-- ================= FOOTER ================= -->
  <footer class="bg-surface border-t border-surface-border py-8">
    <div class="max-w-7xl mx-auto px-6 flex flex-col md:flex-row items-center justify-between gap-4 text-xs text-ink-muted">
      <span class="text-sm font-semibold tracking-[-0.02em] text-ink">Elevia<span class="text-gold-ink">.</span></span>
      <p>elevia.id &mdash; Modern living &amp; property investment</p>
      <p>&copy; 2026 Elevia Group. All rights reserved.</p>
    </div>
  </footer>

  <!-- ================= SCRIPTS ================= -->
  <script>
    // Mobile Menu
    const mobileMenuBtn = document.getElementById('mobile-menu-btn');
    const mobileMenu = document.getElementById('mobile-menu');
    const mobileLinks = document.querySelectorAll('.mobile-link');

    if (mobileMenuBtn && mobileMenu) {
      mobileMenuBtn.addEventListener('click', () => {
        const isExpanded = mobileMenuBtn.getAttribute('aria-expanded') === 'true';
        mobileMenuBtn.setAttribute('aria-expanded', String(!isExpanded));
        mobileMenu.classList.toggle('hidden');
      });
      mobileLinks.forEach((link) => {
        link.addEventListener('click', () => {
          mobileMenu.classList.add('hidden');
          mobileMenuBtn.setAttribute('aria-expanded', 'false');
        });
      });
    }

    // Simple Image Carousel
    const slides = ['Artboard-4.jpg', 'Artboard-3.jpg', 'Artboard-2.jpg', 'Artboard-1.jpg'];
    let currentSlide = 0;
    const imgEl = document.getElementById('carousel-img');
    const dots = document.querySelectorAll('#carousel-dots button');

    function updateCarousel() {
      imgEl.src = slides[currentSlide];
      dots.forEach((dot, idx) => {
        dot.classList.toggle('bg-white', idx === currentSlide);
        dot.classList.toggle('bg-white/50', idx !== currentSlide);
      });
    }
    function setSlide(i) {
      currentSlide = i;
      updateCarousel();
    }
    function nextSlide() {
      currentSlide = (currentSlide + 1) % slides.length;
      updateCarousel();
    }
    function prevSlide() {
      currentSlide = (currentSlide - 1 + slides.length) % slides.length;
      updateCarousel();
    }
    setInterval(nextSlide, 5000);
  </script>
</body>
</html>
