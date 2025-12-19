# dm Scraper
> dm Scraper collects structured product data from dm.de, including pricing, availability, images, and rich descriptions, so you can power catalog analytics and monitoring workflows. It supports keyword search, category crawling, and individual product extraction with location-aware availability for more accurate results.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>dm-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts product listings and product detail information from dm.de across search results, categories, and direct product pages. It solves the challenge of collecting consistent product data at scale when you need pricing, availability, and content details in one normalized output. It’s built for developers, analysts, and e-commerce teams who need repeatable product data pipelines.

### Location-Aware Product Availability
- Supports a ZIP code input to identify the nearest store and refresh availability data per product
- Handles search results, category/subcategory pages, and product detail pages in one workflow
- Can continue from the detected current page for category/search URLs to avoid restarting from page 1
- Enforces a per-input limit of up to 1000 products per URL/keyword while supporting unlimited total results across multiple inputs
- Designed for high-throughput collection with controlled pagination and item limits

## Features
| Feature | Description |
|----------|-------------|
| Keyword search scraping | Collect product data directly from dm.de search results using one or more keywords. |
| Search URL scraping | Paste dm.de search URLs to scrape results reliably, including page continuation. |
| Category & subcategory scraping | Extract product listings from category URLs, including paginated ranges. |
| Product detail scraping | Pull comprehensive product attributes, images, descriptions, ingredients, and metadata. |
| Location-based availability | Provide a ZIP code to resolve nearest store and update availability fields. |
| Page continuation | Detects current page for supported list URLs and continues from that point automatically. |
| Item limiting controls | Use maxItems and endPage to keep runs targeted for large categories/searches. |
| Custom mapping hook | Apply a customMapFunction to reshape or filter each item before output. |
| Proxy required | Requires proxy configuration for stable, scalable collection. |
| Robust run feedback | Emits clear progress messages per source page and item load events. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| dan | Internal product identifier used by the store for item tracking. |
| gtin | Global Trade Item Number for product identification (when available). |
| a11yLabel | Accessibility label containing a concise product summary (often includes price). |
| breadcrumbs | Category path showing where the product sits in the catalog hierarchy. |
| title.headline | Product name/headline as displayed on the product page. |
| title.brand | Brand name associated with the product. |
| title.brandImage | Brand image/logo URL when provided. |
| brand.name | Brand name in a normalized object form. |
| brand.image.src | Brand image URL. |
| rating.ratingValue | Average rating value for the product. |
| rating.ratingCount | Number of ratings contributing to the score. |
| pills | Highlight tags (e.g., vegan, special attributes) shown on the product page. |
| images | Array of product images with thumbnails and zoom sources. |
| eyecatchers | Promotional badges (e.g., “new”, house brand) with image assets. |
| seals | Certification/label assets and descriptions (e.g., vegan label). |
| descriptionGroups | Structured content sections such as description, ingredients, usage notes, and manufacturer details. |
| self | Relative product page path (useful for reconstructing canonical URLs). |
| metadata.currency | Currency code for pricing values. |
| metadata.price | Numeric product price (when available in metadata). |
| metadata.pageTitle | Page title text for the product detail page. |
| metadata.canonical | Canonical path reference for deduplication/normalization. |
| price.infos | Human-readable pricing and tax/shipping info lines. |
| price.price.current.value | Display price string (localized formatting). |
| netPrice.price.current.value | Net price display string where provided. |
| confidenceBuildingMeasuresWeb | Store-provided purchase assurances (shipping, returns, payment). |
| isPurchasable | Whether the product can be purchased online at the time of collection. |
| quantitySelection | Available quantity options for purchase (when present). |

---

