[Fixly Service Provider Reviews Scraper](https://apify.com/trev0n/fixly-service-provider-reviews-scraper?fpr=data)

# ⭐ Fixly.pl Service Provider Reviews Scraper

🎯 **Extract all customer reviews for any service provider on Fixly.pl — Poland's largest contractor marketplace!**

Get detailed review data including ratings, comments, reviewer info, service categories, photos, and provider responses. Perfect for reputation monitoring, competitor analysis, or market research in the Polish home services industry.

---

## 🚀 What Does It Do?

This scraper automatically collects **all customer reviews** from any service provider profile on Fixly.pl. No manual browsing needed — just provide a profile URL and get structured, ready-to-use data.

💡 **Simple to use:** Paste one or more profile URLs and extract all reviews instantly

---

## 👥 Who Is This For?

| 🏢 Use Case | 💬 How It Helps |
| --- | --- |
| 📊 **Market Researchers** | Analyze customer satisfaction trends across service categories |
| 🔎 **Competitor Analysts** | Monitor competitor reviews and identify their strengths/weaknesses |
| 📣 **Marketing Agencies** | Gather social proof and testimonials for client campaigns |
| 🤝 **Service Providers** | Track your own reviews and compare with competitors |
| 📈 **Business Intelligence** | Build datasets for sentiment analysis and market insights |
| 🏠 **Property Managers** | Find and vet reliable contractors based on real customer feedback |

---

## ✨ Features

- ⭐ **Complete Review Data** — Ratings, comments, dates, and reviewer information
- 👤 **Reviewer Details** — First name and city of each reviewer
- 🏷️ **Service Categories** — Know exactly what service the review is about
- 📸 **Photo Detection** — See which reviews include customer photos (with URLs)
- 💬 **Provider Responses** — Capture if and how the provider replied to reviews
- 🚀 **Lightning Fast** — Fetches 50 reviews per second via direct data access
- 🔄 **No Duplicates** — Each review has a unique ID for easy deduplication
- 📤 **Export Anywhere** — Download results as JSON, CSV, Excel, or push to Google Sheets, Zapier, Make, or your CRM

---

## 🎛️ Filters & Options

| Option | What It Does |
| --- | --- |
| 🔗 **Profile URLs** | Provide direct links to provider profiles (e.g., `fixly.pl/profil/company-name`) |
| 🔢 **Max Reviews** | Limit how many reviews to extract (0 = unlimited) |

---

## 📦 What You Get (Output Fields)

Every review includes:

### ⭐ Review Details

| Field | Example |
| --- | --- |
| id | `1243900` |
| rating | `5` |
| comment | `Super szybka usługa. Polecam!` |
| date | `2025-02-05T20:17:35.000Z` |
| serviceName | `Ślusarz` |
| serviceCategories | `["Ślusarz", "Awaryjne otwieranie drzwi"]` |

### 👤 Reviewer Info

| Field | Example |
| --- | --- |
| reviewerName | `Karol` |
| reviewerCity | `Warszawa` |

### 📸 Media & Responses

| Field | Example |
| --- | --- |
| hasPhotos | `true` |
| photoUrls | `["https://cdn.fixly.pl/feedback/...jpg"]` |
| hasReply | `true` |
| replyComment | `Dziękuję za pozytywną opinię!` |
| replyDate | `2025-02-06T10:30:00.000Z` |

### 🏢 Provider Info

| Field | Example |
| --- | --- |
| providerId | `37194` |
| providerName | `Jan Kowalski` |
| providerCompany | `ElektrykOtwieracz` |
| providerRating | `4.9` |
| profileUrl | `https://fixly.pl/profil/jan-kowalski` |

### 📋 Metadata

| Field | Example |
| --- | --- |
| isExternal | `false` |
| scrapedAt | `2026-04-13T12:00:00.000Z` |

---

## 📊 Example Output

```
{
    "id": "1243900",
    "providerId": "37194",
    "providerName": "Jan Kowalski",
    "providerCompany": "ElektrykOtwieracz",
    "providerRating": 5,
    "rating": 5,
    "comment": "Super. O 20:30 zlecilem naprawe zamka ze zlamanym kluczem. O 21:10 bylem w mieszkaniu z nowym zamkiem w drzwiach.",
    "reviewerName": "Karol",
    "reviewerCity": "Łódź",
    "date": "2025-02-05T20:17:35.000Z",
    "serviceName": "Ślusarz",
    "serviceCategories": ["Ślusarz"],
    "hasPhotos": true,
    "photoUrls": ["https://cdn.fixly.pl/feedback/1937668-b2b7c1e23fc93b17679eb5143299481f.jpg"],
    "isExternal": false,
    "hasReply": false,
    "profileUrl": "https://fixly.pl/profil/bartosz-gawronski",
    "scrapedAt": "2026-04-13T19:52:32.135Z"
}
```

---

## 📋 Dataset Views

The Apify Console gives you **4 ready-made table views** to quickly browse your results:

| View | What It Shows |
| --- | --- |
| 📊 **Overview** | Provider, rating, comment, reviewer, date, profile URL |
| 📋 **Detailed** | All fields including photos, categories, and replies |
| 🏢 **By Provider** | Provider name, company, overall rating, total reviews |
| ⭐ **Ratings Only** | Provider, rating, date, reviewer — compact view for analysis |

---

## ❓ FAQ

**🤔 How many reviews can I scrape?**
As many as you need! The scraper uses efficient data access and can extract thousands of reviews in minutes. Set `maxReviews` to 0 for unlimited.

**🤔 Can I scrape multiple providers at once?**
Yes — just add multiple profile URLs to the input. Each provider's reviews will be extracted separately.

**🤔 Are photos included?**
Yes — if a review has photos, you'll get the `hasPhotos` flag and full URLs in `photoUrls`.

**🤔 Can I export the data?**
Yes — JSON, CSV, Excel, XML, HTML, RSS. You can also push data directly to Google Sheets, Zapier, Make, or any webhook/API endpoint.

**🤔 How often should I run this?**
For fresh data, run daily or weekly. You can schedule automatic runs on Apify with just a few clicks.

**🤔 Does it work with proxies?**
Yes — residential proxies are recommended for the best results. The scraper works with Apify's built-in proxy service.

---

## 🛠️ Need Custom Filters or Features?

**I'm happy to customize this scraper for your specific needs!** 🤝

Whether you need:

- 🎯 Additional filters (by rating, date range, service category, reviewer city)
- 📊 Extra data fields or custom output formats
- 🔄 Integration with your CRM, Google Sheets, or database
- ⏰ Scheduled scraping with automatic deduplication
- 🌐 Scraping from other review platforms alongside Fixly.pl

👉 **Don't hesitate to reach out via private message** — I respond quickly and I'm always open to building exactly what you need. No request is too small or too specific!

---

## ⚖️ Legal & Ethical Use

This scraper collects **only publicly available information** from Fixly.pl. It does not access private data, bypass authentication, or scrape any information that isn't visible to regular website visitors. Please use the data responsibly and in compliance with applicable laws and platform terms of service.