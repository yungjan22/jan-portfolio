---
title: Web SEO
subtitle: Solving website conversion with speed, GEO and design systems
category: AI SEO · Conversion
org: Law firm
year: '2026'
tag: Live
order: 3
stage: ochre
short: Conversion rate 4% → 9%, page speed 6.7s → 0.7s
metric: I merged two design systems, sped up the front end and restructured the site for AI search. Conversion rate 4% → 9%, weekly users 851 → 1,795, Speed Index 6.7s → 0.7s.
summary: Google’s AI answered legal questions before people reached the firm’s site, and slow pages lost the rest. Hired for marketing, I took on the redesign and made it fast, and easy for AI to quote.
results: Conversion rate 4% → 9% · weekly users 851 → 1,795 · Speed Index 6.7s → 0.7s
problem: Google AI Overviews answered people’s questions before they reached the site, and slow pages lost many of the rest.
role: I led web design and front end. I merged two design systems into one set of tokens, optimized the front end and restructured the information architecture for AI search.
story:
  - label: The problem I fell for
    answer: 'The firm still ranked #1, but fewer people clicked. Google’s AI Overview filled the first screen, and our page took 6.7 seconds to show up.'
    media:
      - demo: web-seo-ai-run
  - label: What I found
    answer: 'Our best clients searched in a hurry: at the airport, just held at customs, or just checked into a downtown hotel. They clicked what the AI suggested and never scrolled down to us at #1.'
    media:
      - src: /work/web-seo/who-airport.webp
        alt: A traveller waiting alone at an airport gate
        size: third
        caption: At the airport
      - src: /work/web-seo/who-customs.webp
        alt: A desk phone by a window
        size: third
        caption: Just held at customs
      - src: /work/web-seo/who-hotel.webp
        alt: A hotel room downtown
        size: third
        caption: At a downtown hotel
  - label: Earning the owner’s trust
    answer: The owner feared a new theme would cost our ranking. So I rebuilt on a staging site, audited the code with AI and moved only once nothing was lost.
  - label: What I rebuilt
    answer: People in a hurry won’t wait 6.7 seconds. Two design systems were bloating every page, so I merged them into one set of tokens, cut the extra CSS and set rules for every image. Pages now show up almost ten times faster.
    media:
      - src: /work/web-seo/figma-library.webp
        alt: 'The merged Figma library: shared icon assets, Primary colour variables from 50 to 700 with #CC8800 at 500, and typography variables for desktop and mobile'
  - label: The call I’m proudest of
    answer: 'Write for the first reader, the AI. I designed an article template it can quote: a short answer up top, questions as headings, and FAQs marked up for search.'
    media:
      - src: /work/web-seo/article-template.webp
        alt: 'The article template, annotated: a Key takeaways box written to be cited in AI Overviews, early links back to pillar pages, a table of contents answering long-tail and People Also Ask questions, a clear call-to-action button, toggle FAQs that add Schema markup, and links to official sources'
  - label: Turning readers into clients
    answer: Most clients called, so I pinned our phone number to the top bar. Many would rather not talk, so every article also has a contact button halfway and at the end that opens a form.
    media:
      - demo: web-seo-call
        size: half
      - demo: web-seo-contact
        size: half
stat: 4% → 9%
statLabel: of visitors became clients, March to May 2026 (HubSpot)
flagItems:
  - value: 6.7s → 0.7s
    label: Speed Index, how fast the page shows up (Lighthouse)
  - value: 851 → 1,795
    label: weekly users in 8 weeks (GA4)
flagNote: Bounce rate fell from 60% to 40%. The site now appears in AI Overviews and People Also Ask, and HubSpot traces new leads to AI referrals.
lessonLabel: What I’d do differently
lesson: 'My accessibility audit fixed missing alt text, but the brand’s #CC8800 on white still fails WCAG contrast (about 3:1, text needs 4.5:1). The owner kept it, so I used navy and white where I could. Next time I’d test it with real readers, not just show the ratio.'
lessonMedia:
  - src: /work/web-seo/before-after.webp
    alt: 'Before and after: the old site with a teal header and a map, and the rebuilt site with a white navigation bar, a navy panel with white text, and the gold Book Consultation button'
