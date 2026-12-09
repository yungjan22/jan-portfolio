---
title: Web SEO
subtitle: Solving website conversion with speed, GEO and design systems
category: AI SEO · Conversion
org: Law firm
year: '2026'
tag: Live
order: 3
stage: ochre
short: Conversion rate 4% → 9%, load time 2.1s → 1.1s
metric: I merged two design systems, sped up the front end and restructured the site for AI search. Conversion rate 4% → 9%, weekly users 851 → 1,795, load time 2.1s → 1.1s.
summary: Google’s AI answered people’s legal questions before they reached the firm’s site, and slow pages lost the rest. I rebuilt it to be fast, and easy for AI to quote.
results: Conversion rate 4% → 9% · weekly users 851 → 1,795 · load time 2.1s → 1.1s
problem: Google AI Overviews answered people’s questions before they reached the site, and slow pages lost many of the rest.
role: I led web design and front end. I merged two design systems into one set of tokens, optimized the front end and restructured the information architecture for AI search.
story:
  - label: The problem I fell for
    answer: 'The firm still ranked #1, but fewer people clicked. Google’s AI Overview now filled the first screen, and the few who did click waited 2.1 seconds for the page.'
    media:
      - placeholder: 'Image · Google search: AI Overview fills the first screen, the firm’s #1 result below it'
  - label: What I found
    answer: We hadn’t lost our ranking, we’d lost the click. And our best clients weren’t browsing. Many searched in the daytime from the airport, some just held at customs, or from a downtown hotel, then walked in. People overseas found us too, but they weren’t clients we could serve.
    media:
      - placeholder: 'Image · who searches: at the airport, at a downtown hotel, overseas'
  - label: My role
    answer: The firm had no one in UX. I was hired for marketing and content, and took on web design and front end, because that’s where we were losing people.
  - label: What I rebuilt
    answer: 'The owner’s biggest fear was losing our ranking if we changed the theme. So I rebuilt on a staging site, used AI to audit the code, and moved only once nothing was lost. Then I merged two design systems into one Figma library with one set of tokens.'
    media:
      - placeholder: 'Image · two design systems merged into one Figma library'
  - label: The call I’m proudest of
    answer: Write for the reader that arrives first, the AI. I regrouped the site into 7 pillar topics and designed an article template AI search can quote. Every article sends readers on to a service page with “Book a case review”.
    media:
      - placeholder: 'Image · pillar and cluster map'
        size: half
      - placeholder: 'Image · article template: Key takeaways, FAQ, “Book a case review”'
        size: half
stat: 4% → 9%
statLabel: conversion rate, website visitors who became clients (HubSpot, March to May 2026)
flagItems:
  - value: 2.1s → 1.1s
    label: load time (Largest Contentful Paint)
  - value: 851 → 1,795
    label: weekly active users in 8 weeks (GA4)
flagNote: Measured after launch in GA4, Search Console, Lighthouse and HubSpot. Bounce rate fell from 60% to 40%. The site now shows up in AI Overviews and People Also Ask, and HubSpot traces new leads to AI citations.
lessonLabel: What I’d do differently
lesson: Our brand orange (#cc8800) on white reads at about 3:1, under the 4.5:1 that text needs. The owner wouldn’t change it, so I used navy with white text wherever I could. Next time I’d show what low contrast does to real readers, not just the ratio.
closing: In an interview I’ll walk you through the token merge, the article template and the Lighthouse runs, before and after.
client: Thomas Wang & Associates, a law firm in Vancouver
roleTitle: Technical Designer
led: Web design, front end, information architecture
team: Team of 3
teamSub: with the firm’s owner and a marketing consultant, plus a technical advisor
timeline: Dec 2025 – Apr 2026
platform: Responsive website
platformSub: in several languages
heroDemo: web-seo-overview
stageImage: /work/web-seo/stage-bg-light.webp
stageImageDark: /work/web-seo/stage-bg-dark.webp
---

## What went wrong

The firm still ranked #1 on Google, and impressions held. But fewer people clicked. Google’s AI Overview now filled the first screen and answered the question before anyone reached the site.

The few who did click waited 2.1 seconds for the main content. 60% of them left the landing page, and almost no one filled in the contact form.

## What I found

Search Console showed the firm hadn’t lost its ranking. It had lost the click. Lighthouse measured a 2.1-second load for the main content, GA4 showed 60% of visitors leaving the landing page, and HubSpot showed almost no one filling in the contact form. The old site also had no semantic tags or structured data for AI search to read.

The data also showed who our clients really were. Most visits came in the daytime. Many new clients searched from the airport, some right after being held at customs, or from a downtown hotel after check-in, then walked over. Plenty of people overseas found the site too, but they usually weren’t clients the firm could serve.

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

## The numbers

- **Conversion rate 4% → 9%** (HubSpot, March to May 2026): more website visitors became clients.
- **Weekly active users 851 → 1,795** in 8 weeks (GA4).
- **2.1s → 1.1s** load time (Largest Contentful Paint).
- **60% → 40%** bounce rate.

The site now shows up in AI Overviews and People Also Ask, and HubSpot traces new leads to AI citations.

## What I’d do differently

Our brand orange (#cc8800) on white reads at about 3:1, under the 4.5:1 that text needs. The owner wouldn’t change it, so I used navy with white text wherever I could. Next time I’d show what low contrast does to real readers, not just the ratio.

## What I learned

A lot of what people felt as bad design was really slow code. Because I could fix the front end myself, the design held up after launch. And at a firm with no UX role, solving problems the owner could see in the numbers is how the role came to exist.
