# SOFTWARE\_SPEC.md — Aureo Labs (aureolabs.dev)

**Owner:** Aureo Labs by MADFAM
**Doc status:** v1 (shipping spec)
**Last updated:** 2025‑08‑24
**Audience:** Product, Design, Engineering, Marketing, Security/Compliance

---

## 0) Purpose & Outcomes

**Goal:** Launch a fast, premium, bilingual website for **Aureo Labs** at **aureolabs.dev** that:

* Explains what Aureo Labs is and how we work (“**Labs build Studios**”).
* Showcases capabilities, security posture, and evidence (case studies).
* Cross‑links to the flagship product **Aureo Studio** (**aureo.studio**) and other Studios (e.g., **Cotiza Studio** at **cotiza.studio**).
* Converts qualified interest via **intake form** and **calendar booking**.

**Primary KPIs (first 60–90 days):**

* ≥ 3 qualified opportunities/mo via Contact/Intake.
* Avg time on page ≥ 90s; bounce ≤ 45%.
* ≥ 25% of visitors reach **/studios**; ≥ 15% click‑through to **aureo.studio** or **cotiza.studio**.

**Secondary KPIs:** Press/mentions; case‑study downloads; Vendor DD pack requests.

---

## 1) Brand & Messaging Constraints

* **Brand name:** **Aureo Labs** (company/studio). **Lockup:** “Aureo Labs **by MADFAM**”.
* **Narrative:** *Augmented Intelligence for operators*; **transparent by design**; **approve, observe, undo**.
* **Tagline (EN):** *From blueprint to backend — premium software and operator co‑pilots.*
  **Tagline (ES):** *Del plano al backend — software premium y copilotos para operadores.*
* **Voice:** Solarpunk optimistic, precise/engineering, minimalist‑premium.
* **Language system:** **Spanish primary**, English secondary (toggle); URLs use language **prefixes**: `/es/*` and `/en/*`. Default locale **/es**.

---

## 2) Information Architecture (Routes)

**Top‑level navigation (localized):** *Studios · Approach · Capabilities · Work · Security · About · Contact*

**Routes (all bilingual via /es and /en prefixes):**

* `/` → **redirect to** `/es` (MX audience default)
* `/es` (Home‑ES) / `/en` (Home‑EN)
* `/es/studios` / `/en/studios` → Studios hub (Aureo Studio, Cotiza Studio, future)

  * `/es/aureo-studio` (overview page) → CTA to **aureo.studio**
  * `/es/cotiza` (overview page) → CTA to **cotiza.studio**
* `/es/approach` / `/en/approach` → Strategy → 30‑Day Co‑Pilot Pilot → MVP in 90
* `/es/capabilities` / `/en/capabilities` → design systems, full‑stack, agents, integrations, SRE
* `/es/work` / `/en/work` → case studies (2–4) + filters
* `/es/security` / `/en/security` → Vendor DD pack, data residency, controls, AI governance
* `/es/about` / `/en/about` → team, ethos, hiring
* `/es/contact` / `/en/contact` → intake form + calendar embed
* Legal: `/es/legal/privacidad`, `/en/legal/privacy`; `/es/legal/terminos`, `/en/legal/terms`
* System: 404 `/es/404`, `/en/404`

**Cross‑domain links & redirects:**

* **Header CTA:** *Aureo Studio* → `https://aureo.studio`
* **Studios hub cards:** Aureo Studio, Cotiza Studio → external links to product domains.
* `https://aureo.studio/labs` → **301 →** `https://aureolabs.dev`
* Optional: `https://aureolabs.dev/aureo` → **302 →** `https://aureo.studio` (keep overview page as canonical on aureolabs.dev for SEO).

---

## 3) Tech Stack & Hosting

* **Framework:** Next.js 14 (App Router) + TypeScript
* **Styling:** Tailwind CSS + shadcn/ui (Radix under the hood)
* **Animations:** Framer Motion (subtle)
* **Content:** MDX via Contentlayer (git‑based) for speed; future‑proof to Sanity/Headless CMS
* **i18n:** `next-intl` with locale prefixes `/es` (default) and `/en`
* **Forms:** Tally.so or Typeform embed + webhook to serverless API; fallback mailto
* **Analytics:** Vercel Web Analytics + privacy‑friendly Plausible (self‑host optional)
* **Search/Docs:** Local search (stork.js) for v1; Algolia backlog
* **Hosting:** Vercel (Edge + ISR); image optimization enabled
* **Icons:** Lucide
* **Charts (if any):** Recharts (only in case studies)

**Environments:** `production` (aureolabs.dev), `preview` (Vercel previews), `staging` (password‑protected).

---

## 4) Components (Design System)

