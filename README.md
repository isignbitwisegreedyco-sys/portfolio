<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Ankush Kushwaha — Interactive Frontend Developer Portfolio</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
  <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
  <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
  <style>
    html { scroll-behavior: smooth; }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(-6px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .animate-fadeIn { animation: fadeIn 0.25s ease-out forwards; }
  </style>
</head>
<body class="bg-slate-950 text-slate-100 antialiased">
  <div id="root"></div>

  <script type="text/babel">
    const { useState, useEffect } = React;

    function PortfolioApp() {
      const [darkMode, setDarkMode] = useState(true);
      const [activeSection, setActiveSection] = useState('hero');
      const [scrollProgress, setScrollProgress] = useState(0);
      const [hoveredItem, setHoveredItem] = useState('Exploring Portfolio');
      const [mousePos, setMousePos] = useState({ x: 0, y: 0 });

      // Curiosity Q&A State
      const [openQuestion, setOpenQuestion] = useState(0);

      // Project & Certificate Interactive States
      const [activeProject, setActiveProject] = useState('gym');
      const [projectTab, setProjectTab] = useState('preview');
      const [selectedCert, setSelectedCert] = useState(null);
      const [copiedEmail, setCopiedEmail] = useState(false);

      // 1. Gym Website State
      const [gymPlan, setGymPlan] = useState('pro');
      const [bookedTrial, setBookedTrial] = useState(false);

      // 2. E-Commerce Storefront State
      const [cart, setCart] = useState([
        { id: 1, name: 'Minimalist Running Shoes', price: 2499, qty: 1 }
      ]);
      const storeProducts = [
        { id: 1, name: 'Minimalist Running Shoes', price: 2499, tag: 'Bestseller' },
        { id: 2, name: 'Wireless Noise-Cancel Pods', price: 1799, tag: 'New' },
        { id: 3, name: 'Ergonomic Laptop Backpack', price: 1299, tag: '20% Off' }
      ];

      const addToCart = (product) => {
        setCart((prev) => {
          const existing = prev.find((item) => item.id === product.id);
          if (existing) {
            return prev.map((item) =>
              item.id === product.id ? { ...item, qty: item.qty + 1 } : item
            );
          }
          return [...prev, { ...product, qty: 1 }];
        });
      };

      const cartTotal = cart.reduce((sum, item) => sum + item.price * item.qty, 0);

      // 3. Daily Reminder State
      const [reminders, setReminders] = useState([
        { id: 1, title: 'Submit Frontend Intern Applications', time: '10:00 AM', category: 'Career', done: true },
        { id: 2, title: 'Build React E-Commerce Cart Filter', time: '02:30 PM', category: 'Coding', done: false },
        { id: 3, title: 'Evening Gym & Cardio Session', time: '06:30 PM', category: 'Health', done: false }
      ]);
      const [newReminder, setNewReminder] = useState('');
      const [newTime, setNewTime] = useState('08:00 PM');

      const handleAddReminder = (e) => {
        e.preventDefault();
        if (!newReminder.trim()) return;
        setReminders([
          ...reminders,
          { id: Date.now(), title: newReminder, time: newTime, category: 'Daily', done: false }
        ]);
        setNewReminder('');
      };

      const toggleReminder = (id) => {
        setReminders(reminders.map((r) => (r.id === id ? { ...r, done: !r.done } : r)));
      };

      const deleteReminder = (id) => {
        setReminders(reminders.filter((r) => r.id !== id));
      };

      // 4. Business Service Portal State
      const [serviceFilter, setServiceFilter] = useState('All');
      const businessServices = [
        { id: 1, title: 'Custom E-Commerce Store Setup', type: 'Web', price: '₹15,000' },
        { id: 2, title: 'Local Gym & Clinic Booking Site', type: 'Business', price: '₹10,000' },
        { id: 3, title: 'Landing Page Speed & SEO Audit', type: 'Growth', price: '₹5,000' }
      ];

      // Scroll-Spy & Progress Tracking
      useEffect(() => {
        const handleScroll = () => {
          const totalScroll = document.documentElement.scrollTop;
          const windowHeight =
            document.documentElement.scrollHeight - document.documentElement.clientHeight;
          const scroll = windowHeight > 0 ? (totalScroll / windowHeight) * 100 : 0;
          setScrollProgress(scroll);

          const sectionIds = ['hero', 'curiosity', 'projects', 'certificates', 'skills', 'contact'];
          for (const id of sectionIds) {
            const el = document.getElementById(id);
            if (el) {
              const rect = el.getBoundingClientRect();
              if (rect.top <= 180 && rect.bottom >= 180) {
                setActiveSection(id);
                break;
              }
            }
          }
        };

        window.addEventListener('scroll', handleScroll);
        return () => window.removeEventListener('scroll', handleScroll);
      }, []);

      const handleMouseMove = (e) => {
        setMousePos({ x: e.clientX, y: e.clientY });
      };

      const curiosityPrompts = [
        {
          q: 'Why hire an MCA fresher with a sales & client-facing background for Frontend?',
          a: 'Most junior developers only look at code. Having handled 50+ daily client conversations, I naturally build interfaces that reduce user friction, highlight clear calls-to-action, and turn visitors into customers.',
          ctaLabel: 'See how I structure business websites →',
          targetSection: 'projects'
        },
        {
          q: 'Can you actually build full website layouts—not just tiny code snippets?',
          a: 'Yes! Below you can test complete, interactive website structures: a multi-tier Gym & Fitness landing page, a live E-Commerce storefront with cart math, and a daily routine reminder planner.',
          ctaLabel: 'Test the live Gym & Storefront demos →',
          targetSection: 'projects'
        },
        {
          q: 'How is your code organized inside these React projects?',
          a: 'Every project follows clean component separation—splitting Navbar, Hero, Product/Plan Cards, and State Hooks so teams can read, scale, and maintain the codebase easily. Toggle "Inspect Files" in the sandbox to see the structure.',
          ctaLabel: 'Inspect my folder & file architecture →',
          targetSection: 'projects'
        }
      ];

      const projects = [
        {
          id: 'gym',
          name: 'IronPulse Gym Website',
          category: 'Business Landing Structure',
          badge: '🏋️',
          curiosityHook: 'How do local gyms convert visitors into trial members?',
          files: [
            { name: 'src/components/GymHero.jsx', desc: 'High-contrast banner with instant 3-Day Free Trial booking state.' },
            { name: 'src/components/MembershipCards.jsx', desc: 'Interactive pricing tier comparison with active plan highlighting.' },
            { name: 'src/data/plansData.js', desc: 'Clean separation of membership perks and pricing.' }
          ]
        },
        {
          id: 'ecommerce',
          name: 'UrbanCart E-Commerce',
          category: 'Online Storefront Model',
          badge: '🛍️',
          curiosityHook: 'How does real-time cart state calculate totals without page reloads?',
          files: [
            { name: 'src/components/ProductGrid.jsx', desc: 'Responsive product cards with discount badges and Add-to-Cart triggers.' },
            { name: 'src/components/LiveCartDrawer.jsx', desc: 'Real-time quantity updates and dynamic subtotal calculation.' },
            { name: 'src/data/catalog.js', desc: 'Structured JSON product catalog ready for REST API integration.' }
          ]
        },
        {
          id: 'reminder',
          name: 'DayTrack Daily Reminder',
          category: 'Everyday Productivity App',
          badge: '⏰',
          curiosityHook: 'How do you manage daily tasks, timestamps, and completion states cleanly?',
          files: [
            { name: 'src/components/ReminderForm.jsx', desc: 'Controlled inputs for task title and scheduled time.' },
            { name: 'src/components/TaskItem.jsx', desc: 'Toggleable completion checkbox and one-click delete action.' },
            { name: 'src/App.jsx', desc: 'Centralized state tracking pending vs. completed daily tasks.' }
          ]
        },
        {
          id: 'business',
          name: 'LocalBiz Service Portal',
          category: 'Problem-Solving Web App',
          badge: '📊',
          curiosityHook: 'How can small businesses let clients filter packages effortlessly?',
          files: [
            { name: 'src/components/CategoryTabs.jsx', desc: 'Instant category filtering (All, Web, Business, Growth).' },
            { name: 'src/components/ServiceCard.jsx', desc: 'Clean pricing and deliverable breakdown for local clients.' }
          ]
        }
      ];

      const certificates = [
        {
          id: 'cert-1',
          title: 'Full Stack Web Development',
          issuer: 'Academic & Technical Certification (Click to view details)',
          date: '2025',
          skills: ['React.js', 'JavaScript ES6+', 'HTML5/CSS3', 'REST APIs'],
          credentialNote: 'Covers responsive UI architecture, component state management, and modern frontend workflows.'
        },
        {
          id: 'cert-2',
          title: 'Data Analytics & Business Logic',
          issuer: 'Academic & Technical Certification (Click to view details)',
          date: '2025',
          skills: ['Data Visualization', 'SQL', 'Analytical Thinking'],
          credentialNote: 'Applied structured data logic to build user-focused web dashboards and e-commerce flows.'
        },
        {
          id: 'cert-3',
          title: 'Programming in C++ & JavaScript',
          issuer: 'Uttaranchal University / MCA Coursework',
          date: '2024',
          skills: ['DSA Fundamentals', 'DOM Manipulation', 'Clean Code'],
          credentialNote: 'Strong algorithmic and logic foundation for interactive frontend applications.'
        }
      ];

      const navItems = [
        { id: 'hero', label: 'Start' },
        { id: 'curiosity', label: 'Why Me?' },
        { id: 'projects', label: 'Live Websites' },
        { id: 'certificates', label: 'Certificates' },
        { id: 'skills', label: 'Tech Stack' },
        { id: 'contact', label: 'Hire Me' }
      ];

      const copyEmail = () => {
        navigator.clipboard.writeText('ankush.kushwaha@example.com');
        setCopiedEmail(true);
        setTimeout(() => setCopiedEmail(false), 2000);
      };

      return (
        <div
          onMouseMove={handleMouseMove}
          className={`min-h-screen relative transition-colors duration-300 selection:bg-indigo-500 selection:text-white ${
            darkMode ? 'bg-slate-950 text-slate-100' : 'bg-slate-50 text-slate-900'
          }`}
        >
          {/* Ambient Cursor Spotlight */}
          <div
            className="pointer-events-none fixed inset-0 z-30 transition-opacity duration-300 hidden md:block"
            style={{
              background: `radial-gradient(450px circle at ${mousePos.x}px ${mousePos.y}px, rgba(99, 102, 241, 0.09), transparent 80%)`
            }}
          />

          {/* Top Scroll Progress Bar */}
          <div className="fixed top-0 left-0 right-0 h-1 z-50 bg-slate-800/40">
            <div
              className="h-full bg-gradient-to-r from-indigo-500 via-purple-500 to-emerald-400 transition-all duration-150"
              style={{ width: `${scrollProgress}%` }}
            />
          </div>

          {/* Sticky Header with Active Section & Hover Tracker */}
          <header
            className={`sticky top-0 z-40 border-b backdrop-blur-md ${
              darkMode ? 'bg-slate-950/85 border-slate-800' : 'bg-white/85 border-slate-200'
            }`}
          >
            <div className="max-w-6xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-4">
              <div
                onMouseEnter={() => setHoveredItem('Ankush Kushwaha • MCA Frontend Fresher')}
                className="flex items-center gap-2.5 cursor-pointer"
              >
                <div className="w-9 h-9 rounded-lg bg-indigo-600 text-white font-bold flex items-center justify-center shadow-md shadow-indigo-600/30">
                  AK
                </div>
                <div>
                  <span className="font-bold tracking-tight block leading-none">Ankush Kushwaha</span>
                  <span className="text-[11px] text-indigo-400 font-medium flex items-center gap-1 mt-0.5">
                    🧭 Viewing: <strong className="uppercase">{activeSection}</strong>
                  </span>
                </div>
              </div>

              {/* Scroll-Spy Highlighted Nav Links */}
              <nav className="hidden lg:flex items-center gap-1.5 text-xs font-semibold">
                {navItems.map((item) => {
                  const isActive = activeSection === item.id;
                  return (
                    <a
                      key={item.id}
                      href={`#${item.id}`}
                      onMouseEnter={() => setHoveredItem(`Jump to ${item.label}`)}
                      className={`px-3 py-1.5 rounded-lg transition-all duration-200 ${
                        isActive
                          ? 'bg-indigo-600 text-white shadow-sm shadow-indigo-600/30 scale-105'
                          : darkMode
                          ? 'text-slate-400 hover:text-white hover:bg-slate-900'
                          : 'text-slate-600 hover:text-slate-900 hover:bg-slate-100'
                      }`}
                    >
                      {item.label}
                    </a>
                  );
                })}
              </nav>

              <div className="flex items-center gap-2.5">
                <button
                  onClick={() => setDarkMode(!darkMode)}
                  onMouseEnter={() => setHoveredItem('Switch Light / Dark Mode')}
                  className={`px-2.5 py-1.5 rounded-lg border text-xs font-semibold transition-all hover:scale-105 ${
                    darkMode
                      ? 'border-slate-800 bg-slate-900 hover:border-indigo-500 text-amber-400'
                      : 'border-slate-200 bg-slate-100 hover:border-indigo-500 text-slate-700'
                  }`}
                >
                  {darkMode ? '☀️ Light' : '🌙 Dark'}
                </button>
                <a
                  href="https://www.linkedin.com/in/isignbitwisegreedy007/"
                  target="_blank"
                  rel="noreferrer"
                  onMouseEnter={() => setHoveredItem('Open LinkedIn Profile')}
                  className="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-lg bg-indigo-600 hover:bg-indigo-500 text-white text-xs font-semibold transition-all hover:scale-105 shadow-md shadow-indigo-600/20"
                >
                  <span>LinkedIn ↗</span>
                </a>
              </div>
            </div>
          </header>

          {/* Floating Live Focus / Hover Indicator Pill */}
          <div
            className={`fixed bottom-4 right-4 z-40 hidden sm:flex items-center gap-2 px-3.5 py-2 rounded-full border text-xs font-medium backdrop-blur-md shadow-lg transition-all ${
              darkMode
                ? 'bg-slate-900/90 border-indigo-500/40 text-slate-200'
                : 'bg-white/90 border-indigo-300 text-slate-800'
            }`}
          >
            <span className="w-2 h-2 rounded-full bg-indigo-500 animate-ping" />
            <span className="text-slate-400">Focus:</span>
            <span className="font-semibold text-indigo-400 truncate max-w-[220px]">{hoveredItem}</span>
          </div>

          <main className="max-w-6xl mx-auto px-4 sm:px-6 py-12 space-y-24">
            {/* 1. HERO SECTION */}
            <section id="hero" className="grid lg:grid-cols-12 gap-8 items-center pt-2">
              <div className="lg:col-span-7 space-y-5">
                <div className="inline-flex items-center gap-2 px-3 py-1 rounded-full text-xs font-semibold bg-indigo-500/10 text-indigo-400 border border-indigo-500/20">
                  <span>✨ MCA Graduate • Frontend Developer Intern Candidate</span>
                </div>

                <h1 className="text-4xl sm:text-5xl font-extrabold tracking-tight leading-tight">
                  Curious how a fresher builds{' '}
                  <span className="text-transparent bg-clip-text bg-gradient-to-r from-indigo-400 to-emerald-400">
                    real-world websites?
                  </span>
                </h1>

                <p className={`text-base sm:text-lg leading-relaxed ${darkMode ? 'text-slate-400' : 'text-slate-600'}`}>
                  Hi, I’m <strong>Ankush Kushwaha</strong>. Instead of static screenshots, explore my interactive React portfolio—complete with a working <strong>Gym website</strong>, <strong>E-Commerce storefront</strong>, <strong>Daily Reminder app</strong>, and my <strong>earned certificates</strong>.
                </p>

                <div className="flex flex-wrap gap-3 pt-2">
                  <a
                    href="#curiosity"
                    onMouseEnter={() => setHoveredItem('Start Interactive Q&A Tour')}
                    className="px-5 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-white font-semibold text-sm transition-all hover:scale-105 shadow-lg shadow-indigo-600/25"
                  >
                    Start Guided Q&A Tour →
                  </a>
                  <a
                    href="#projects"
                    onMouseEnter={() => setHoveredItem('Jump to Live Website Demos')}
                    className={`px-5 py-2.5 rounded-xl font-semibold text-sm border transition-all hover:border-indigo-500 ${
                      darkMode ? 'border-slate-800 bg-slate-900 hover:bg-slate-800' : 'border-slate-300 bg-white hover:bg-slate-100'
                    }`}
                  >
                    Test Live Websites
                  </a>
                </div>
              </div>

              {/* Interactive Live Journey Tracker Card */}
              <div
                onMouseEnter={() => setHoveredItem('Live Portfolio Navigation Map')}
                className={`lg:col-span-5 rounded-2xl border p-6 space-y-4 transition-all hover:border-indigo-500/60 ${
                  darkMode ? 'bg-slate-900/75 border-slate-800' : 'bg-white border-slate-200 shadow-sm'
                }`}
              >
                <div className="flex items-center justify-between border-b pb-3 border-slate-800/60">
                  <span className="text-xs font-bold uppercase tracking-wider text-indigo-400">
                    Interactive Portfolio Map
                  </span>
                  <span className="inline-flex items-center gap-1.5 text-xs font-medium text-emerald-400">
                    <span className="w-2 h-2 rounded-full bg-emerald-400 animate-pulse" /> Ready for Internships
                  </span>
                </div>

                <div className="space-y-2.5 text-sm">
                  {[
                    { step: '01', title: 'Curiosity Q&A', desc: 'Why my MCA + client background fits frontend', target: '#curiosity' },
                    { step: '02', title: '4 Live Website Structures', desc: 'Gym, E-Commerce, Daily Reminder & Service Portal', target: '#projects' },
                    { step: '03', title: 'Earned Certificates', desc: 'Verified technical coursework & training', target: '#certificates' }
                  ].map((road) => (
                    <a
                      key={road.step}
                      href={road.target}
                      onMouseEnter={() => setHoveredItem(`Go to Step ${road.step}: ${road.title}`)}
                      className={`group flex items-center justify-between p-3 rounded-xl border transition-all hover:translate-x-1 hover:border-indigo-500 ${
                        darkMode ? 'bg-slate-950/70 border-slate-800/80' : 'bg-slate-50 border-slate-200'
                      }`}
                    >
                      <div className="flex items-center gap-3">
                        <span className="text-xs font-mono font-bold px-2 py-1 rounded bg-indigo-500/15 text-indigo-400">
                          {road.step}
                        </span>
                        <div>
                          <span className="font-semibold block group-hover:text-indigo-400 transition-colors">
                            {road.title}
                          </span>
                          <span className="text-xs text-slate-400">{road.desc}</span>
                        </div>
                      </div>
                      <span className="text-slate-500 group-hover:text-indigo-400">→</span>
                    </a>
                  ))}
                </div>
              </div>
            </section>

            {/* 2. CURIOSITY-DRIVEN Q&A SECTION */}
            <section id="curiosity" className="space-y-6 scroll-mt-24">
              <div className="space-y-2">
                <span className="text-xs font-bold uppercase tracking-wider text-indigo-400">
                  ❓ Recruiter Curiosity Explorer
                </span>
                <h2 className="text-2xl sm:text-3xl font-bold tracking-tight">
                  Got questions before hiring a fresher? Click to reveal.
                </h2>
              </div>

              <div className="space-y-3">
                {curiosityPrompts.map((item, idx) => {
                  const isOpen = openQuestion === idx;
                  return (
                    <div
                      key={idx}
                      onMouseEnter={() => setHoveredItem(`Question ${idx + 1}: Click to expand`)}
                      className={`rounded-2xl border transition-all duration-300 ${
                        isOpen
                          ? 'border-indigo-500 bg-indigo-500/5 shadow-lg shadow-indigo-500/10'
                          : darkMode
                          ? 'border-slate-800 bg-slate-900/50 hover:border-slate-700'
                          : 'border-slate-200 bg-white hover:border-slate-300'
                      }`}
                    >
                      <button
                        onClick={() => setOpenQuestion(isOpen ? -1 : idx)}
                        className="w-full text-left p-5 flex items-center justify-between gap-4"
                      >
                        <span className="font-bold text-base sm:text-lg flex items-center gap-3">
                          <span className="w-7 h-7 rounded-full bg-indigo-600/20 text-indigo-400 text-xs font-bold flex items-center justify-center shrink-0">
                            Q{idx + 1}
                          </span>
                          {item.q}
                        </span>
                        <span
                          className={`text-xs font-semibold px-2.5 py-1 rounded-full transition-colors ${
                            isOpen ? 'bg-indigo-600 text-white' : 'bg-slate-800 text-slate-400'
                          }`}
                        >
                          {isOpen ? 'Viewing' : 'Reveal'}
                        </span>
                      </button>

                      {isOpen && (
                        <div className="px-5 pb-5 pt-2 border-t border-slate-800/50 space-y-3 animate-fadeIn">
                          <p className={`text-sm sm:text-base leading-relaxed ${darkMode ? 'text-slate-300' : 'text-slate-700'}`}>
                            {item.a}
                          </p>
                          <a
                            href={`#${item.targetSection}`}
                            className="inline-flex items-center gap-1.5 text-xs font-bold text-emerald-400 hover:underline"
                          >
                            {item.ctaLabel}
                          </a>
                        </div>
                      )}
                    </div>
                  );
                })}
              </div>
            </section>

            {/* 3. INTERACTIVE WEBSITE STRUCTURES & FILE INSPECTOR */}
            <section id="projects" className="space-y-6 scroll-mt-24">
              <div className="space-y-1.5">
                <h2 className="text-2xl sm:text-3xl font-bold tracking-tight">
                  Interactive Website Structures & Daily Apps
                </h2>
                <p className={`text-sm sm:text-base ${darkMode ? 'text-slate-400' : 'text-slate-600'}`}>
                  Click any project card to interact with the live UI, or toggle <strong>Inspect Files</strong> to see how its React components are structured.
                </p>
              </div>

              <div className="grid sm:grid-cols-2 lg:grid-cols-4 gap-3.5">
                {projects.map((proj) => {
                  const isSelected = activeProject === proj.id;
                  return (
                    <button
                      key={proj.id}
                      onClick={() => {
                        setActiveProject(proj.id);
                        setProjectTab('preview');
                      }}
                      onMouseEnter={() => setHoveredItem(`Project: ${proj.name}`)}
                      className={`group text-left p-4 rounded-2xl border transition-all duration-200 hover:-translate-y-1 ${
                        isSelected
                          ? 'border-indigo-500 bg-indigo-600/15 ring-2 ring-indigo-500/40 shadow-lg shadow-indigo-500/10'
                          : darkMode
                          ? 'border-slate-800 bg-slate-900/60 hover:border-indigo-500/50'
                          : 'border-slate-200 bg-white hover:border-indigo-400'
                      }`}
                    >
                      <div className="flex items-center justify-between mb-3">
                        <span className="text-xl">{proj.badge}</span>
                        <span className="text-[11px] font-semibold text-indigo-400">{proj.category}</span>
                      </div>
                      <h3 className="font-bold text-sm mb-1.5 group-hover:text-indigo-400 transition-colors">
                        {proj.name}
                      </h3>
                      <p className="text-xs text-slate-400 italic">“{proj.curiosityHook}”</p>
                    </button>
                  );
                })}
              </div>

              {/* Sandbox Window */}
              <div
                className={`rounded-2xl border overflow-hidden transition-all ${
                  darkMode ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200 shadow-md'
                }`}
              >
                <div
                  className={`px-4 py-3 border-b flex flex-wrap items-center justify-between gap-3 ${
                    darkMode ? 'bg-slate-950 border-slate-800' : 'bg-slate-100 border-slate-200'
                  }`}
                >
                  <div className="flex items-center gap-2">
                    <span className="w-3 h-3 rounded-full bg-rose-500" />
                    <span className="w-3 h-3 rounded-full bg-amber-500" />
                    <span className="w-3 h-3 rounded-full bg-emerald-500" />
                    <span className="ml-2 text-xs font-mono text-indigo-400">
                      running://{activeProject}-app/{projectTab}
                    </span>
                  </div>

                  <div className="flex items-center gap-2">
                    <button
                      onClick={() => setProjectTab('preview')}
                      onMouseEnter={() => setHoveredItem('Switch to Interactive Website UI')}
                      className={`px-3 py-1 rounded-lg text-xs font-semibold transition-all ${
                        projectTab === 'preview'
                          ? 'bg-indigo-600 text-white'
                          : 'bg-slate-800/70 text-slate-400 hover:text-white'
                      }`}
                    >
                      👁️ Live Website UI
                    </button>
                    <button
                      onClick={() => setProjectTab('files')}
                      onMouseEnter={() => setHoveredItem('Inspect React Component Files')}
                      className={`px-3 py-1 rounded-lg text-xs font-semibold transition-all ${
                        projectTab === 'files'
                          ? 'bg-emerald-600 text-white'
                          : 'bg-slate-800/70 text-slate-400 hover:text-white'
                      }`}
                    >
                      📁 Inspect Files
                    </button>
                  </div>
                </div>

                <div className="p-6">
                  {projectTab === 'files' ? (
                    <div className="space-y-4">
                      <h3 className="font-bold text-base text-emerald-400">
                        Component & File Architecture — {projects.find((p) => p.id === activeProject)?.name}
                      </h3>
                      <div className="grid md:grid-cols-3 gap-3">
                        {projects
                          .find((p) => p.id === activeProject)
                          ?.files.map((file) => (
                            <div
                              key={file.name}
                              onMouseEnter={() => setHoveredItem(`File: ${file.name}`)}
                              className={`p-4 rounded-xl border transition-all hover:border-emerald-500 hover:-translate-y-0.5 ${
                                darkMode ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-200'
                              }`}
                            >
                              <div className="font-mono text-xs font-bold text-emerald-400 mb-1.5">
                                {file.name}
                              </div>
                              <p className="text-xs text-slate-400 leading-relaxed">{file.desc}</p>
                            </div>
                          ))}
                      </div>
                    </div>
                  ) : (
                    <>
                      {/* 1. GYM WEBSITE */}
                      {activeProject === 'gym' && (
                        <div className="space-y-6">
                          <div className="rounded-xl bg-gradient-to-r from-slate-950 via-indigo-950 to-slate-900 text-white p-6 border border-indigo-500/20 flex flex-col md:flex-row items-start md:items-center justify-between gap-6">
                            <div className="space-y-2 max-w-xl">
                              <span className="text-xs font-bold uppercase tracking-wider text-amber-400">
                                IronPulse Fitness Club
                              </span>
                              <h3 className="text-2xl font-extrabold">
                                Transform Your Strength. Join Kanpur’s Modern Gym.
                              </h3>
                              <p className="text-sm text-slate-300">
                                Click any membership card below to compare plans or reserve a free trial pass.
                              </p>
                            </div>
                            <button
                              onClick={() => setBookedTrial(!bookedTrial)}
                              onMouseEnter={() => setHoveredItem('Gym CTA: Book Free 3-Day Trial')}
                              className={`px-5 py-2.5 rounded-lg font-semibold text-sm shrink-0 transition-all hover:scale-105 ${
                                bookedTrial
                                  ? 'bg-emerald-600 text-white'
                                  : 'bg-amber-500 hover:bg-amber-400 text-slate-950'
                              }`}
                            >
                              {bookedTrial ? '✓ Free 3-Day Pass Reserved!' : 'Book Free 3-Day Trial'}
                            </button>
                          </div>

                          <div className="grid md:grid-cols-3 gap-4">
                            {[
                              { id: 'basic', name: 'Starter Plan', price: '₹999/mo', perks: ['Gym Floor Access', 'Cardio Zone', 'Locker Facility'] },
                              { id: 'pro', name: 'Pro Transformation', price: '₹1,799/mo', perks: ['All Starter Perks', '4 Personal Trainer Sessions', 'Custom Diet Chart'] },
                              { id: 'athlete', name: 'Annual Athlete', price: '₹14,999/yr', perks: ['Unlimited Classes', 'Body Composition Scan', 'Free Guest Pass'] }
                            ].map((tier) => (
                              <div
                                key={tier.id}
                                onClick={() => setGymPlan(tier.id)}
                                onMouseEnter={() => setHoveredItem(`Select Gym Tier: ${tier.name}`)}
                                className={`cursor-pointer p-5 rounded-xl border transition-all hover:-translate-y-1 ${
                                  gymPlan === tier.id
                                    ? 'border-amber-500 bg-amber-500/10 ring-1 ring-amber-500'
                                    : darkMode
                                    ? 'border-slate-800 bg-slate-950/60 hover:border-slate-700'
                                    : 'border-slate-200 bg-slate-50'
                                }`}
                              >
                                <div className="flex justify-between items-center mb-2">
                                  <h4 className="font-bold">{tier.name}</h4>
                                  {gymPlan === tier.id && (
                                    <span className="text-xs font-semibold text-amber-400">Active Plan</span>
                                  )}
                                </div>
                                <div className="text-2xl font-extrabold mb-3">{tier.price}</div>
                                <ul className="space-y-1.5 text-xs text-slate-400">
                                  {tier.perks.map((perk) => (
                                    <li key={perk}>✓ {perk}</li>
                                  ))}
                                </ul>
                              </div>
                            ))}
                          </div>
                        </div>
                      )}

                      {/* 2. E-COMMERCE STOREFRONT */}
                      {activeProject === 'ecommerce' && (
                        <div className="grid lg:grid-cols-12 gap-6">
                          <div className="lg:col-span-8 space-y-4">
                            <div className="flex items-center justify-between">
                              <h3 className="font-bold text-lg">UrbanCart Storefront Catalog</h3>
                              <span className="text-xs text-indigo-400 font-medium">Test live cart updates →</span>
                            </div>
                            <div className="grid sm:grid-cols-3 gap-4">
                              {storeProducts.map((item) => (
                                <div
                                  key={item.id}
                                  onMouseEnter={() => setHoveredItem(`Product: ${item.name}`)}
                                  className={`p-4 rounded-xl border flex flex-col justify-between space-y-3 transition-all hover:border-indigo-500 ${
                                    darkMode ? 'bg-slate-950/70 border-slate-800' : 'bg-slate-50 border-slate-200'
                                  }`}
                                >
                                  <div>
                                    <span className="inline-block px-2 py-0.5 text-[10px] font-bold rounded bg-emerald-500/15 text-emerald-400 mb-2">
                                      {item.tag}
                                    </span>
                                    <h4 className="font-semibold text-sm">{item.name}</h4>
                                    <p className="text-base font-bold text-indigo-400 mt-1">₹{item.price}</p>
                                  </div>
                                  <button
                                    onClick={() => addToCart(item)}
                                    className="w-full py-2 rounded-lg bg-indigo-600 hover:bg-indigo-500 text-white text-xs font-semibold transition-all active:scale-95"
                                  >
                                    + Add to Cart
                                  </button>
                                </div>
                              ))}
                            </div>
                          </div>

                          <div
                            className={`lg:col-span-4 p-4 rounded-xl border flex flex-col justify-between ${
                              darkMode ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-200'
                            }`}
                          >
                            <div className="space-y-3">
                              <div className="flex items-center justify-between border-b pb-2 border-slate-800">
                                <span className="font-bold text-sm">
                                  🛒 Live Cart ({cart.reduce((a, b) => a + b.qty, 0)})
                                </span>
                                {cart.length > 0 && (
                                  <button onClick={() => setCart([])} className="text-xs text-rose-400 hover:underline">
                                    Clear
                                  </button>
                                )}
                              </div>
                              {cart.length === 0 ? (
                                <p className="text-xs text-slate-400 py-6 text-center">
                                  Cart is empty. Click "+ Add to Cart" on any item.
                                </p>
                              ) : (
                                <div className="space-y-2 max-h-40 overflow-y-auto">
                                  {cart.map((c) => (
                                    <div key={c.id} className="flex justify-between text-xs">
                                      <span>{c.name} × {c.qty}</span>
                                      <span className="font-semibold">₹{c.price * c.qty}</span>
                                    </div>
                                  ))}
                                </div>
                              )}
                            </div>
                            <div className="pt-3 border-t border-slate-800 mt-4 flex items-center justify-between">
                              <span className="text-xs text-slate-400">Total Payable</span>
                              <span className="text-lg font-extrabold text-emerald-400">₹{cartTotal}</span>
                            </div>
                          </div>
                        </div>
                      )}

                      {/* 3. DAILY REMINDER APP */}
                      {activeProject === 'reminder' && (
                        <div className="max-w-2xl mx-auto space-y-5">
                          <div className="flex items-center justify-between">
                            <div>
                              <h3 className="font-bold text-lg">DayTrack — Daily Reminder & Routine Planner</h3>
                              <p className="text-xs text-slate-400">
                                Schedule a daily reminder, check off completed tasks, or delete items.
                              </p>
                            </div>
                            <span className="px-2.5 py-1 rounded-full text-xs font-semibold bg-indigo-500/15 text-indigo-400">
                              {reminders.filter((r) => !r.done).length} Pending
                            </span>
                          </div>

                          <form onSubmit={handleAddReminder} className="flex flex-col sm:flex-row gap-2">
                            <input
                              type="text"
                              value={newReminder}
                              onChange={(e) => setNewReminder(e.target.value)}
                              placeholder="Add a daily reminder..."
                              className={`flex-1 px-3.5 py-2 rounded-lg border text-sm focus:outline-none focus:border-indigo-500 ${
                                darkMode ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-300'
                              }`}
                            />
                            <input
                              type="text"
                              value={newTime}
                              onChange={(e) => setNewTime(e.target.value)}
                              className={`sm:w-28 px-3 py-2 rounded-lg border text-sm focus:outline-none focus:border-indigo-500 ${
                                darkMode ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-300'
                              }`}
                            />
                            <button
                              type="submit"
                              className="px-4 py-2 rounded-lg bg-indigo-600 hover:bg-indigo-500 text-white text-sm font-semibold"
                            >
                              + Add
                            </button>
                          </form>

                          <div className="space-y-2">
                            {reminders.map((rem) => (
                              <div
                                key={rem.id}
                                className={`p-3 rounded-xl border flex items-center justify-between gap-3 transition-all hover:border-indigo-500/50 ${
                                  darkMode ? 'bg-slate-950/70 border-slate-800' : 'bg-slate-50 border-slate-200'
                                }`}
                              >
                                <button
                                  onClick={() => toggleReminder(rem.id)}
                                  className="flex items-center gap-3 text-left flex-1"
                                >
                                  <span
                                    className={`w-5 h-5 rounded-md border flex items-center justify-center text-xs ${
                                      rem.done ? 'bg-emerald-500 border-emerald-500 text-white' : 'border-slate-500'
                                    }`}
                                  >
                                    {rem.done && '✓'}
                                  </span>
                                  <div>
                                    <span className={`text-sm font-medium block ${rem.done ? 'line-through text-slate-500' : ''}`}>
                                      {rem.title}
                                    </span>
                                    <span className="text-[11px] text-indigo-400">
                                      🕒 {rem.time} • {rem.category}
                                    </span>
                                  </div>
                                </button>
                                <button
                                  onClick={() => deleteReminder(rem.id)}
                                  className="px-2 py-1 text-xs text-slate-400 hover:text-rose-400 transition-colors"
                                >
                                  Delete
                                </button>
                              </div>
                            ))}
                          </div>
                        </div>
                      )}

                      {/* 4. BUSINESS SERVICE PORTAL */}
                      {activeProject === 'business' && (
                        <div className="space-y-4">
                          <div className="flex flex-wrap items-center justify-between gap-3">
                            <div>
                              <h3 className="font-bold text-lg">LocalBiz Agency & Service Structure</h3>
                              <p className="text-xs text-slate-400">
                                Filterable service packages designed to convert visitors into leads.
                              </p>
                            </div>
                            <div className="flex gap-1.5">
                              {['All', 'Web', 'Business', 'Growth'].map((cat) => (
                                <button
                                  key={cat}
                                  onClick={() => setServiceFilter(cat)}
                                  className={`px-3 py-1 rounded-lg text-xs font-semibold transition-colors ${
                                    serviceFilter === cat
                                      ? 'bg-indigo-600 text-white'
                                      : darkMode
                                      ? 'bg-slate-950 text-slate-400 hover:text-white'
                                      : 'bg-slate-100 text-slate-600'
                                  }`}
                                >
                                  {cat}
                                </button>
                              ))}
                            </div>
                          </div>

                          <div className="grid sm:grid-cols-3 gap-4">
                            {businessServices
                              .filter((s) => serviceFilter === 'All' || s.type === serviceFilter)
                              .map((service) => (
                                <div
                                  key={service.id}
                                  className={`p-4 rounded-xl border space-y-2 transition-all hover:border-indigo-500 ${
                                    darkMode ? 'bg-slate-950/70 border-slate-800' : 'bg-slate-50 border-slate-200'
                                  }`}
                                >
                                  <span className="text-[11px] font-semibold text-indigo-400">
                                    {service.type} Package
                                  </span>
                                  <h4 className="font-bold text-sm">{service.title}</h4>
                                  <div className="text-lg font-extrabold">{service.price}</div>
                                </div>
                              ))}
                          </div>
                        </div>
                      )}
                    </>
                  )}
                </div>
              </div>
            </section>

            {/* 4. EARNED CERTIFICATES SECTION */}
            <section id="certificates" className="space-y-6 scroll-mt-24">
              <div>
                <h2 className="text-2xl sm:text-3xl font-bold tracking-tight">
                  🏅 Earned Certificates & Credentials
                </h2>
                <p className={`text-sm mt-1 ${darkMode ? 'text-slate-400' : 'text-slate-600'}`}>
                  Click any certificate card to inspect covered skills.
                </p>
              </div>

              <div className="grid md:grid-cols-3 gap-4">
                {certificates.map((cert) => (
                  <div
                    key={cert.id}
                    onClick={() => setSelectedCert(cert)}
                    onMouseEnter={() => setHoveredItem(`Inspect Certificate: ${cert.title}`)}
                    className={`group cursor-pointer p-5 rounded-2xl border transition-all duration-200 hover:-translate-y-1 ${
                      darkMode
                        ? 'bg-slate-900/70 border-slate-800 hover:border-indigo-500 hover:shadow-lg hover:shadow-indigo-500/10'
                        : 'bg-white border-slate-200 hover:border-indigo-400 shadow-sm'
                    }`}
                  >
                    <div className="flex items-start justify-between gap-2 mb-3">
                      <span className="text-xl">📜</span>
                      <span className="text-xs font-semibold px-2.5 py-0.5 rounded-full bg-emerald-500/10 text-emerald-400">
                        Verified • {cert.date}
                      </span>
                    </div>
                    <h3 className="font-bold text-base mb-1 group-hover:text-indigo-400 transition-colors">
                      {cert.title}
                    </h3>
                    <p className="text-xs text-slate-400 mb-4">{cert.issuer}</p>
                    <div className="flex flex-wrap gap-1.5">
                      {cert.skills.map((skill) => (
                        <span
                          key={skill}
                          className={`text-[11px] px-2 py-0.5 rounded ${
                            darkMode ? 'bg-slate-950 text-slate-300' : 'bg-slate-100 text-slate-700'
                          }`}
                        >
                          {skill}
                        </span>
                      ))}
                    </div>
                  </div>
                ))}
              </div>
            </section>

            {/* 5. TECH STACK SECTION */}
            <section id="skills" className="space-y-6 scroll-mt-24">
              <h2 className="text-2xl sm:text-3xl font-bold tracking-tight">
                💻 Frontend Intern Tech Stack
              </h2>

              <div className="grid sm:grid-cols-2 lg:grid-cols-4 gap-4">
                {[
                  { group: 'Core Frontend', items: ['HTML5 Semantic Structure', 'CSS3 & Tailwind CSS', 'JavaScript (ES6+)', 'Responsive Mobile-First UI'] },
                  { group: 'React Ecosystem', items: ['React Functional Components', 'useState & useEffect Hooks', 'Props & Conditional UI', 'Reusable Card Layouts'] },
                  { group: 'Programming & Logic', items: ['C++ Problem Solving', 'Data Structures Basics', 'REST APIs (Fetch/JSON)', 'Form Validation'] },
                  { group: 'Workflow & Tools', items: ['Git & GitHub', 'Vite Build Tool', 'Chrome DevTools', 'Clean Folder Architecture'] }
                ].map((box) => (
                  <div
                    key={box.group}
                    onMouseEnter={() => setHoveredItem(`Skill Group: ${box.group}`)}
                    className={`p-5 rounded-2xl border transition-all hover:border-indigo-500/60 ${
                      darkMode ? 'bg-slate-900/60 border-slate-800' : 'bg-white border-slate-200'
                    }`}
                  >
                    <h3 className="font-bold text-sm text-indigo-400 mb-3">{box.group}</h3>
                    <ul className="space-y-2 text-sm">
                      {box.items.map((skill) => (
                        <li key={skill}>✓ {skill}</li>
                      ))}
                    </ul>
                  </div>
                ))}
              </div>
            </section>

            {/* 6. CONTACT / HIRE ME SECTION */}
            <section
              id="contact"
              onMouseEnter={() => setHoveredItem('Ready to Connect for Frontend Internships')}
              className={`scroll-mt-24 rounded-2xl border p-6 sm:p-8 flex flex-col md:flex-row items-start md:items-center justify-between gap-6 ${
                darkMode ? 'bg-indigo-950/25 border-indigo-500/30' : 'bg-indigo-50 border-indigo-200'
              }`}
            >
              <div className="space-y-2 max-w-xl">
                <h2 className="text-2xl font-bold">Ready to add a curious, fast-learning Frontend Intern?</h2>
                <p className={`text-sm ${darkMode ? 'text-slate-300' : 'text-slate-700'}`}>
                  Available immediately for Frontend Developer Intern roles. Let’s connect on LinkedIn or email to discuss how I can contribute to your UI team.
                </p>
              </div>
              <div className="flex flex-wrap gap-3">
                <button
                  onClick={copyEmail}
                  className="px-4 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-white text-sm font-semibold transition-all hover:scale-105"
                >
                  {copiedEmail ? '✓ Email Copied!' : '✉️ Copy Contact Email'}
                </button>
                <a
                  href="https://www.linkedin.com/in/isignbitwisegreedy007/"
                  target="_blank"
                  rel="noreferrer"
                  className={`px-4 py-2.5 rounded-xl border text-sm font-semibold transition-all hover:border-indigo-500 ${
                    darkMode ? 'border-slate-700 bg-slate-900 hover:bg-slate-800' : 'border-slate-300 bg-white hover:bg-slate-100'
                  }`}
                >
                  Connect on LinkedIn ↗
                </a>
              </div>
            </section>
          </main>

          {/* Certificate Detail Modal */}
          {selectedCert && (
            <div className="fixed inset-0 z-50 bg-black/70 backdrop-blur-sm flex items-center justify-center p-4">
              <div
                className={`max-w-md w-full rounded-2xl border p-6 space-y-4 ${
                  darkMode ? 'bg-slate-900 border-slate-700' : 'bg-white border-slate-200'
                }`}
              >
                <div className="flex items-start justify-between">
                  <span className="text-indigo-400 font-semibold text-sm">📄 Certificate Details</span>
                  <button onClick={() => setSelectedCert(null)} className="px-2 py-0.5 rounded-lg hover:bg-slate-800">
                    ✕
                  </button>
                </div>
                <div>
                  <h3 className="text-xl font-bold">{selectedCert.title}</h3>
                  <p className="text-xs text-slate-400 mt-1">
                    {selectedCert.issuer} • {selectedCert.date}
                  </p>
                </div>
                <p className="text-sm leading-relaxed text-slate-300">{selectedCert.credentialNote}</p>
                <div className="flex flex-wrap gap-1.5 pt-2">
                  {selectedCert.skills.map((s) => (
                    <span
                      key={s}
                      className="px-2.5 py-1 rounded-md text-xs font-medium bg-indigo-500/15 text-indigo-400"
                    >
                      {s}
                    </span>
                  ))}
                </div>
              </div>
            </div>
          )}
        </div>
      );
    }

    const root = ReactDOM.createRoot(document.getElementById('root'));
    root.render(<PortfolioApp />);
  </script>
</body>
</html>Personal SDE &amp; Front-End Developer Portfolio — React.js, TypeScript, JavaScript (ES6+), HTML5, CSS3, C/C++