closing: In an interview I’ll show you the token merge, the article template and the Lighthouse runs.
client: Thomas Wang & Associates, a law firm in Vancouver
roleTitle: Technical Designer
led: Web design, front end, information architecture, accessibility
team: Team of 3
teamSub: the owner, a marketing consultant and a technical advisor
timeline: Dec 2025 – Apr 2026
platform: Responsive website
platformSub: in several languages
hero: /work/web-seo/hero.webp
cardDemo: web-seo-overview
alt:
  hero: 'The rebuilt Thomas Wang & Associates site on a desktop, next to a Google AI Overview citing the firm and a HubSpot chart of conversion rate rising, with a new contact created from an AI referral by Gemini'
stageImage: /work/web-seo/stage-bg-light.webp
stageImageDark: /work/web-seo/stage-bg-dark.webp
---

## What went wrong

The firm still ranked #1 on Google, and impressions held. But fewer people clicked. Google’s AI Overview now filled the first screen and answered the question before anyone reached the site.

The few who did click waited 6.7 seconds for the page to show up. 60% of them left the landing page, and almost no one filled in the contact form.

## What I found

Search Console showed the firm hadn’t lost its ranking. It had lost the click. Lighthouse measured a Speed Index of 6.7 seconds, GA4 showed 60% of visitors leaving the landing page, and HubSpot showed almost no one filling in the contact form. The old site also had no semantic tags or structured data for AI search to read.

The data also showed who our clients really were. Most visits came in the daytime. Many new clients searched from the airport, some right after being held at customs, or from a downtown hotel after check-in. Then they called the firm, in a hurry to book a time. They did click, but only on what the AI suggested, a government site or another law firm. Few scrolled down to the firm’s #1 result.

## My role

I was hired as Marketing & Content Creator. The firm had no one in UX, so I took on web design and front end, working with the firm’s owner, a marketing consultant and a technical advisor.

## What I rebuilt for speed

The owner’s biggest fear was losing our ranking if we changed the theme. So I rebuilt the site on a staging copy, used AI to audit the code, and checked everything before we moved, so no content or data was lost.

Two design systems, the theme’s and Elementor’s, styled the same buttons and headings their own way, across several language versions of the site.

- **One library.** I merged them into one Figma component library with one set of design tokens, and removed the CSS they no longer needed.
- **A lighter front end.** I moved the site to a lighter framework.
- **Rules for media.** Size limits, WebP images, heavy files on Cloudflare R2, lazy loading below the fold and the hero image loaded first.
- **Weekly clean-up.** I tracked server data for 2 weeks, then moved the GCP and Cloudflare clean-up from yearly to weekly.

Building a new page went from over 2 days to 1–2 hours.

## Making the content AI-friendly

AI search reads the page before people do, so I designed for it.

- **Pillar and cluster.** I regrouped the site into 7 pillar pages. GA4 and search intent showed which blog articles should send readers on to which service pages.
- **An article template** built from Google’s own guidance, so every article also sends readers on to the right service page: the question as the heading, a Key takeaways box under 150 words, clear H2s to H4s, tables and lists, links between pillars, a “Book a case review” button, and FAQ accordions that add FAQ schema to the page.

## Turning readers into clients

Most new clients phoned the firm, so I pinned the phone number to the top bar on every page. Plenty of people would rather not talk on the phone, so every article also has a contact button halfway through and at the end. It opens a short form, and the firm calls them back. GA4 showed which articles led to which services, so each one points readers to the right service page.

## The numbers

- **Conversion rate 4% → 9%** (HubSpot, March to May 2026): more website visitors became clients.
- **Weekly active users 851 → 1,795** in 8 weeks (GA4).
- **6.7s → 0.7s** Speed Index (Lighthouse): how fast the page shows up.
- **2.1s → 1.1s** Largest Contentful Paint: when the biggest piece of content appears.
- **60% → 40%** bounce rate.

The site now shows up in AI Overviews and People Also Ask, and HubSpot traces new leads to AI citations.

## What I’d do differently

I ran an accessibility audit with Lighthouse and WCAG checks. Most issues were missing alt text, which I fixed. One issue stayed: the brand’s <span class="swatch-chip"><span class="swatch" style="--c:#CC8800" aria-hidden="true"></span>#CC8800</span> on white reads at about 3:1, under the 4.5:1 that text needs. The owner wouldn’t change it, so I used navy with white text wherever I could. Next time I’d show what low contrast does to real readers, not just the ratio.

## What I learned

A lot of what people felt as bad design was really slow code. Because I could fix the front end myself, the design held up after launch. And at a firm with no UX role, solving problems the owner could see in the numbers is how the role came to exist.
