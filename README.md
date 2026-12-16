# NIKESH.DEV

Personal portfolio site — built to showcase my projects, technical skills, and experience across full-stack development and cybersecurity. Live, fast, and fully custom-built without templates.

**Live:** [nikesh-dev-sigma.vercel.app](https://nikesh-dev-sigma.vercel.app/)

---

## Tech Stack

- **Framework:** Next.js 14 (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS
- **Auth & Security:** Firebase Authentication (Admin-only) & Next.js Edge Middleware
- **Notifications:** Resend (Email) + Twilio (WhatsApp alerts)
- **Deployment:** Vercel

---

## Project Structure

```text
app/
  admin/            → Private dashboard (session & middleware protected)
  api/
    admin/session/  → Admin authentication & session handling
    contact/        → Contact form endpoint (triggers Email + WhatsApp)
  page.tsx          → Main portfolio landing page
  layout.tsx        → Root layout & metadata

components/
  HeroSection, AboutSection, ServicesSection, ExperienceSection,
  ProjectsSection, SkillsSection, TestimonialsSection, BlogSection,
  ContactSection, Navbar, Footer
  ui/               → Reusable UI primitives (cards, headers, animations)

lib/
  firebase.ts       → Firebase client initialization
  adminAuth.ts      → Admin login/logout & session verification
  notifications/
    email.ts        → Contact form email delivery via Resend
    whatsapp.ts     → Real-time WhatsApp alerts via Twilio
  utils.ts          → Helper utilities

middleware.ts       → Route protection for /admin/* endpoints
