# Nidhi Sarna – Personal Brand & EliKids Preschool Website

## Original Problem Statement
Personal website for Mrs. Nidhi Sarna — Early Childhood Educator from London, entrepreneur, and founder of Alpha Sonic Phonics, the EYFC teacher-training brand, and the newly opened EliKids Preschool & Enrichment Center. Site must showcase her story ("a lady who dreamt and delivered"), her impact stats (5000+ children via Phonics program, 5000+ solopreneurs via EYFC, 5000+ underprivileged children via CSR), and prominently feature the grand opening of the new EliKids franchise.

## Personas
- Parents of children aged 2–10 exploring phonics/reading support
- Teachers & women seeking EYFC teacher-training / solopreneur mentorship
- Schools & daycare centers exploring partnership
- Guests/RSVPs for EliKids Preschool Grand Opening

## Architecture
- Frontend: React 19 + Tailwind + shadcn/ui (Playfair Display + Manrope + Caveat)
- Backend: FastAPI + MongoDB (Motor)
- Single-page landing with anchor sections + `/api/contact` for form leads

## What's Implemented (2026-07-04)
- Full site rebuild with warm cream/orange/teal palette matching EliKids brand
- Sections: Nav, Hero, About, Impact (5000/5000/5000/3), Programs (4), Journey (8 milestones incl. EYFC & EliKids), Franchise (Grand Opening card with date/time/venue), Gallery (all 4 new photos + old placeholders), Testimonials, FAQ, Contact form
- New photos integrated: Nidhi in pink saree at EliKids wall, classroom CSR shot, EYFC women group, Grand Opening invitation card
- Backend endpoint: POST/GET `/api/contact` — persists leads to MongoDB
- data-testids across all key interactive elements

## Backlog (P1 / P2)
- Admin dashboard to view contact leads
- Blog CMS for phonics/parenting articles
- EYFC solopreneur enrollment funnel with Stripe/Razorpay
- Multi-language (Hindi/Arabic) toggle
- SEO metadata + OG images
- Email notification on contact submission (Resend/SendGrid)
