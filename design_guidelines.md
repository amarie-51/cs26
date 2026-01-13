# Design Guidelines: Bachelor's in Computer Science Website

## Design Approach

**Reference-Based**: Drawing inspiration from modern educational platforms like Stanford Online, MIT OpenCourseWare, and Georgia Tech's online programs, combined with the clean, professional aesthetics of Linear and Stripe. This creates an academic site that feels contemporary, trustworthy, and aspirational.

**Core Principles:**
- Professional credibility with modern aesthetics
- Strong visual hierarchy emphasizing key conversion points
- Generous whitespace conveying academic prestige
- Student-centric imagery and storytelling

## Typography System

**Font Stack:** 
- Headings: Inter (700, 600) - professional, tech-forward
- Body: Inter (400, 500) - optimal readability
- Accents: JetBrains Mono (500) for technical elements (course codes, stats)

**Scale:**
- Hero Headlines: text-5xl lg:text-7xl (60-72px desktop)
- Page Titles: text-4xl lg:text-5xl
- Section Headers: text-3xl lg:text-4xl
- Card Titles: text-xl lg:text-2xl
- Body: text-base lg:text-lg
- Captions/Meta: text-sm

## Layout System

**Spacing Primitives:** Use Tailwind units of 4, 6, 8, 12, 16, 20, 24, 32
- Section padding: py-16 md:py-24 lg:py-32
- Card/component spacing: p-6 md:p-8
- Element gaps: gap-4, gap-6, gap-8, gap-12
- Container: max-w-7xl mx-auto px-4 md:px-6

**Grid Patterns:**
- Faculty cards: grid-cols-1 md:grid-cols-2 lg:grid-cols-3
- Student stories: grid-cols-1 md:grid-cols-3
- Key info cards: grid-cols-1 md:grid-cols-2 lg:grid-cols-4
- Curriculum timeline: Single column with year markers

## Component Architecture

### Navigation
Fixed top navigation with blur backdrop, logo left, centered menu items (Home, About Program, Faculty, Admissions, Contact), "Apply Now" CTA button right. Mobile: Hamburger menu with full-screen overlay.

### Hero Sections
**Home Hero:** Full-viewport (min-h-screen) with compelling student/campus image, large headline overlay "Shape the Future of Technology", subtitle, dual CTAs ("Explore Program" + "Apply Now"). Include statistics bar at bottom (e.g., "95% Employment Rate | 48 Credits | 4 Years").

**Subsequent Pages:** 60vh hero sections with relevant imagery, page title, breadcrumb navigation.

### Content Sections

**Student Stories (Home):**
Three-column grid with portrait photos (aspect-ratio-square), student quotes in card format with name, graduation year, current role. Photos should be professional headshots with academic/tech environment backgrounds.

**Key Info Cards (About):**
Four-column grid on desktop (Duration, Degree Type, Credits, Study Mode). Each card: large icon, bold number/value, descriptive text.

**Curriculum Timeline:**
Vertical timeline design with year markers (Year 1-4), expandable course lists, semester divisions. Use line connectors and circular year badges.

**Faculty Grid:**
Three-column layout with square photos, name in large text, title/specialization in medium weight, expandable bio (show first 2 lines, "Read more" link).

**Admissions Process:**
Numbered step cards (1-6) in two-column responsive grid. Each step: number badge, title, description, relevant deadline/requirement. "Apply Now" buttons trigger modal overlays.

**Contact Form:**
Two-column layout (60/40 split) - form fields left (name, email, message textarea), contact information right (address with map placeholder, phone, email, office hours, social icons).

### Modals
Application modal: centered overlay (max-w-2xl), form fields (Personal Info, Academic Background, Program Choice), progress indicator, "Submit Application" CTA.

## Images Specification

**Hero Images Required:**
- Home: Wide campus/computer lab shot showing diverse students collaborating on tech projects (16:9 ratio, min 1920x1080)
- About Program: Modern classroom/lab environment (same dimensions)
- Faculty: Academic building exterior or faculty lounge
- Admissions: Students in professional setting or graduation ceremony
- Contact: Campus building or welcoming entrance

**Supporting Images:**
- Student Stories: 3 professional portraits (square, 800x800)
- About Program: 2-3 candid student photos showing learning environments
- Faculty: Individual headshots (square, 600x600) for each faculty member

All hero buttons use backdrop-blur-md with semi-transparent backgrounds for optimal text readability over images.

## Interactive Elements

**Buttons:**
- Primary CTA: Large (px-8 py-4), rounded-lg, font-semibold
- Secondary: Outlined variant with same sizing
- Text links: Underline on hover, smooth transition

**Cards:**
Subtle shadow (shadow-sm), hover lift effect (hover:-translate-y-1), rounded-xl borders, transition-all duration-300.

**Animations:**
Minimal and purposeful - fade-in on scroll for cards, smooth page transitions, modal enter/exit animations. No distracting effects.

## Footer

Multi-column layout: Quick Links (all pages), Academic Info (accreditation, policies), Contact (address, phone), Social Media icons. Copyright and university logo centered at bottom. Spacing: py-16, bg uses distinct treatment to separate from page content.