* **Global**: Header (brand lockup + ES/EN toggle), Footer (links, social), LanguageSwitcher, CookieNotice (minimal)
* **Home:** Hero, Proof strip (logos/case blurbs), “What we build” tiles (Agents, Industrial Web Apps, R\&D Pilots), Process rail (Strategy → Pilot → MVP), Stacks/Integrations logo wall, Why Us (bilingual nearshore, manufacturing DNA, premium design), CTA block
* **Studios hub:** StudioCard (name, summary, badges, CTA), Family explainer (“Labs build Studios”) with diagram
* **Approach:** Timeline/Stepper, OfferCards (Augment Sprint, Co‑Pilot Pilot, MVP in 90)
* **Capabilities:** PillarCards (Design Systems, Full‑Stack, Agentic Automation, Integrations, DevOps/SRE, Security/Compliance), IntegrationConnectors list
* **Work (Case Studies):** CaseStudyCard (problem → build → outcome metrics), Filter by industry/type, Download link (PDF)
* **Security:** Accordion (Residency, Access Control, Incident, Vendor DD), Badge row (SOC2‑inspired, GDPR alignment), Download/request DD Pack
* **About:** Bio blocks, Values grid, Careers CTA
* **Contact:** Form + Calendar embed; Success state w/ warm follow‑up copy

**Content model (MDX frontmatter):**

```yaml
slug: "cotiza"
title_en: "Cotiza Studio"
title_es: "Cotiza Studio"
summary_en: "Automated quoting for digital fabrication."
summary_es: "Cotizaciones automáticas para fabricación digital."
badges: ["Studio", "Multi-tenant", "ERP-ready"]
links:
  - label: "Visit"
    href: "https://cotiza.studio"
```

---

## 5) SEO, Schema & Performance

**SEO basics:** localized titles/descriptions, hreflang links, canonical per locale; Open Graph/Twitter cards.

**JSON‑LD (examples)**

* **Organization (Aureo Labs) — on Home:**

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Aureo Labs",
  "url": "https://aureolabs.dev",
  "logo": "https://aureolabs.dev/og-logo.png",
  "parentOrganization": {"@type": "Organization", "name": "Innovaciones MADFAM S.A.S. de C.V."},
  "sameAs": ["https://aureo.studio", "https://cotiza.studio"]
}
</script>
```

* **SoftwareApplication (Aureo Studio) — on /studios and /aureo-studio overview:**

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "SoftwareApplication",
  "name": "Aureo Studio",
  "applicationCategory": "BusinessApplication",
  "operatingSystem": "Web",
  "brand": {"@type": "Brand", "name": "Aureo"},
  "url": "https://aureo.studio",
  "publisher": {"@type": "Organization", "name": "Aureo Labs"}
}
</script>
```

**Performance budgets:**

* LCP ≤ **2.0s** (3G Fast) on Home/Studios; TTI ≤ 3.0s; CLS ≤ 0.05.
* JS ≤ 160KB gz (initial route); images lazy‑loaded; use Next/Image.

**Sitemaps:** auto via `next-sitemap`; include both locales; robots allow all.

---

## 6) Accessibility & Internationalization

* WCAG **2.2 AA**: color contrast, focus order, skip links, semantic landmarks, alt text.
* All interactions keyboard and screen‑reader accessible.
* Language toggle persists; locale detection via Accept‑Language (soft prompt), but hard default `/es`.
* Avoid idioms; maintain consistent glossary (AI → “Inteligencia aumentada/augmented intelligence”).

---

## 7) Security, Privacy & Compliance

* **Headers:** HSTS, CSP (script/style/img connect allowlist), X‑Content‑Type‑Options, X‑Frame‑Options DENY, Referrer‑Policy strict‑origin‑when‑cross‑origin.
* **Forms:** csrf token; spam protection (hCaptcha). Store submissions in secure DB; notify via webhook; rotate keys quarterly.
* **Cookies:** only essential (locale); analytics via Plausible (no personal data). Cookie banner minimal in EU/US as needed.
* **Vendor DD Pack:** gate behind short form (name, email, org, intent). Auto‑email link + watermark PDF.
* **Privacy/Terms:** localized pages; DPA template link for clients.

---

## 8) Content & Copy (structure + tokens)

**Home (ES primary):**

* H1: *Del plano al backend — software premium y copilotos para operadores.*
* Sub: *IA aumentada, transparente por diseño. Approve · Observe · Undo.*
* Blocks: Proof → What we build → How we work → Stacks/Integrations → Why us → CTA.

**Studios hub:** “Laboratorios que construyen Studios”. Cards: **Aureo Studio**, **Cotiza Studio**, future.

**Approach:** 3 programs with scope bullets, timelines, sample pricing bands.

**Capabilities:** bullets for Design Systems, Full‑Stack, Agentic Automation, Integrations (ERP/MES/SCADA), DevOps/SRE, Security/Compliance.

**Work:** 2–4 case studies; each with before/after metrics (ES/EN blurbs); optional charts.

**Security:** residency (MX/US/EU), SOC2‑inspired controls, GDPR alignment, AI governance.

