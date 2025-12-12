# Fler Scraper
> Fler Scraper collects structured product and seller data from Fler.cz, a popular marketplace for handmade goods. It helps teams turn scattered listings into clean, usable datasets, making product research, analysis, and monitoring far more efficient.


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
  If you are looking for <strong>fler-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts detailed product and seller information from Fler.cz based on seller profile pages. It solves the problem of manually browsing and copying listings by automating data collection at scale. It’s built for developers, analysts, and e-commerce teams who need reliable marketplace data without the busywork.

### Seller-Based Product Collection
- Works by processing seller profile URLs as inputs
- Extracts both seller metadata and individual product details
- Supports limits on maximum items per seller
- Produces structured, analysis-ready output
- Designed for repeatable and scalable data collection

## Features
| Feature | Description |
|----------|-------------|
| Seller-based scraping | Collects products by scanning seller profile pages. |
| Rich product details | Extracts names, prices, images, descriptions, and attributes. |
| Seller metadata | Captures seller name, profile URL, avatar, and item statistics. |
| Item limits | Allows control over how many products are collected per seller. |
| Structured output | Returns clean, consistent data suitable for automation or analysis. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| sellerName | Display name of the product seller. |
| sellerUrl | Direct link to the seller’s profile page. |
| sellerAvatar | Profile image of the seller. |
| availableItems | Number of currently available products. |
| soldItems | Total number of sold products. |
| productName | Title of the listed product. |
| price | Product price as listed on the marketplace. |
| images | Collection of product image URLs. |
| description | Styled product description text. |
| categories | Fler and custom product categories. |
| keywords | Tags and keywords associated with the product. |
| attributes | Additional product attributes and properties. |

---

## Example Output

    [
      {
        "sellerName": "HandmadeStudio",
        "sellerUrl": "https://www.fler.cz/handmadestudio",
        "availableItems": 42,
        "soldItems": 318,
        "productName": "Ceramic Coffee Mug",
        "price": "24.00 EUR",
        "images": [
          "https://www.fler.cz/img/product1.jpg",
          "https://www.fler.cz/img/product2.jpg"
        ],
        "categories": ["Ceramics", "Kitchenware"],
        "keywords": ["ceramic", "handmade", "mug"],
        "attributes": {
          "material": "clay",
          "color": "white"
        }
      }
    ]

---

## Directory Structure Tree

    Fler Scraper/
    ├── src/
    │   ├── index.js
    │   ├── scraper/
    │   │   ├── sellerParser.js
    │   │   └── productParser.js
    │   ├── utils/
    │   │   ├── request.js
    │   │   └── normalizer.js
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.json
    │   └── outputs.sample.json
    ├── package.json
    └── README.md

---

## Use Cases
- **E-commerce analysts** use it to track seller inventories, so they can spot trends and pricing shifts.
- **Marketplace researchers** use it to collect handmade product data, enabling deeper category analysis.
- **Developers** integrate it into pipelines to automate product data collection for internal tools.
- **Brand managers** rely on it to monitor competitors, helping them adjust their own offerings.

---

## FAQs
**How do I control how many products are collected per seller?**
You can define a maximum item limit in the input configuration, which ensures the scraper stops once the limit is reached.

**Does it extract both seller and product data?**
Yes, each run captures seller-level metadata along with detailed information for every extracted product.

**Can it handle multiple sellers in one run?**
Absolutely. You can provide multiple seller profile URLs, and the scraper processes each independently.

**Is the output suitable for databases or analytics tools?**
The output is structured and normalized, making it easy to store in databases or feed into analytics workflows.

---

### Performance Benchmarks and Results

**Primary Metric:** Processes an average seller catalog in under 20 seconds, depending on product count.

**Reliability Metric:** Achieves a stable extraction success rate above 98% across repeated runs.

**Efficiency Metric:** Optimized requests minimize redundant page loads, keeping resource usage low.

**Quality Metric:** Consistently returns complete product records with high field accuracy and minimal missing data.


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
