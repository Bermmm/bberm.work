# bberm.work

Personal site of **Brayden Berman**: AI implementation and automation, and Shopify stores since 2022. Waterloo, ON.

**Live:** [bberm.work](https://bberm.work)

![Social preview](og-cover.png)

## What's on it

- **CarLens case study.** A live AI product I built and run: one listing URL in, one structured report out. Problem, implementation, technical decisions, challenges, measured results and lessons.
- **Canadian vehicle data pipeline.** The open-source package ([canadian-car-calculator](https://github.com/Bermmm/canadian-car-calculator)) that turns 12,261 official NRCan fuel ratings into a lookup for seven calculators.
- **Shopify order automation.** An implementation project in progress, with a clear line between what is designed and what runs.
- **How I build automations**, open-source tools, experience, and two resume versions (AI implementation, Shopify and e-commerce).

Every number on the site names its source and date range. Nothing on it is simulated.

## How it's built

- Plain HTML and CSS with a little JavaScript. No framework, no build step.
- Geist and Geist Mono from Google Fonts.
- `_redirects` keeps old resume links working on Cloudflare Pages.
- Hosted on Cloudflare Pages.

## Files

```
index.html                                  the site
404.html                                    not-found page
assets/carlens-live.webp                    CarLens homepage screenshot
assets/portrait.jpg                         portrait (add this file; the site shows initials until it exists)
assets/video/carlens-demo.mp4               demo video (optional; hidden until it exists)
Brayden_Berman_Resume_AI_Implementation.pdf
Brayden_Berman_Resume_Shopify_Ecommerce.pdf
og-cover.png                                social preview image
_redirects                                  old resume URLs → current files
llms.txt                                    plain-text summary for AI readers
favicon.ico, favicon-48.png, apple-touch-icon.png, icon-512.png
sitemap.xml, robots.txt
```

## Run it locally

Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000
```

## Contact

braydenb945@gmail.com · [LinkedIn](https://www.linkedin.com/in/brayden-berman-907437337) · [GitHub](https://github.com/Bermmm)