**Contact:** short form + calendar; privacy note.

> Copy v1 is delivered in `/content/es/*` and `/content/en/*` MDX files per route.

---

## 9) Analytics, Telemetry & Events

* Track: nav clicks, locale toggles, Studios card clicks, outbound to product domains, form starts/submits, DD requests.
* Custom events: `studio_card_click`, `outbound_aureo_studio`, `outbound_cotiza_studio`, `dd_pack_request`.
* Weekly report: traffic by locale; conversion; top referrers.

---

## 10) Deployment & CI/CD

* GitHub + Vercel; Preview deploys per PR; `main` → production.
* **Checks:** Typecheck, ESLint, Prettier, unit tests (Vitest), e2e (Playwright) for nav & forms.
* **Secrets:** Vercel env vars for form webhooks, Plausible domain key, hCaptcha.

---

## 11) Acceptance Criteria (Go‑Live)

* ✅ Lighthouse (Mobile): Performance ≥ 90, Acc ≥ 95, Best Practices ≥ 95, SEO ≥ 95.
* ✅ i18n: all routes function in **/es** and **/en** with correct hreflang/canonical.
* ✅ Studios hub shows **Aureo Studio** and **Cotiza Studio** with external CTAs working.
* ✅ Contact form stores submissions and sends notifications; calendar embed renders.
* ✅ Security headers and CSP verified; no console errors; all images compressed.
* ✅ JSON‑LD validates; sitemap/robots accessible.

---

## 12) Milestones (10‑day plan)

* **D1–2:** Scaffold Next.js app, i18n, layout, theme, Header/Footer, LanguageSwitcher; set routes.
* **D3–4:** Build Home, Studios hub, Approach, Capabilities; wire MDX content; add OG images.
* **D5:** Work + Security pages; DD Pack gating; Contact (form + calendar).
* **D6:** Copy v1 (ES/EN) into MDX; QA content; accessibility pass.
* **D7:** Analytics, events, sitemap, robots, JSON‑LD; 404; polish.
* **D8:** e2e tests; performance tuning; security headers; CSP.
* **D9:** Staging review; legal review (privacy/terms); fixes.
* **D10:** Launch to production; post‑launch check; monitoring.

---

## 13) Engineering Notes (samples)

**Route structure (App Router):**

```
/app
  /(es)
    /page.tsx
    /studios/page.tsx
    /aureo-studio/page.tsx
    /cotiza/page.tsx
    /approach/page.tsx
    /capabilities/page.tsx
    /work/page.tsx
    /security/page.tsx
    /about/page.tsx
    /contact/page.tsx
  /(en)
    ...same as above
  /components/*
  /content/{es,en}/*.mdx
  /api/contact/route.ts
  /api/dd-pack/route.ts
```

**Organization JSON‑LD React helper:**

```tsx
export function OrgSchema() {
  const data = {
    "@context": "https://schema.org",
    "@type": "Organization",
    name: "Aureo Labs",
    url: "https://aureolabs.dev",
    logo: "https://aureolabs.dev/og-logo.png",
    parentOrganization: {"@type":"Organization", name: "Innovaciones MADFAM S.A.S. de C.V."},
    sameAs: ["https://aureo.studio", "https://cotiza.studio"]
  };
  return (<script type="application/ld+json" dangerouslySetInnerHTML={{__html: JSON.stringify(data)}} />);
}
```

**Contact form API (pseudo):**

```ts
export async function POST(req: Request) {
  const body = await req.json();
  // validate + rate limit
  // store to DB (KV or Postgres)
  // webhook to Slack/CRM
  return Response.json({ok: true});
}
```

---

## 14) Risks & Mitigations

* **Name/domain confusion (Studio vs Labs):** Enforce headings as **Aureo Labs**; show footer note “at aureolabs.dev”; use Organization schema naming.
* **Legal/Compliance asks:** Have **Vendor DD pack** ready; link to **aureo.studio/legal** for product specifics.
* **Performance regressions:** Budget guardrails; CI Lighthouse check in preview.

---

## 15) Backlog (post‑launch)

* Blog/Notes section (MDX) with case updates.
* Careers page + application form.
* Search (Algolia) and filtered case studies.
* Press/Media kit page.
* Multi‑tenant locale expansion (pt‑BR, fr‑FR) if needed.

---

## 16) Owner Matrix

* **Product/PM:** Aldo (final call), EA/Chief of Staff (coordination)
* **Brand/Design:** MADFAM design lead
* **Engineering:** Web lead + 1 FE dev
* **Security:** Sec lead for DD pack + headers
* **Marketing/Comms:** PR/social for launch

---

## 17) Glossary

* **Studio:** end‑user workspace application (e.g., Aureo Studio, Cotiza Studio).
* **Labs:** the engineering studio (Aureo Labs) that builds Studios.
* **Augmented Intelligence:** operator co‑pilots with guardrails; explainable, auditable, reversible.
