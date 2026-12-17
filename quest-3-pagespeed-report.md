# Quest 3: Speed up a website — PageSpeed Insights Report

**Program:** Nexlevr Cloud Security Internship (Beginner Track)  
**Tool:** Google PageSpeed Insights (https://pagespeed.web.dev/)

## Summary of Performance Scores

| Website | Mobile Score | Desktop Score | Report Link |
| :--- | :---: | :---: | :--- |
| **Nexlevr** (`nexlevr.app`) | **100 / 100** | **99 / 100** | [View Report](https://pagespeed.web.dev/analysis/https-www-nexlevr-app/l4i0f3kwnzpmh1tj626t5y?form_factor=mobile) |
| **GitHub** (`github.com`) | **28 / 100** | **44 / 100** | [View Report](https://pagespeed.web.dev/analysis/https-github-com/ixpfl4qghvrx3iv2pbspbu?form_factor=mobile) |
| **Wikipedia** (`en.wikipedia.org`) | **99 / 100** | **100 / 100** | [View Report](https://pagespeed.web.dev/analysis/https-en-wikipedia-org/fdf90m38byclf58bhvfonq?form_factor=mobile) |

---

## 1. Nexlevr (`nexlevr.app`)
* **Scores:** 100/100 (Mobile) | 99/100 (Desktop)
* **Key Metrics (Mobile Lab):** FCP `1.1 s`, LCP `1.1 s`, TBT `10 ms`, CLS `0`
* *(Note: Real-user mobile data failed Core Web Vitals overall due to slower LCP at `3.4 s` and INP at `275 ms`.)*

### Top Problems & Plain-Language Fixes
1. **Very large downloads (`8,777 KiB` Mobile):** The page downloads a lot of data up front—mostly from the hero background video (`/hero-film-v2.mp4`), which slows things down on mobile data.
   * **Fix:** Compress the video further, show a lightweight preview image first, and only load the video after the main page is ready.
2. **Unused & older JavaScript (`143 KiB` Mobile / `374 KiB` Desktop):** The browser downloads code that isn't needed for the first screen, plus compatibility code meant for very old browsers.
   * **Fix:** Split up scripts so non-essential code loads later, and drop legacy browser polyfills.
3. **Render-blocking files & oversized images:** A few files briefly pause the browser before it can draw the page, and some images are larger than needed.
   * **Fix:** Inline critical CSS, defer non-essential scripts, and convert images to modern formats like WebP or AVIF.

---

## 2. GitHub (`github.com`)
* **Scores:** 28/100 (Mobile) | 44/100 (Desktop)
* **Key Metrics (Mobile Lab):** FCP `3.6 s`, LCP `16.3 s`, TBT `24,790 ms`, CLS `0`
* *(Note: Real-user mobile data also failed Core Web Vitals with LCP `4.7 s`, INP `266 ms`, and CLS `0.29`.)*

### Top Problems & Plain-Language Fixes
1. **Overloaded main thread (`41.4 s` Mobile):** The browser spends too long crunching JavaScript at once, leaving the page feeling frozen or slow to respond to taps and clicks.
   * **Fix:** Break up heavy scripts into smaller chunks and delay interactive animations or widgets below the fold until the user scrolls to them.
2. **Too much unused code (`1,032 KiB` JS / `190 KiB` CSS Mobile):** Over 1 MB of JavaScript and extra styling rules are downloaded even though the visitor doesn't need them right away.
   * **Fix:** Load page sections and animations only when they enter the screen, and strip out unused CSS.
3. **Render-blocking files & heavy media (`4,544 KiB` Mobile):** Large stylesheets, videos, and 3D/graphic assets hold up the first visible content.
   * **Fix:** Inline the essential top-of-page CSS, defer everything else, and lazy-load heavy media assets.

---

## 3. Wikipedia (`en.wikipedia.org`)
* **Scores:** 99/100 (Mobile) | 100/100 (Desktop)
* **Key Metrics (Mobile Lab):** FCP `1.2 s`, LCP `1.2 s`, TBT `0 ms`, CLS `0`
* *(Note: Real-user mobile data passed Core Web Vitals with LCP `1.6 s`, INP `128 ms`, and CLS `0.02`.)*

### Top Problems & Plain-Language Fixes
1. **Minor render-blocking files (`270 ms` Mobile):** A few CSS and JavaScript files make the browser pause briefly before displaying text.
   * **Fix:** Inline critical CSS for the top of the page and defer non-essential stylesheets and scripts.
2. **Short cache times (`231 KiB` Mobile):** Returning visitors have to re-download static files sooner than necessary.
   * **Fix:** Extend browser caching headers (for example, `Cache-Control: max-age` up to 1 year for versioned files) so repeat visits load instantly.
3. **Image sizing & extra code (`115 KiB` images / `108 KiB` JS Mobile):** A few images could be compressed better and are missing explicit width/height dimensions, alongside a small amount of unused JS/CSS.
   * **Fix:** Serve WebP/AVIF images with explicit `width` and `height` attributes, and trim unused code.
