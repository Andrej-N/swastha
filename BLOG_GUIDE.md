# Swastha Blog Publishing Guide

## Workflow

1. **Research**: Search for current food/catering industry trends in Serbia and globally
2. **Propose**: Present 2-3 topic ideas with brief rationale to user for approval
3. **Write**: After approval, generate the full blog post
4. **Publish**: Add the post to the site (steps below)

## Publishing Steps

1. Copy `blog-post.html` and rename it (e.g. `blog-mediteranska-ishrana.html`)
2. Update in the new file (**Serbian is the default language**: every visible string, `<title>`, meta description, OG tags and JSON-LD are written in Serbian directly in the HTML; `<html lang="sr">`):
   - `<title>` tag (Serbian)
   - Meta description and keywords (Serbian)
   - OG tags (title, description, image, url), in Serbian
   - Schema.org BlogPosting data (headline, description, datePublished, image, `"inLanguage": "sr"`)
   - hreflang: one `hreflang="sr"` and one `hreflang="x-default"`, both pointing to the canonical URL. Do not add `hreflang="en"` to the same URL
   - Canonical URL
   - Article hero image
   - Category badge
   - Date
   - Reading time
   - Article title (h1)
   - Full article body: **Serbian text goes directly inside the HTML elements** (that is what Google and AI crawlers read; most AI crawlers do not run JavaScript). The same Serbian strings go in `translations.sr`, and the English versions go in `translations.en` (used only by the EN switch). Every `data-i18n` key must exist in both `sr` and `en`
   - Article tags
   - Related posts (update to link to other real posts)
3. Add a new card in `blog.html`:
   - Add `<article class="blog-card">` block in the `#blogGrid`
   - Set correct `data-category`, image, date, title, excerpt, link
   - Card text in Serbian in the HTML, plus `sr` and `en` translations in `blog.html` JS for the new post keys
4. Update `sitemap.xml`: add new `<url>` entry with correct loc and lastmod
5. Add the post to the Blog list in `llms.txt`
6. Git commit and push

## Content Rules

- **NO em dashes**: never use the em dash character anywhere in blog content
- Use commas, periods, colons, or rephrase instead
- Write in a professional but approachable tone
- Include relevant SEO keywords naturally (ketering, zdrava ishrana, corporate catering, etc.)
- Each post should be 800-1200 words
- Include at least one inline image
- Serbian is the primary text (in the HTML); always provide the English version in `translations.en`

## Content Quality (Google and AI search)

Google does not penalize text because AI helped write it. It penalizes pages made at scale with nothing original in them ("scaled content abuse"). Every post must give the reader something only Swastha can:

- **First-hand detail:** what the kitchen actually does, real timings, real quantities, real mistakes and fixes. No generic advice that any catering site could publish.
- **Real projects:** name real productions and clients where allowed (e.g. MasterChef Srbija, Traitors Srbija), describe what was served and how the day ran.
- **Real photos:** use photos of our own food, kitchen and sets. No stock images.
- **Fact-check:** every number, price, rule or health claim is checked by a person before publishing. If we do not know it, we do not write it.
- **Human author:** each post names a real person (chef, nutritionist or founder) with a one line bio, shown on the page and set as a `Person` author in JSON-LD.
- **Quality over volume:** publish fewer posts and update the strong ones (add `dateModified`) instead of adding thin new pages on near-duplicate keywords.
- **Answer the question early:** the first paragraph answers the title directly, so search engines and AI assistants can quote it.

## Categories

- `healthy-eating`: Zdrava Ishrana
- `corporate-catering`: Korporativni Ketering
- `food-trends`: Food Trendovi
- `wellness`: Velnes

## SEO Keywords to Target

### Serbian
ketering beograd, ketering za firme, korporativni ketering, zdrava ishrana,
poslovni ručak, premium ketering, ketering dostava, ketering cene,
zdravi obroci za firme, dostava hrane za firme, dnevni obroci za zaposlene

### English
catering belgrade, corporate catering serbia, healthy catering,
office lunch catering, corporate meal delivery, event catering belgrade,
workplace wellness nutrition, healthy meal delivery belgrade
