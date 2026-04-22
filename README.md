# Dominican Medical Association of New York

> *Médicos unidos en esfuerzos y avances para la comunidad. Desde 1997.*

Cinematic, bilingual (EN/ES) website for the Dominican Medical Association of New York — a 501(c) nonprofit founded April 26, 1997, serving Dominican-heritage physicians, International Medical Graduates (IMGs), and the Dominican community of Northern Manhattan and the Bronx.

## Stack

- Vanilla HTML / CSS / JavaScript
- GSAP 3.12.5 + ScrollTrigger (CDN)
- Google Fonts: Fraunces, Inter, Cormorant Garamond, Jost
- Seedance 2.0 Pro (WaveSpeed) — scroll-driven canvas frame engine, 121 frames @ 24fps
- ElevenLabs ConvAI bilingual voice agent + Twilio phone line (set up in Phase 8)
- Stripe Checkout (membership + tiered donations)
- Vercel hosting + GitHub auto-deploy

## Visual System

**Vibe:** Caribbean-Modernist Civic
**Palette:**
- Ocean Navy `#0B2A4A` — medical authority
- Caduceus Crimson `#C8102E` — Dominican-flag red (advocacy)
- Antillean Saffron `#E8A04C` — the differentiator
- Palm Green `#3F7D5C` — wellness/positive states
- Sand Cream `#F5EFE3` — warm base
- Parchment `#FAF6EE` — elevated card surfaces
- Inwood Midnight `#1A1A1A` — body text

**Typography:** Fraunces (display, variable optical) + Inter (body) + Cormorant Garamond italic (accent) + Jost (uppercase eyebrows)

## 14 Sections

1. Hero — scroll-driven canvas (121 frames of DMA conference at Columbia)
2. Hero Marquee — bilingual two-row kinetic strip
3. Mission — text-mask reveal of "SALUD"
4. About — split-scroll with Washington Heights family + odometer impact stats
5. Programs — sticky-stack of 6 programs
6. Doctor Directory — magnetic grid of NPI-verified Dominican physicians
7. Doctor Spotlight — theater-curtain reveal magazine feature
8. Events & News — accordion-slider (Columbia partnership · Annual Gala · USMLE Cohort · Health Fair)
9. Leadership — flip-cards with portraits
10. Partner Hospital Wall — kinetic-marquee
11. Member Testimonials — sticky-cards on dark navy
12. Get Involved — membership tiers + impact donations with mesh-gradient panels
13. Newsletter — bilingual ¡Escucha Esto! signup
14. Contact + Footer — 3-column with trust signals (501(c), EIN, GuideStar, Charity Navigator)

## Deploy

```bash
# Vercel
cd .. && npx vercel --yes --prod --name dominican-medical-association

# Custom domain (when ready)
npx vercel domains add dmanewyork.com
npx vercel domains add www.dmanewyork.com
```

DNS records for Cloudflare (or current registrar):
- `A` `@` → `76.76.21.21` (DNS only, not proxied)
- `CNAME` `www` → `cname.vercel-dns.com`

## Built By

[VioX AI · Cinematic Sites Studio](https://viox.ai) — April 2026
