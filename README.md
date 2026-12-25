# Harsha
Harsha
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
<【entity-meta¦canonical_name=Meta】 charset="UTF-8">
<【entity-meta¦canonical_name=Meta】 name="viewport" content="width=device-width, initial-scale=1.0">
<title>NovaReach | Digital Marketing Agency</title>

<script src="https://cdn.tailwindcss.com"></script>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">

<script>
tailwind.config = {
  theme: {
    extend: {
      fontFamily: { sans: ['Inter','sans-serif'] },
      colors: { primary:'#6C3BFF', dark:'#0B0B1A' }
    }
  }
}
</script>

<style>
  .gradient-text{background:linear-gradient(90deg,#6C3BFF,#00D4FF,#FF3B9A);-webkit-background-clip:text;color:transparent}
  .glass{background:rgba(255,255,255,.08);backdrop-filter:blur(16px);border:1px solid rgba(255,255,255,.12)}
  .blob{position:absolute;border-radius:50%;filter:blur(90px);opacity:.55;animation:float 8s ease-in-out infinite}
  @keyframes float{0%,100%{transform:translateY(0)}50%{transform:translateY(-25px)}}
  .reveal{opacity:0;transform:translateY(35px);transition:all .8s ease}
  .reveal.active{opacity:1;transform:translateY(0)}
  .card:hover{transform:translateY(-8px)}
  .card{transition:.35s}
</style>
</head>

<body class="bg-[#0B0B1A] text-white font-sans overflow-x-hidden">

<!-- NAVBAR -->
<header class="fixed top-0 left-0 w-full z-50 glass">
  <nav class="max-w-7xl mx-auto px-6 py-4 flex items-center justify-between">
    <a href="#" class="text-2xl font-black">Nova<span class="text-primary">Reach</span><span class="text-cyan-400">.</span></a>

    <div class="hidden md:flex gap-8 text-sm font-medium text-gray-300">
      <a href="#home" class="hover:text-white">Home</a>
      <a href="#services" class="hover:text-white">Services</a>
      <a href="#work" class="hover:text-white">Work</a>
      <a href="#pricing" class="hover:text-white">Pricing</a>
      <a href="#contact" class="hover:text-white">Contact</a>
    </div>

    <div class="flex items-center gap-3">
      <a href="#contact" class="hidden md:block bg-primary hover:bg-violet-700 px-5 py-2.5 rounded-full font-semibold text-sm">Get Started</a>
      <button id="menuBtn" class="md:hidden text-2xl"><i class="fa-solid fa-bars"></i></button>
    </div>
  </nav>

  <div id="mobileMenu" class="hidden md:hidden px-6 pb-5 flex flex-col gap-4 text-gray-200">
    <a href="#home">Home</a><a href="#services">Services</a><a href="#work">Work</a>
    <a href="#pricing">Pricing</a><a href="#contact">Contact</a>
  </div>
</header>

<!-- HERO -->
<section id="home" class="relative min-h-screen flex items-center pt-28 pb-20">
  <div class="blob w-96 h-96 bg-violet-600 -top-20 -left-20"></div>
  <div class="blob w-96 h-96 bg-cyan-500 top-40 right-0"></div>
  <div class="blob w-72 h-72 bg-pink-600 bottom-0 left-1/3"></div>

  <div class="relative max-w-7xl mx-auto px-6 grid lg:grid-cols-2 gap-14 items-center">
    <div>
      <span class="glass px-4 py-2 rounded-full text-sm text-cyan-300">🚀 #1 Digital Marketing Agency</span>
      <h1 class="text-5xl md:text-7xl font-black leading-tight mt-6">
        We Grow Brands <span class="gradient-text">Faster</span> Online
      </h1>
      <p class="text-gray-400 text-lg mt-6 max-w-xl">
        SEO, Social Media, Ads & Web Design — everything your business needs to get more customers, more sales, and more growth.
      </p>

      <div class="flex flex-wrap gap-4 mt-8">
        <a href="#contact" class="bg-primary px-7 py-3.5 rounded-full font-bold hover:scale-105 transition">Start Growing →</a>
        <a href="#work" class="glass px-7 py-3.5 rounded-full font-bold hover:bg-white/15">View Our Work</a>
      </div>

      <div class="flex gap-10 mt-12">
        <div><h3 class="text-3xl font-black"><span class="counter" data-target="250">0</span>+</h3><p class="text-gray-400 text-sm">Clients</p></div>
        <div><h3 class="text-3xl font-black"><span class="counter" data-target="98">0</span>%</h3><p class="text-gray-400 text-sm">Success Rate</p></div>
        <div><h3 class="text-3xl font-black"><span class="counter" data-target="12">0</span>M+</h3><p class="text-gray-400 text-sm">Revenue Generated</p></div>
      </div>
    </div>

    <div class="relative">
      <img src="https://images.unsplash.com/photo-1552664730-d307ca884978?w=1000" class="rounded-[2rem] shadow-2xl w-full h-[520px] object-cover" alt="Marketing Team">
      <div class="glass absolute -bottom-6 -left-4 md:left-6 rounded-2xl p-5 flex items-center gap-4">
        <div class="w-12 h-12 bg-green-500 rounded-full grid place-items-center text-xl"><i class="fa-solid fa-chart-line"></i></div>
        <div><p class="font-bold">+340% Growth</p><p class="text-sm text-gray-300">Average client result</p></div>
      </div>
      <div class="glass absolute -top-5 right-5 rounded-2xl px-5 py-3 font-bold">⭐ 4.9/5 Rating</div>
    </div>
  </div>
</section>

<!-- LOGOS -->
<section class="py-10 border-y border-white/10">
  <div class="max-w-7xl mx-auto px-6 flex flex-wrap justify-center gap-10 text-2xl font-black text-gray-500">
    <span>Google</span><span>【entity-Meta¦canonical_name=Meta】</span><span>【entity-Shopify¦canonical_name=Shopify】</span><span>【entity-HubSpot¦canonical_name=HubSpot】</span><span>【entity-Mailchimp¦canonical_name=Mailchimp】</span><span>WordPress</span>
  </div>
</section>

<!-- SERVICES -->
<section id="services" class="py-24">
  <div class="max-w-7xl mx-auto px-6">
    <div class="text-center reveal">
      <p class="text-cyan-400 font-bold tracking-widest">OUR SERVICES</p>
      <h2 class="text-4xl md:text-5xl font-black mt-3">What We Do <span class="gradient-text">Best</span></h2>
    </div>

    <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6 mt-14" id="serviceGrid"></div>
  </div>
</section>

<!-- WORK -->
<section id="work" class="py-24 bg-white/5">
  <div class="max-w-7xl mx-auto px-6">
    <h2 class="text-4xl md:text-5xl font-black text-center reveal">Recent <span class="gradient-text">Success Stories</span></h2>

    <div class="grid md:grid-cols-3 gap-6 mt-14">
      <div class="card reveal rounded-3xl overflow-hidden bg-white/5">
        <img src="https://images.unsplash.com/photo-1441986300917-64674bd600d8?w=800" class="h-56 w-full object-cover">
        <div class="p-6"><span class="text-cyan-400 text-sm font-bold">E-COMMERCE</span><h3 class="text-xl font-bold mt-2">Fashion Store</h3><p class="text-gray-400 mt-2">Sales increased by 420% in 6 months.</p></div>
      </div>
      <div class="card reveal rounded-3xl overflow-hidden bg-white/5">
        <img src="https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?w=800" class="h-56 w-full object-cover">
        <div class="p-6"><span class="text-pink-400 text-sm font-bold">RESTAURANT</span><h3 class="text-xl font-bold mt-2">Food Brand</h3><p class="text-gray-400 mt-2">50K new followers & fully booked daily.</p></div>
      </div>
      <div class="card reveal rounded-3xl overflow-hidden bg-white/5">
        <img src="https://images.unsplash.com/photo-1560518883-ce09059eeffa?w=800" class="h-56 w-full object-cover">
        <div class="p-6"><span class="text-violet-400 text-sm font-bold">REAL ESTATE</span><h3 class="text-xl font-bold mt-2">Property Group</h3><p class="text-gray-400 mt-2">1,200+ qualified leads generated.</p></div>
      </div>
    </div>
  </div>
</section>

<!-- PRICING -->
<section id="pricing" class="py-24">
  <div class="max-w-6xl mx-auto px-6 text-center">
    <h2 class="text-4xl md:text-5xl font-black reveal">Simple <span class="gradient-text">Pricing</span></h2>

    <div class="grid md:grid-cols-3 gap-6 mt-14 text-left">
      <div class="card reveal glass rounded-3xl p-8">
        <h3 class="font-bold text-xl">Starter</h3><p class="text-5xl font-black mt-4">$299<span class="text-base text-gray-400">/mo</span></p>
        <ul class="mt-6 space-y-3 text-gray-300"><li>✓ Social Media (12 posts)</li><li>✓ Basic SEO</li><li>✓ Monthly Report</li></ul>
        <button class="w-full mt-8 py-3 rounded-full bg-white/10 font-bold">Choose Plan</button>
      </div>

      <div class="card reveal rounded-3xl p-8 bg-gradient-to-b from-violet-600 to-fuchsia-600 scale-105 shadow-2xl">
        <span class="bg-white text-black text-xs font-black px-3 py-1 rounded-full">POPULAR</span>
        <h3 class="font-bold text-xl mt-4">Growth</h3><p class="text-5xl font-black mt-4">$599<span class="text-base">/mo</span></p>
        <ul class="mt-6 space-y-3"><li>✓ Social Media (30 posts)</li><li>✓ SEO + Google Ads</li><li>✓ Landing Page</li><li>✓ Weekly Report</li></ul>
        <button class="w-full mt-8 py-3 rounded-full bg-white text-black font-bold">Choose Plan</button>
      </div>

      <div class="card reveal glass rounded-3xl p-8">
        <h3 class="font-bold text-xl">Pro</h3><p class="text-5xl font-black mt-4">$999<span class="text-base text-gray-400">/mo</span></p>
        <ul class="mt-6 space-y-3 text-gray-300"><li>✓ Everything in Growth</li><li>✓ Video Ads</li><li>✓ Dedicated Manager</li></ul>
        <button class="w-full mt-8 py-3 rounded-full bg-white/10 font-bold">Choose Plan</button>
      </div>
    </div>
  </div>
</section>

<!-- CTA / CONTACT -->
<section id="contact" class="pb-24 px-6">
  <div class="max-w-5xl mx-auto rounded-[2rem] p-10 md:p-16 text-center bg-gradient-to-r from-violet-600 via-fuchsia-600 to-cyan-500 reveal">
    <h2 class="text-4xl md:text-5xl font-black">Ready To Grow Your Business?</h2>
    <p class="mt-4 text-white/85">Get a free marketing audit worth $199. No commitment.</p>
    <form id="contactForm" class="mt-8 flex flex-col sm:flex-row gap-3 max-w-xl mx-auto">
      <input required type="email" placeholder="Enter your email" class="flex-1 px-5 py-3.5 rounded-full text-black outline-none">
      <button class="bg-black px-7 py-3.5 rounded-full font-bold">Get Free Audit</button>
    </form>
    <p id="msg" class="mt-4 font-semibold"></p>
  </div>
</section>

<footer class="border-t border-white/10 py-8 text-center text-gray-400 text-sm">
  © 2026 NovaReach. All rights reserved. Made with ❤️
</footer>

<script>
// Mobile Menu
document.getElementById('menuBtn').onclick = () =>
  document.getElementById('mobileMenu').classList.toggle('hidden');

// Services Data
const services = [
  ['fa-magnifying-glass','SEO Optimization','Rank #1 on Google and get free organic traffic.','text-cyan-400'],
  ['fa-hashtag','Social Media','【entity-Instagram¦canonical_name=Instagram】, TikTok & 【entity-Facebook¦canonical_name=Facebook】 content that sells.','text-pink-400'],
  ['fa-bullhorn','Paid Ads','Google & 【entity-Meta¦canonical_name=Meta】 ads with high ROI.','text-violet-400'],
  ['fa-laptop-code','Web Design','Fast, beautiful websites that convert visitors.','text-green-400'],
  ['fa-envelope','Email Marketing','Campaigns that turn subscribers into buyers.','text-yellow-400'],
  ['fa-video','Video Marketing','Reels & video ads people actually watch.','text-red-400'],
];

document.getElementById('serviceGrid').innerHTML = services.map(s => `
  <div class="card reveal glass rounded-3xl p-8">
    <div class="text-4xl ${s[3]}"><i class="fa-solid ${s[0]}"></i></div>
    <h3 class="text-xl font-bold mt-5">${s[1]}</h3>
    <p class="text-gray-400 mt-3">${s[2]}</p>
    <a href="#contact" class="inline-block mt-5 font-bold text-cyan-300">Learn More →</a>
  </div>
`).join('');

// Scroll Reveal
const observer = new IntersectionObserver(entries => {
  entries.forEach(e => e.isIntersecting && e.target.classList.add('active'));
},{threshold:.15});
document.querySelectorAll('.reveal').forEach(el => observer.observe(el));

// Counter Animation
document.querySelectorAll('.counter').forEach(counter => {
  let target = +counter.dataset.target, count = 0;
  let timer = setInterval(() => {
    count += Math.ceil(target / 60);
    if(count >= target){ counter.textContent = target; clearInterval(timer); }
    else counter.textContent = count;
  }, 25);
});

// Form
document.getElementById('contactForm').onsubmit = e => {
  e.preventDefault();
  document.getElementById('msg').textContent = '✅ Thank you! We will contact you within 24 hours.';
  e.target.reset();
};
</script>

</body>
</html>