## Example Output

    [
          {
                "dan": 3064116,
                "gtin": 4067796168532,
                "breadcrumbs": [
                      "Pflege & Parfum",
                      "Gesichtspflege",
                      "Gesichtsmaske"
                ],
                "title": {
                      "headline": "Tuchmaske Big Dreams, 1 St",
                      "brand": "Balea",
                      "brandImage": "https://products.dm-static.com/images/f_auto,q_auto,c_fit,w_280,h_180/v1750686892/assets/mp/brands/subbrand_6169_default/subbrand_6169_default.png"
                },
                "rating": {
                      "ratingCount": 7,
                      "ratingValue": 4.4286
                },
                "pills": [
                      "Vegan"
                ],
                "images": [
                      {
                            "src": "https://products.dm-static.com/images/f_auto,q_auto,c_fit,h_440,w_500/v1753139673/assets/pas/images/ab4bb7c2-23a0-47e0-8b7b-59736de0bd26/balea-tuchmaske-big-dreams",
                            "thumbnailSrc": "https://products.dm-static.com/images/f_auto,q_auto,c_fit,h_116,w_116/v1753139673/assets/pas/images/ab4bb7c2-23a0-47e0-8b7b-59736de0bd26/balea-tuchmaske-big-dreams",
                            "zoomSrc": "https://products.dm-static.com/images/f_auto,q_auto,c_fit,h_1200,w_1200/v1753139673/assets/pas/images/ab4bb7c2-23a0-47e0-8b7b-59736de0bd26/balea-tuchmaske-big-dreams",
                            "alt": "Tuchmaske Big Dreams Balea"
                      }
                ],
                "metadata": {
                      "currency": "EUR",
                      "price": 0.95,
                      "canonical": "/balea-tuchmaske-big-dreams-p4067796168532.html",
                      "pageTitle": "Balea Tuchmaske Big Dreams, 1 St dauerhaft günstig online kaufen | dm.de"
                },
                "price": {
                      "price": {
                            "current": {
                                  "value": "0,95 €"
                            }
                      }
                },
                "isPurchasable": true
          }
    ]

---

## Directory Structure Tree

    dm Scraper (IMPORTANT :!! always keep this name as the name of the apify actor !!! dm Scraper )/
    ├── src/
    │   ├── main.ts
    │   ├── runner.ts
    │   ├── routes/
    │   │   ├── enqueue.ts
    │   │   └── pagination.ts
    │   ├── scrapers/
    │   │   ├── searchResults.ts
    │   │   ├── categoryListings.ts
    │   │   └── productDetails.ts
    │   ├── extractors/
    │   │   ├── productCard.ts
    │   │   ├── productPage.ts
    │   │   └── contentGroups.ts
    │   ├── availability/
    │   │   ├── storeResolver.ts
    │   │   └── availabilityMapper.ts
    │   ├── transforms/
    │   │   ├── normalizer.ts
    │   │   └── customMapFunction.ts
    │   ├── schema/
    │   │   └── input.schema.json
    │   ├── utils/
    │   │   ├── logger.ts
    │   │   ├── urls.ts
    │   │   ├── retry.ts
    │   │   └── validators.ts
    │   └── types/
    │       └── item.ts
    ├── storage/
    │   ├── input.example.json
    │   └── output.sample.json
    ├── tests/
    │   ├── fixtures/
    │   │   └── productPage.html
    │   └── unit/
    │       ├── normalizer.test.ts
    │       └── urls.test.ts
    ├── package.json
    ├── tsconfig.json
    ├── eslint.config.mjs
    ├── .gitignore
    └── README.md

---

## Use Cases
- **E-commerce analysts** use it to **track price changes across categories**, so they can **spot promotions and pricing trends faster**.
- **Retail intelligence teams** use it to **monitor product availability by region**, so they can **compare stock signals across locations**.
- **Data engineers** use it to **build a dm.de product catalog dataset**, so they can **power search, recommendations, or BI dashboards**.
- **Brand managers** use it to **audit product pages (images, claims, ingredients)**, so they can **ensure content consistency across SKUs**.
- **Marketplace researchers** use it to **collect product metadata at scale**, so they can **run category and competitor benchmarking**.

---

## FAQs
**How do I scrape only a specific category page range (e.g., page 5 to 6)?**
Provide the URL that already points to the page you want to start from (e.g., currentPage=5) and set endPage to the last page you want included (e.g., 6). The run will scrape only that interval as long as the list URL format supports paging.

**What is the 1000-product limitation and how do I work around it?**
Each individual input (a single category URL or a single search keyword/URL) returns up to 1000 products maximum. To collect more, split the work into multiple inputs (multiple category URLs, narrower subcategories, or multiple search keywords) so each input contributes up to 1000 results.

**Do I really need to configure a proxy?**
Yes. Proxy configuration is required for stable runs, higher throughput, and fewer blocks—especially when scraping larger categories or running repeated monitoring jobs.

**Can I reshape the output fields?**
Yes. Use the customMapFunction to transform each extracted item (e.g., remove heavy fields, rename keys, or compute derived fields) before it is stored.

---

### Performance Benchmarks and Results

**Primary Metric:** Typically collects ~100 product listings in about 2 minutes under low-block conditions, depending on page size and requested detail depth.

**Reliability Metric:** Designed with retries and controlled navigation so runs remain stable across pagination and mixed inputs (search + categories + product pages).

**Efficiency Metric:** Optimized for high throughput by prioritizing listing ingestion and then enriching with detail data while respecting item limits and pagination controls.

**Quality Metric:** Produces rich, structured product objects (pricing, media, content groups, and metadata) suitable for downstream analytics and catalog normalization, with optional ZIP-based availability enrichment when provided.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
